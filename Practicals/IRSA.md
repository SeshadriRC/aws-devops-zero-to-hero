# Hands-On Practicals: IAM Roles for Service Accounts (IRSA) on EKS

> Companion concept notes: [IRSA](../Important-concepts/Topics/IRSA.md) · [OIDC](../Important-concepts/Topics/OIDC.md)

These labs take you from zero to verifying **IRSA end-to-end** on an existing EKS cluster: configuring OIDC federation, binding a least-privilege IAM role to a Kubernetes `ServiceAccount`, inspecting the injected projected token, proving isolation via negative tests, and cleaning up cleanly.

---

## How IRSA Works

```mermaid
sequenceDiagram
    participant K8s as EKS API / Webhook
    participant Pod as Pod (ServiceAccount)
    participant STS as AWS STS
    participant S3 as AWS S3

    K8s->>Pod: Inject AWS_ROLE_ARN, AWS_WEB_IDENTITY_TOKEN_FILE & projected JWT
    Pod->>STS: AssumeRoleWithWebIdentity(JWT, RoleArn)
    STS->>STS: Validate JWT signature via IAM OIDC provider (iss, aud, sub)
    STS-->>Pod: Temporary creds (AccessKey, SecretKey, SessionToken)
    Pod->>S3: Read object using temporary creds
```

---

## Prerequisites & Environment Setup

Required tools: `aws`, `kubectl`, `eksctl`, `jq`, and an active EKS cluster where your kubeconfig points.

```bash
# Set once per shell session
export AWS_REGION="us-east-1"
export CLUSTER_NAME="observability"           # Replace with your EKS cluster name
export ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"
export NAMESPACE="irsa-lab"
export SA_NAME="s3-reader-sa"
export POLICY_NAME="irsa-lab-s3-readonly-policy"
export ROLE_NAME="irsa-lab-s3-readonly-role"
export BUCKET_NAME="irsa-lab-${ACCOUNT_ID}-${AWS_REGION}"

# Sanity check tooling & cluster access (fail fast)
bash -euo pipefail -c '
  for cmd in aws kubectl eksctl jq; do
    command -v "$cmd" >/dev/null || { echo "ERROR: missing $cmd" >&2; exit 1; }
  done
  aws eks describe-cluster --region "$AWS_REGION" --name "$CLUSTER_NAME" \
    --query "cluster.status" --output text
  kubectl cluster-info >/dev/null
  echo "OK: cluster=${CLUSTER_NAME} account=${ACCOUNT_ID} region=${AWS_REGION}"
'
```

---

## Lab 1: Associate IAM OIDC Provider (Idempotent)

Check whether the cluster's OIDC issuer is already registered in IAM before creating it.

```bash
bash -euo pipefail -c '
  ISSUER_URL="$(aws eks describe-cluster \
    --region "$AWS_REGION" \
    --name "$CLUSTER_NAME" \
    --query "cluster.identity.oidc.issuer" \
    --output text)"
  OIDC_ID="${ISSUER_URL##*/}"

  echo "OIDC Issuer: ${ISSUER_URL}"

  PROVIDERS="$(aws iam list-open-id-connect-providers \
    --query "OpenIDConnectProviderList[].Arn" \
    --output text)"

  if printf '%s\n' "$PROVIDERS" | grep -Fq "${OIDC_ID}"; then
    echo "OIDC provider already exists for ${OIDC_ID} (no action needed)."
  else
    eksctl utils associate-iam-oidc-provider \
      --region "$AWS_REGION" \
      --cluster "$CLUSTER_NAME" \
      --approve
  fi
'
```

**Verify:**

```bash
OIDC_ID="$(aws eks describe-cluster --region "$AWS_REGION" --name "$CLUSTER_NAME" \
  --query "cluster.identity.oidc.issuer" --output text | awk -F/ '{print $NF}')"

aws iam get-open-id-connect-provider \
  --open-id-connect-provider-arn "arn:aws:iam::${ACCOUNT_ID}:oidc-provider/oidc.eks.${AWS_REGION}.amazonaws.com/id/${OIDC_ID}" \
  --query '{Url:Url,ClientIDList:ClientIDList}'
```

