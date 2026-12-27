## What is Federation

---

# **OIDC (OpenID Connect) – Explained from a DevOps perspective**

In DevOps, **OIDC is mainly used to provide secure, passwordless authentication between CI/CD pipelines, Kubernetes workloads and cloud platforms such as AWS.**

It helps us avoid storing long-lived credentials such as AWS Access Keys and Secret Access Keys in Jenkins, GitHub Actions or Kubernetes applications.

Let's understand it through practical DevOps scenarios.

## **1. Why do we need OIDC in DevOps?**

Consider this scenario:

You have a GitHub Actions pipeline that builds a Docker image and deploys it to AWS EKS.

To deploy the application, your pipeline needs AWS permissions.

Traditionally, you might configure:

```
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
```

inside GitHub repository secrets.

This approach has some problems:

- Credentials are long-lived.
- Credentials need periodic rotation.
- If credentials are exposed, someone could misuse them.
- Managing credentials across multiple pipelines becomes difficult.

**OIDC solves this problem using temporary credentials.**

Instead of storing AWS access keys, GitHub Actions gets an identity token and exchanges it for temporary AWS credentials.

## **2. How OIDC works in a DevOps CI/CD pipeline**

[Replacing Static AWS Credentials in CI/CD with GitHub OIDC (A Practical DevOps Lab) - DEV Community](https://images.openai.com/static-rsc-4/nbm1Vc2eOCZuNcb74w5roBRAThCCp6xUprOVO6hQlXjo6chRJZjz1r-jeJb9pJ2aUgrKurB5KtQ5FZ-okFaTZN3w8yIk8p4cqPxxioKrW_kmokQ_vZYo1-lf4NQovk3ciqz_Yq8wnlg3rFI1KqPqKBGqrAKlWl5HFyKBfYo7z3A?purpose=inline)

[dev.to](https://dev.to/iuri_covaliov/replacing-static-aws-credentials-in-cicd-with-github-oidc-a-practical-devops-lab-2222?utm_source=chatgpt.com)

Let's break down the flow.

Suppose you have a GitHub Actions pipeline that deploys an application to AWS.

**Step 1: Configure OIDC provider in AWS IAM**

- Register GitHub Actions as an OIDC identity provider in AWS.
- Configure the GitHub OIDC issuer URL.
- AWS establishes trust with GitHub's identity provider.

**Step 2: Create an IAM role**

Create an IAM role with a trust policy that allows a specific GitHub repository and branch to assume the role.

For example:

```
Repository: SeshadriRC/my-app
Branch: main
```

**Step 3: GitHub Actions requests an OIDC token**

When the pipeline runs, GitHub Actions requests an identity token from GitHub's OIDC provider.

**Step 4: AWS validates the token**

The pipeline sends the token to AWS STS using:

```
AssumeRoleWithWebIdentity
```

AWS checks:

- Token issuer
- Token audience
- Repository identity
- Branch or environment restrictions

**Step 5: AWS provides temporary credentials**

If the token satisfies the IAM trust policy, AWS STS returns temporary credentials:

- Access Key ID
- Secret Access Key
- Session Token

**Step 6: Deploy the application**

The pipeline uses those temporary credentials to access AWS services such as ECR, EKS, S3 or CloudFormation, subject to the IAM permissions granted.

The credentials expire automatically.



Key advantage

&#x20;No permanent AWS access keys need to be stored in GitHub Secrets.



## **3. Practical example – GitHub Actions with AWS OIDC**

Consider this simplified GitHub Actions workflow.

```
name: Deploy Application

on:
  push:
    branches:
      - main

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/GitHubDeployRole
          aws-region: ap-south-1

      - name: Verify AWS identity
        run: aws sts get-caller-identity

      - name: Deploy application
        run: |
          aws eks update-kubeconfig \
            --name my-eks-cluster \
            --region ap-south-1
```

Important points:

- `id-token: write` allows the GitHub workflow to request an OIDC token.
- `role-to-assume` specifies the IAM role.
- `configure-aws-credentials` exchanges the OIDC token for temporary AWS credentials.
- `aws sts get-caller-identity` verifies the assumed AWS identity.

The IAM role also needs suitable permissions to access EKS, and the IAM principal must be authorized by the EKS access configuration or Kubernetes RBAC.

## **4. OIDC in Kubernetes – EKS with IRSA**

This is another important DevOps use case.

Consider an application running inside an EKS cluster.

The application needs to access an S3 bucket.

Without OIDC, developers might store AWS credentials inside Kubernetes Secrets.

With OIDC and IRSA (IAM Roles for Service Accounts), we can avoid that.

[Medium](https://images.openai.com/static-rsc-4/5STCz0mAGgFK8l39scBgvdRTirPB1SGNCxZVTaiDUIQgaaaSZcE2DovoGNmHewYMpIXMFRrso-bZHO9NmM1tRm9yolWM2j20WykldDFHnwZ4D9QOEcM11s0vhbvrDE2B_2CpXjGWgJMcubi7xnPcDGXOxoYIb6fnx0gM3vnZqYs?purpose=inline)

[medium.com](https://medium.com/%40anjalimore689/understanding-aws-application-load-balancer-smarter-traffic-routing-for-modern-applications-8a0fc2778ff0?utm_source=chatgpt.com)

The authentication flow:

1. Create an EKS cluster.
2. Associate the cluster's OIDC provider with AWS IAM.
3. Create an IAM role.
4. Configure its trust policy for a specific Kubernetes ServiceAccount.
5. Annotate the ServiceAccount with the IAM role ARN.
6. Deploy the application using that ServiceAccount.
7. The EKS workload identity token is exchanged through AWS STS.
8. The application receives temporary AWS credentials.
9. The application accesses S3.

Example ServiceAccount:

```
apiVersion: v1
kind: ServiceAccount
metadata:
  name: s3-access-sa
  namespace: default
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/S3AccessRole
```

The important point is that the IAM role is associated with the Kubernetes ServiceAccount, not directly with the application pod.

### **IRSA vs traditional credentials**

| Traditional approach                  | OIDC with IRSA                                    |
| ------------------------------------- | ------------------------------------------------- |
| Store AWS access keys                 | No permanent access keys                          |
| Manage credential rotation            | Temporary credentials rotate automatically        |
| Credentials may be shared             | IAM permissions can be scoped to a ServiceAccount |
| Higher credential management overhead | Identity-based authentication                     |

**Advanced interview point:** EKS also supports EKS Pod Identity, which is a separate mechanism. Don't confuse it with IRSA, although both provide IAM permissions to workloads.

## **5. OIDC in your DevOps project – practical scenarios**

You can encounter OIDC in several places:

| Technology      | OIDC usage                                                               |
| --------------- | ------------------------------------------------------------------------ |
| GitHub Actions  | Authenticate to AWS without stored access keys                           |
| AWS EKS         | Provide IAM permissions to Kubernetes workloads through IRSA             |
| Jenkins         | Federate Jenkins workloads with cloud identity providers                 |
| Azure DevOps    | Authenticate to cloud resources using workload identity federation       |
| Kubernetes      | Authenticate users through external identity providers                   |
| HashiCorp Vault | Authenticate Kubernetes workloads using supported JWT/OIDC-based methods |

One important distinction: OIDC is an authentication mechanism. It does not itself grant permissions to AWS resources. IAM policies and Kubernetes authorization determine what the authenticated identity can do.

## **6. Important DevOps interview questions**

**Q1. What is OIDC?**

OIDC is an authentication protocol built on OAuth 2.0. In DevOps, it is used for secure identity federation between CI/CD pipelines, Kubernetes workloads and cloud providers without requiring long-lived credentials.

**Q2. What is the difference between OIDC and OAuth?**

- OIDC: Authentication – Who are you?
- OAuth 2.0: Authorization – What are you allowed to access?

**Q3. What is an OIDC provider in AWS?**

It is an identity provider registered in AWS IAM that allows AWS to trust an external identity provider and validate its tokens.

**Q4. What is AssumeRoleWithWebIdentity?**

It is an AWS STS API operation that exchanges a valid OIDC identity token for temporary AWS credentials.

**Q5. Why is OIDC more secure than storing AWS access keys in GitHub Secrets?**

OIDC avoids maintaining long-lived AWS credentials. It uses short-lived tokens and temporary credentials, with trust policies that can restrict which repository, branch or workflow can assume an IAM role.

**Q6. What happens if the OIDC trust relationship is incorrect?**

AWS STS rejects the role assumption request, and the pipeline may receive an `AccessDenied` error.

## **7. Test your understanding – interview practice**

**OIDC knowledge check**

4/4 answered

**1. Your GitHub Actions pipeline needs to deploy an application to AWS. What is the main advantage of OIDC?**

It removes the need for Docker

It avoids storing long-lived AWS credentials

It replaces IAM policies

It automatically creates an EKS cluster

Correct

OIDC enables the pipeline to exchange an identity token for temporary AWS credentials.

**2. Which AWS service exchanges the OIDC token for temporary credentials?**

Amazon EC2

Amazon S3

AWS STS

Amazon CloudWatch

Correct

AWS Security Token Service provides AssumeRoleWithWebIdentity.

**3. In EKS IRSA, what is associated with the IAM role?**

Kubernetes ServiceAccount

Docker image

NodePort

PersistentVolume

Correct

The Kubernetes ServiceAccount is identified in the IAM role trust policy and annotated with the role ARN.

**4. Does OIDC itself decide what AWS resources a workload can access?**

Yes, always

No, IAM permissions determine access

Only for S3

Only for EC2

Correct

OIDC establishes identity. IAM policies authorize access to AWS resources.

**Your score: 4/4**

Try again

**My recommendation:** For your DevOps interviews, focus on these two OIDC scenarios in depth:

1. GitHub Actions → OIDC → AWS STS → IAM Role → EKS deployment.
2. EKS ServiceAccount → OIDC → AWS STS → IAM Role → S3 access.

If you can explain these two flows with a diagram and troubleshoot an `AccessDenied` error, you'll have a strong practical understanding of OIDC.

---
**Federation means establishing a trusted relationship between two different systems so that one system can recognize and trust the identity authenticated by another system.**

Let's understand this using our GitHub Actions + AWS example.

### **Without federation**

Imagine GitHub Actions wants to access AWS.

1. You create an AWS IAM User.
2. Generate Access Key and Secret Access Key.
3. Store them in GitHub Secrets.
4. GitHub Actions uses those credentials to access AWS.

Here, you're manually sharing AWS credentials with GitHub.

### **With federation (OIDC)**

Instead:

1. GitHub Actions requests an identity token from GitHub.
2. AWS trusts GitHub through an OIDC Identity Provider configuration.
3. GitHub presents its token to AWS STS.
4. AWS verifies the token and checks its IAM Role trust policy.
5. AWS STS issues temporary credentials.

No permanent AWS credentials need to be stored in GitHub.

### **Visual comparison**

**Without federation**

<img width="931" height="277" alt="image" src="https://github.com/user-attachments/assets/d36dfd63-3b9f-4d85-9743-1bfdf9b882b3" />


**With federation**

<img width="858" height="381" alt="image" src="https://github.com/user-attachments/assets/b34849a9-d837-4037-99c5-7b1e13915d48" />


Temporary credentials

AWS Resources

### **Remember this for interviews**

**Identity federation** is a mechanism that allows one system to trust the identity authenticated by another system, without requiring separate long-term credentials.

For example:

- GitHub Actions → AWS using OIDC.
- Kubernetes ServiceAccount → AWS using IRSA.
- Corporate identity provider → AWS using SAML federation.

**Simple analogy:** You have an employee ID issued by Company A. Company B trusts Company A's identity verification, so you don't need to create an entirely new identity in Company B. That's the basic idea behind federation.

---
