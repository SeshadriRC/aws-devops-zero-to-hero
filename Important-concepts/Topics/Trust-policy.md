# **AWS IAM Trust Policy – Explanation + Practical Lab**

A **Trust Policy** in AWS defines **WHO is allowed to assume an IAM role**.

Let's understand this using a practical DevOps example.

## **1. First, understand the difference**

AWS IAM Role has two important concepts:

| Policy            | Purpose                                 |
| ----------------- | --------------------------------------- |
| Trust Policy      | Who can assume the role?                |
| Permission Policy | What can the role do after assuming it? |

Think of an office building:

- Trust Policy = Who is allowed to enter the building?
- Permission Policy = What rooms are they allowed to access?

### **Example**

Suppose you have an EC2 instance that needs to access an S3 bucket.

You don't want to store AWS access keys inside the EC2 instance.

Instead:

1. Create an IAM Role.
2. Configure its Trust Policy to allow EC2 to assume the role.
3. Attach an S3 permission policy to the role.
4. Attach the role to the EC2 instance.
5. EC2 automatically receives temporary credentials.

<img width="890" height="407" alt="image" src="https://github.com/user-attachments/assets/0e6275dc-1797-44ef-8a35-c71080535b39" />


## **2. Let's do a simple practical lab**



Hands-on lab

**EC2 → IAM Role → S3**



**Objective:** Allow an EC2 instance to access AWS S3 without storing AWS access keys on the server.

### **Step 1: Create an IAM Role**

1. Open AWS Console.
2. Search for **IAM**.
3. Go to Roles → Create role.
4. Select:
   - Trusted entity type: AWS service
   - Use case: EC2
5. Click Next.

AWS automatically generates the following Trust Policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

**Understand this JSON:**

| JSON field | Meaning          |
| ---------- | ---------------- |
| Effect     | Allow the action |
| Principal  | EC2 service      |
| Action     | sts:AssumeRole   |

The important part is:

```json
"Principal": {
  "Service": "ec2.amazonaws.com"
}
```

This means EC2 is trusted to assume this IAM Role.

And:

```json
"Action": "sts:AssumeRole"
```

This allows EC2 to assume the role and obtain temporary credentials.

### **Step 2: Attach a Permission Policy**

Now attach the permission policy.

For this simple lab, select:

`AmazonS3ReadOnlyAccess`

This gives the role read-only access to S3.

Name the role:

```plaintext
EC2-S3-ReadOnly-Role
```

Click Create role.

Important: This permission policy does not decide who can assume the role. That is the job of the Trust Policy.

### **Step 3: Attach the IAM Role to EC2**

1. Open EC2 Console.
2. Select an existing EC2 instance.
3. Go to Actions → Security → Modify IAM role.
4. Select `EC2-S3-ReadOnly-Role`.
5. Click Update IAM role.

Now your EC2 instance can assume this role.

### **Step 4: Connect to EC2 and test**

SSH into your EC2 instance.

Check whether AWS CLI is installed:

```bash
aws --version
```

Now execute:

```bash
aws sts get-caller-identity
```

Expected output will contain something similar to:

```json
{
    "UserId": "AROAXXXXX:i-0123456789",
    "Account": "123456789012",
    "Arn": "arn:aws:sts::123456789012:assumed-role/EC2-S3-ReadOnly-Role/i-0123456789"
}
```

<img width="1715" height="613" alt="image" src="https://github.com/user-attachments/assets/0b35f20e-b3c1-4d17-bb62-450d784bfd3e" />


Notice:

```plaintext
assumed-role/EC2-S3-ReadOnly-Role/
```

This confirms that your EC2 instance is operating with the IAM Role's temporary credentials.

Now test S3:

```bash
aws s3 ls
```

If successful, your EC2 instance can list S3 buckets.

Practical result

You have successfully configured:

```plaintext
EC2 Instance
     |
     | AssumeRole
     v
IAM Trust Policy
     |
     | Allows EC2
     v
IAM Role
     |
     | Permission Policy
     v
Amazon S3 (Read Only)
```

## **3. Where is the Trust Policy used in real DevOps projects?**

You will encounter it in several scenarios:

| Scenario                                   | Trusted entity                                       |
| ------------------------------------------ | ---------------------------------------------------- |
| EC2 accessing S3                           | EC2 service                                          |
| Lambda accessing DynamoDB                  | Lambda service                                       |
| EKS pods accessing AWS services using IRSA | OIDC identity provider                               |
| GitHub Actions deploying to AWS            | GitHub OIDC identity provider                        |
| Jenkins accessing AWS                      | EC2 service, EKS OIDC or another configured identity |

For example, in your Databricks + AWS project, OIDC-based role assumption is particularly relevant. An external workload can assume an AWS IAM role without storing long-lived AWS access keys, provided the trust policy validates the expected OIDC identity.

## **4. Test your understanding**

**1. What does a Trust Policy define?**

What an IAM role can access

Who can assume an IAM role

How much an IAM role costs

Correct! Trust Policy defines the trusted principal that can assume the role.

**2. In our EC2 practical, what does ec2.amazonaws.com represent?**

Permission policy

Trusted principal

S3 bucket

Correct! It identifies the EC2 service as the trusted entity.

**3. Which policy allows the role to read S3 data?**

Trust Policy

Permission Policy

Route Table

Correct! The permission policy defines what actions the assumed role can perform.

**Your score: 3/3**

Try again

**My suggestion:** Complete this EC2 → IAM Role → S3 lab once. Then learn OIDC-based role assumption, which is a very important topic for modern DevOps, Terraform, GitHub Actions and EKS.