Expected: `ClientIDList` contains `sts.amazonaws.com`.

> Note: OIDC association alone grants **zero** AWS permissions—it only establishes trust between AWS IAM and your cluster's JWT issuer.

---

## Lab 2: Grant a Pod Read-Only S3 Access via IRSA

### Step 2.1 — Create test S3 bucket & sample object

Enforce public access blocking (new S3 buckets have SSE-S3 encryption enabled by default).

```bash
bash -euo pipefail -c '
  if ! aws s3api head-bucket --bucket "$BUCKET_NAME" 2>/dev/null; then
    if [[ "$AWS_REGION" == "us-east-1" ]]; then
      aws s3api create-bucket --bucket "$BUCKET_NAME" --region "$AWS_REGION"
    else
      aws s3api create-bucket --bucket "$BUCKET_NAME" --region "$AWS_REGION" \
        --create-bucket-configuration "LocationConstraint=${AWS_REGION}"
    fi
  fi

  aws s3api put-public-access-block \
    --bucket "$BUCKET_NAME" \
    --public-access-block-configuration \
      "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"

  tmp_file="$(mktemp)"
  trap '\''rm -f "$tmp_file"'\'' EXIT INT TERM
  printf "hello from irsa lab (%s)\n" "$(date -u +%FT%TZ)" > "$tmp_file"

  aws s3 cp "$tmp_file" "s3://${BUCKET_NAME}/lab/hello.txt"
  aws s3 cp "$tmp_file" "s3://${BUCKET_NAME}/restricted/secret.txt"
'
```

We intentionally place two objects:
- `lab/hello.txt` — readable by the IRSA role.
- `restricted/secret.txt` — **denied** by the IAM policy (proves object-prefix scoping).

### Step 2.2 — Create a least-privilege IAM policy

```bash
bash -euo pipefail -c '
  POLICY_DOC="$(mktemp)"
  trap '\''rm -f "$POLICY_DOC"'\'' EXIT INT TERM

  cat > "$POLICY_DOC" <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListLabPrefixOnly",
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": "arn:aws:s3:::${BUCKET_NAME}",
      "Condition": {
        "StringLike": {
          "s3:prefix": ["lab/*", "lab"]
        }
      }
    },
    {
      "Sid": "ReadLabObjectsOnly",
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::${BUCKET_NAME}/lab/*"
    }
  ]
}
EOF

  POLICY_ARN="arn:aws:iam::${ACCOUNT_ID}:policy/${POLICY_NAME}"
  if ! aws iam get-policy --policy-arn "$POLICY_ARN" >/dev/null 2>&1; then
    aws iam create-policy \
      --policy-name "$POLICY_NAME" \
      --policy-document "file://${POLICY_DOC}" \
      --query "Policy.Arn" --output text
  else
    echo "Policy already exists: ${POLICY_ARN}"
  fi
'

export POLICY_ARN="arn:aws:iam::${ACCOUNT_ID}:policy/${POLICY_NAME}"
```

### Step 2.3 — Create namespace, IAM role, and annotated ServiceAccount

**Option A — Raw AWS CLI (recommended to see exact trust policy):**

