## Why does IRSA need EKS?

IRSA allows a Kubernetes ServiceAccount to assume an AWS IAM Role without storing AWS Access Keys or Secret Access Keys inside a pod.

<img width="982" height="530" alt="image" src="https://github.com/user-attachments/assets/a0d05ab5-f981-4f8c-bec7-80db97e1b7fa" />


### **1. CLI approach**

```
eksctl utils associate-iam-oidc-provider \
    --region us-east-1 \
    --cluster observability \
    --approve
```

This explicitly associates the IAM OIDC provider with an already-created EKS cluster.

### **2. YAML approach**

```
iam:
  withOIDC: true
```

This instructs `eksctl` to associate the IAM OIDC provider when creating the cluster.

### **Difference**

| CLI                                  | YAML                                  |
| ------------------------------------ | ------------------------------------- |
| Imperative approach                  | Declarative approach                  |
| Explicitly executes OIDC association | Defines OIDC as desired configuration |
| Useful for an existing cluster       | Useful during cluster provisioning    |

### **Why do we need OIDC in EKS?**

OIDC enables **IAM Roles for Service Accounts (IRSA)**.

For example:

Suppose your application runs inside an EKS pod and needs to access an AWS S3 bucket.

Without IRSA, you might have to configure AWS credentials manually.

With IRSA:

1. Create an IAM role with S3 permissions.
2. Associate the IAM role with a Kubernetes ServiceAccount.
3. Configure the application pod to use that ServiceAccount.
4. The pod obtains temporary AWS credentials through OIDC-based federation.

**Interview-ready answer:**

"Both commands enable the IAM OIDC identity provider for an EKS cluster. In the CLI approach, we explicitly associate the provider using `eksctl utils`. In the YAML approach, we set `withOIDC: true`, so eksctl handles the association during cluster provisioning."

**Remember:** OIDC association alone doesn't create IAM roles or grant S3 permissions. Those are separate configurations.
