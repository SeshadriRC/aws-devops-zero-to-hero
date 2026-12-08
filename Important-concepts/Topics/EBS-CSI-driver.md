Both methods install the **AWS EBS CSI Driver** in your EKS cluster, but they use different installation mechanisms and handle AWS IAM integration differently.

The important distinction is:

- **Method 1:** Install the driver as an Amazon EKS managed add-on using `eksctl`.
- **Method 2:** Install the driver directly using Kubernetes manifests from the AWS EBS CSI Driver GitHub repository.

Let's break this down.

## **1. Method 1 – EKS managed add-on**

Your commands:

**Step 1: Create IAM role**

```
eksctl create iamserviceaccount \
  --name ebs-csi-controller-sa \
  --namespace kube-system \
  --cluster observability \
  --role-name AmazonEKS_EBS_CSI_DriverRole \
  --role-only \
  --attach-policy-arn arn:aws:iam::aws:policy/service-role/AmazonEKS_EBS_CSI_DriverPolicy \
  --approve
```

This creates an IAM role and configures the trust relationship for the Kubernetes ServiceAccount.

**Step 2: Retrieve IAM role ARN**

```
ARN=$(aws iam get-role \
  --role-name AmazonEKS_EBS_CSI_DriverRole \
  --query 'Role.Arn' \
  --output text)
```

**Step 3: Install the EBS CSI Driver**

```
eksctl create addon \
  --cluster observability \
  --name aws-ebs-csi-driver \
  --version latest \
  --service-account-role-arn $ARN \
  --force
```

Here, EKS manages the add-on lifecycle.

Managed add-on

- AWS manages add-on deployment and lifecycle.
- EKS handles add-on version management.
- You can update the add-on through EKS.
- You can monitor its health through EKS add-on status.

## **2. Method 2 – Self-managed installation using Kubernetes manifests**

Your command:

```
kubectl apply -k \
  "github.com/kubernetes-sigs/aws-ebs-csi-driver/deploy/kubernetes/overlays/stable/?ref=release-1.44"
```

This uses **Kustomize** to download and apply Kubernetes manifests from the GitHub repository.

Self-managed installation

Here is what happens:

1. Kustomize retrieves the EBS CSI Driver Kubernetes manifests.
2. Kubernetes creates the required resources.
3. Deployments and DaemonSets are created.
4. Controller and node components start running.
5. The CSI driver registers with Kubernetes.

You are responsible for managing driver upgrades, configuration and lifecycle.

**Important:** This command alone does not configure AWS IAM permissions. You must separately configure IAM access for the controller ServiceAccount, for example, by annotating it with the IAM role ARN when using IRSA.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon EKS+1



## **3. Comparison**

| Feature           | EKS managed add-on            | Self-managed                   |
| ----------------- | ----------------------------- | ------------------------------ |
| Installation      | `eksctl create addon`         | `kubectl apply -k`             |
| Source            | AWS EKS add-on                | GitHub                         |
| Lifecycle         | AWS managed                   | User managed                   |
| Version upgrades  | Through EKS add-on management | You manage upgrades            |
| IAM configuration | Configure add-on role         | Configure ServiceAccount       |
| Configuration     | EKS add-on configuration      | Kubernetes manifests/Kustomize |
| Maintenance       | Less operational effort       | More operational effort        |

## **4. How to verify the installation**

For either method, you can check:

```
# Check CSI controller pods
kubectl get pods -n kube-system | grep ebs-csi

# Check CSI node DaemonSet
kubectl get daemonset -n kube-system

# Check CSI driver registration
kubectl get csidriver

# Check EKS managed add-on status
aws eks describe-addon \
  --cluster-name observability \
  --addon-name aws-ebs-csi-driver \
  --region us-east-1
```

## **5. My recommendation**

For your EKS observability project, I recommend **Method 1 – EKS managed add-on**.

AWS also recommends the managed add-on approach to reduce operational effort.&#x20;





One more important point: Don't install both methods on the same cluster without a planned migration. You could end up with conflicting driver installations.

<img width="1012" height="627" alt="image" src="https://github.com/user-attachments/assets/ba78db76-a452-4019-9639-fa8a59d76e9f" />



**Interview question to remember:** What is the difference between an EBS CSI controller and an EBS CSI node plugin?

The controller handles volume provisioning and AWS API operations. The node plugin runs on worker nodes and handles volume attachment-related node operations and mounting.

One modernisation note: your IAM policy `AmazonEBSCSIDriverPolicy` is an older policy choice. AWS now documents `AmazonEBSCSIDriverPolicyV2` as an option for IRSA. Also, EKS Pod Identity is another supported way to provide credentials.&#x20;