```bash
bash -euo pipefail -c '
  kubectl create namespace "$NAMESPACE" --dry-run=client -o yaml | kubectl apply -f -

  ISSUER_HOST="$(aws eks describe-cluster \
    --region "$AWS_REGION" \
    --name "$CLUSTER_NAME" \
    --query "cluster.identity.oidc.issuer" \
    --output text | sed "s|https://||")"

  TRUST_DOC="$(mktemp)"
  trap '\''rm -f "$TRUST_DOC"'\'' EXIT INT TERM

  cat > "$TRUST_DOC" <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::${ACCOUNT_ID}:oidc-provider/${ISSUER_HOST}"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "${ISSUER_HOST}:aud": "sts.amazonaws.com",
          "${ISSUER_HOST}:sub": "system:serviceaccount:${NAMESPACE}:${SA_NAME}"
        }
      }
    }
  ]
}
EOF

  if ! aws iam get-role --role-name "$ROLE_NAME" >/dev/null 2>&1; then
    aws iam create-role \
      --role-name "$ROLE_NAME" \
      --assume-role-policy-document "file://${TRUST_DOC}" \
      --max-session-duration 3600 \
      --query "Role.Arn" --output text
  else
    aws iam update-assume-role-policy \
      --role-name "$ROLE_NAME" \
      --policy-document "file://${TRUST_DOC}"
  fi

  aws iam attach-role-policy \
    --role-name "$ROLE_NAME" \
    --policy-arn "$POLICY_ARN"

  ROLE_ARN="arn:aws:iam::${ACCOUNT_ID}:role/${ROLE_NAME}"

  kubectl apply -f - <<EOF
apiVersion: v1
kind: ServiceAccount
metadata:
  name: ${SA_NAME}
  namespace: ${NAMESPACE}
  annotations:
    eks.amazonaws.com/role-arn: ${ROLE_ARN}
    eks.amazonaws.com/sts-regional-endpoints: "true"
EOF
'
```

**Option B — Equivalent with `eksctl` (for quick setups):**

```bash
eksctl create iamserviceaccount \
  --region "$AWS_REGION" \
  --cluster "$CLUSTER_NAME" \
  --namespace "$NAMESPACE" \
  --name "$SA_NAME" \
  --role-name "$ROLE_NAME" \
  --attach-policy-arn "$POLICY_ARN" \
  --override-existing-serviceaccounts \
  --approve
```

> Always use `StringEquals` (not `StringLike`) on `:sub` and `:aud` unless you deliberately need wildcard matching.

### Step 2.4 — Deploy a hardened non-root test pod

Notice `fsGroup: 1000` (so the non-root UID can read the projected JWT token file) and `readOnlyRootFilesystem: true` with an `emptyDir` at `/tmp`.

```bash
export ROLE_ARN="arn:aws:iam::${ACCOUNT_ID}:role/${ROLE_NAME}"

kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: irsa-test-allowed
  namespace: ${NAMESPACE}
spec:
  serviceAccountName: ${SA_NAME}
  automountServiceAccountToken: true
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 1000
    fsGroup: 1000
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: aws-cli
      image: public.ecr.aws/aws-cli/aws-cli:latest
      command: ["sh", "-c", "sleep 3600"]
      env:
        - name: HOME
          value: /tmp
        - name: AWS_DEFAULT_REGION
          value: ${AWS_REGION}
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
      volumeMounts:
        - name: tmp
          mountPath: /tmp
  volumes:
    - name: tmp
      emptyDir: {}
EOF

kubectl wait --for=condition=Ready pod/irsa-test-allowed -n "$NAMESPACE" --timeout=120s
```

> Production note: pin an immutable image tag or digest instead of `:latest`.

### Step 2.5 — Verify positive & least-privilege behavior

```bash
# 1. Confirm pod assumes the IRSA role (NOT the EC2 node role)
kubectl exec -n "$NAMESPACE" irsa-test-allowed -- aws sts get-caller-identity

# 2. Allowed: list & read under lab/
kubectl exec -n "$NAMESPACE" irsa-test-allowed -- aws s3 ls "s3://${BUCKET_NAME}/lab/"
kubectl exec -n "$NAMESPACE" irsa-test-allowed -- aws s3 cp "s3://${BUCKET_NAME}/lab/hello.txt" -

# 3. Denied: read outside lab/ prefix
kubectl exec -n "$NAMESPACE" irsa-test-allowed -- \
  aws s3 cp "s3://${BUCKET_NAME}/restricted/secret.txt" - || echo "EXPECTED: AccessDenied on restricted/"

# 4. Denied: delete object (read-only role)
kubectl exec -n "$NAMESPACE" irsa-test-allowed -- \
  aws s3 rm "s3://${BUCKET_NAME}/lab/hello.txt" || echo "EXPECTED: AccessDenied on delete"
```

Expected caller ARN pattern:

```text
arn:aws:sts::<ACCOUNT_ID>:assumed-role/irsa-lab-s3-readonly-role/aws-sdk-...
```

---

## Lab 3: Inspect What EKS Injects Under the Hood

The **EKS Pod Identity Webhook** mutates pods at admission time (existing pods are *not* updated when you annotate a `ServiceAccount`—you must restart them).

```bash
# 1. Inspect injected environment variables (paths/ARNs only, no secrets)
kubectl exec -n "$NAMESPACE" irsa-test-allowed -- \
  sh -c 'env | grep -E "^AWS_(ROLE_ARN|WEB_IDENTITY_TOKEN_FILE|STS_REGIONAL_ENDPOINTS)="'

# 2. Check mounted projected volume permissions
kubectl exec -n "$NAMESPACE" irsa-test-allowed -- \
  ls -l /var/run/secrets/eks.amazonaws.com/serviceaccount/token

# 3. Decode JWT payload claims WITHOUT printing the raw token/signature
kubectl exec -n "$NAMESPACE" irsa-test-allowed -- \
  sh -c 'cut -d. -f2 "$AWS_WEB_IDENTITY_TOKEN_FILE"' \
  | awk '{pad=(4 - length($0) % 4) % 4; printf "%s%s", $0, substr("====", 1, pad)}' \
  | tr '_-' '/+' \
  | base64 -d \
  | jq '{iss, sub, aud, iat, exp}'
```

Verify that:
- `iss` matches your IAM OIDC provider URL.
- `aud` is `["sts.amazonaws.com"]`.
- `sub` is `system:serviceaccount:irsa-lab:s3-reader-sa`.

---

## Lab 4: Negative Test — Prove Trust Policy Isolation

Two checks confirm another workload cannot hijack the IAM role:

### 4.1 — Pod using the `default` ServiceAccount

```bash
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: irsa-test-default-sa
  namespace: ${NAMESPACE}
spec:
  serviceAccountName: default
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 1000
    fsGroup: 1000
  containers:
    - name: aws-cli
      image: public.ecr.aws/aws-cli/aws-cli:latest
      command: ["sh", "-c", "sleep 3600"]
      env:
        - name: HOME
          value: /tmp
        - name: AWS_DEFAULT_REGION
          value: ${AWS_REGION}
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
      volumeMounts:
        - name: tmp
          mountPath: /tmp
  volumes:
    - name: tmp
      emptyDir: {}
EOF

kubectl wait --for=condition=Ready pod/irsa-test-default-sa -n "$NAMESPACE" --timeout=120s

# Should show node IAM role (or fail if IMDSv2 hop limit = 1)
kubectl exec -n "$NAMESPACE" irsa-test-default-sa -- aws sts get-caller-identity || true

# Must be denied reading lab/hello.txt
kubectl exec -n "$NAMESPACE" irsa-test-default-sa -- \
  aws s3 cp "s3://${BUCKET_NAME}/lab/hello.txt" - || echo "EXPECTED: Denied for default SA"
```

### 4.2 — Different ServiceAccount trying to annotate the SAME Role ARN

```bash
kubectl apply -f - <<EOF
apiVersion: v1
kind: ServiceAccount
metadata:
  name: sneaky-sa
  namespace: ${NAMESPACE}
  annotations:
    eks.amazonaws.com/role-arn: ${ROLE_ARN}
---
apiVersion: v1
kind: Pod
metadata:
  name: irsa-test-sneaky-sa
  namespace: ${NAMESPACE}
spec:
  serviceAccountName: sneaky-sa
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 1000
    fsGroup: 1000
  containers:
    - name: aws-cli
      image: public.ecr.aws/aws-cli/aws-cli:latest
      command: ["sh", "-c", "sleep 3600"]
      env:
        - name: HOME
          value: /tmp
        - name: AWS_DEFAULT_REGION
          value: ${AWS_REGION}
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
      volumeMounts:
        - name: tmp
          mountPath: /tmp
  volumes:
    - name: tmp
      emptyDir: {}
EOF

kubectl wait --for=condition=Ready pod/irsa-test-sneaky-sa -n "$NAMESPACE" --timeout=120s

kubectl exec -n "$NAMESPACE" irsa-test-sneaky-sa -- \
  aws sts get-caller-identity || echo "EXPECTED: AccessDenied on AssumeRoleWithWebIdentity"
```

Result: even though `sneaky-sa` carries the exact same role ARN annotation, STS rejects the JWT because `sub` is `system:serviceaccount:irsa-lab:sneaky-sa` instead of `s3-reader-sa`.

---

## Troubleshooting & Production Considerations

| Symptom | Root Cause | Fix |
|---|---|---|
| `sts get-caller-identity` returns node role ARN | Pod created before SA annotation, or `AWS_ROLE_ARN` not injected | Restart pod; verify `eks.amazonaws.com/role-arn` annotation and mutating webhook logs |
| `PermissionError` reading token file | Pod runs as non-root without matching `fsGroup` | Set `spec.securityContext.fsGroup` to the container's GID |
| `AccessDenied` on `sts:AssumeRoleWithWebIdentity` | Mismatch in `sub`, `aud`, or OIDC provider ARN | Compare decoded JWT `iss`/`sub`/`aud` against the IAM role trust policy |
| `InvalidIdentityToken` | Wrong OIDC issuer registered or cluster recreated | Re-check `cluster.identity.oidc.issuer` vs IAM OIDC provider URL |
| Pods fall back to node instance profile | IMDSv2 hop limit is `2` | Set EC2 launch template `HttpPutResponseHopLimit=1` on worker nodes so pods cannot reach IMDS |

**Additional production notes:**
- **Regional STS endpoints:** Set `eks.amazonaws.com/sts-regional-endpoints: "true"` to avoid latency and blast radius on the global `us-east-1` STS endpoint.
- **IRSA vs EKS Pod Identity:** IRSA relies on per-cluster OIDC providers and `eks.amazonaws.com/role-arn` annotations (still standard across GitOps/multi-cloud OIDC patterns). **EKS Pod Identity** removes per-cluster OIDC trust-policy sprawl and simplifies cross-cluster role reuse via `pods.eks.amazonaws.com`. Choose Pod Identity for new EKS-only workloads unless a Helm chart or Terraform module explicitly requires IRSA.
- **Auditability:** Enable CloudTrail Data Events / Management Events for `AssumeRoleWithWebIdentity` and verify the `principalId` includes the ServiceAccount identity.

---

## Cleanup (Idempotent)

Remove all lab resources without touching your EKS cluster or its OIDC provider:

```bash
bash -euo pipefail -c '
  POLICY_ARN="arn:aws:iam::${ACCOUNT_ID}:policy/${POLICY_NAME}"

  # 1. Kubernetes resources
  kubectl delete namespace "$NAMESPACE" --ignore-not-found --wait=true

  # 2. IAM role & policy (if you used Option B with eksctl, delete the CFN stack via `eksctl delete iamserviceaccount` instead)
  if aws iam get-role --role-name "$ROLE_NAME" >/dev/null 2>&1; then
    aws iam detach-role-policy --role-name "$ROLE_NAME" --policy-arn "$POLICY_ARN" || true
    aws iam delete-role --role-name "$ROLE_NAME"
  fi

  if aws iam get-policy --policy-arn "$POLICY_ARN" >/dev/null 2>&1; then
    aws iam delete-policy --policy-arn "$POLICY_ARN"
  fi

  # 3. S3 objects & bucket
  if aws s3api head-bucket --bucket "$BUCKET_NAME" 2>/dev/null; then
    aws s3 rm "s3://${BUCKET_NAME}" --recursive
    aws s3api delete-bucket --bucket "$BUCKET_NAME" --region "$AWS_REGION"
  fi

  echo "Cleanup complete."
'
```
