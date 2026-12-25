Let's set up **AWS IAM Identity Center (SSO)** on your AWS account and connect it to your WSL2 Ubuntu machine.

Our goal is to run Terraform from WSL2 without saving long-term AWS Access Keys or Secret Access Keys.

We'll do this in five stages:

1. Enable IAM Identity Center in AWS.
2. Create an SSO user.
3. Give that user permission to access your AWS account.
4. Configure AWS CLI SSO in WSL2.
5. Connect Terraform to AWS and test it.

## **Step 1: Enable AWS IAM Identity Center**

1. Log in to the [AWS Management Console](https://console.aws.amazon.com/?utm_source=chatgpt.com).
2. Search for **IAM Identity Center**.
3. Open it.
4. Click **Enable**.
5. Choose the recommended organization instance if prompted, and complete the setup.

You need permission to enable IAM Identity Center. If AWS asks you to enable AWS Organizations, follow the console prompts.

## **Step 2: Create an SSO user**

Inside the IAM Identity Center console:

1. Open **Users**.
2. Click **Add user**.
3. Enter:
   - Username: `terraform-user`
   - Email: your email address
   - First name and last name.
4. Click **Next** and complete the user creation.

AWS will send an invitation to your email. Accept it and set your password.

See [AWS user creation documentation](https://docs.aws.amazon.com/singlesignon/latest/userguide/addusers.html?utm_source=chatgpt.com).

## **Step 3: Give the user AWS account permissions**

Your SSO user needs permission to create AWS resources through Terraform.

1. Open **AWS accounts** in IAM Identity Center.
2. Select your AWS account.
3. Click **Assign users or groups**.
4. Select the user `terraform-user`.
5. Click **Next**.
6. Create or select a permission set.

For our EC2 practice project, choose:

**PowerUserAccess**

Recommended for this lab

Allows access to most AWS services and resource operations, but not unrestricted IAM administration.

7. Select `PowerUserAccess`.
8. Click **Next**, then **Submit**.

This gives your SSO user the permissions needed for our current Terraform EC2 lab.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

AWS IAM Identity Center+2



## **Step 4: Configure AWS CLI in WSL2 Ubuntu**

Now switch to your WSL2 Ubuntu terminal.

First, check whether AWS CLI is installed:

```bash
aws --version
```

You should have AWS CLI version 2.

If it isn't installed, follow the [AWS CLI installation guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html?utm_source=chatgpt.com).

Now configure SSO:

```bash
aws configure sso --profile terraform-lab
```

It will ask you several questions.

| Prompt                  | What to enter                   |
| ----------------------- | ------------------------------- |
| SSO session name        | `terraform-session`             |
| SSO start URL           | Your AWS access portal URL      |
| SSO region              | Your IAM Identity Center region |
| SSO registration scopes | `sso:account:access`            |

The start URL and SSO region are available from your AWS access portal.

Next:

- Your browser will open for authentication.
- Log in using your SSO user.
- Authorize the AWS CLI.
- Select your AWS account.
- Select `PowerUserAccess`.
- Default client region: `ap-south-1`
- Default output format: `json`

The CLI saves the configuration in `~/.aws/config`.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

AWS Command Line Interface+1



## **Step 5: Test AWS authentication**

Run:

```bash
aws sso login --profile terraform-lab
```

Then:

```bash
aws sts get-caller-identity --profile terraform-lab
```

Expected output will look similar to this (example only):

```json
{
    "UserId": "EXAMPLE",
    "Account": "123456789012",
    "Arn": "arn:aws:sts::123456789012:assumed-role/AWSReservedSSO_PowerUserAccess_XXXXX/terraform-user"
}
```

Authentication successful

You have now authenticated without creating long-term Access Keys or Secret Access Keys.

## **Step 6: Connect Terraform to this SSO profile**

Open your Terraform project's `providers.tf`.

Add the profile:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region  = "ap-south-1"
  profile = "terraform-lab"
}
```

Now run:

```bash
terraform init
terraform validate
terraform plan
```

Terraform will use your SSO profile.

Whenever your SSO session expires, authenticate again:

```bash
aws sso login --profile terraform-lab
```

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

AWS Command Line Interface+1

## **Let's do this practically**

Don't try all six steps at once.

**First, complete Step 1 and tell me:**

Have you successfully enabled IAM Identity Center in your AWS account?

Once you confirm, we'll proceed to creating the user together.

# Practicals

<img width="1917" height="831" alt="Screenshot 2026-12-25 065155" src="https://github.com/user-attachments/assets/cc5ea4c8-685d-4cf9-936b-793f8b3daa34" />

<img width="1917" height="870" alt="Screenshot 2026-12-25 065353" src="https://github.com/user-attachments/assets/030a2fb2-827b-4e6d-8ef0-cc4dbaacc268" />

<img width="1917" height="865" alt="Screenshot 2026-12-25 065411" src="https://github.com/user-attachments/assets/c23bdbde-a19a-43d4-bf78-f0e7966408b1" />

<img width="1917" height="881" alt="Screenshot 2026-12-25 065504" src="https://github.com/user-attachments/assets/0e41e046-e15a-4d09-8499-a92a640347b4" />

<img width="1917" height="577" alt="Screenshot 2026-12-25 065521" src="https://github.com/user-attachments/assets/86a37b7e-11c9-4cc2-95ff-557dc101fb90" />

<img width="1917" height="866" alt="Screenshot 2026-12-25 065639" src="https://github.com/user-attachments/assets/9f7b01e4-20be-47b1-8b1d-5c3a8480d60f" />

<img width="1917" height="532" alt="Screenshot 2026-12-25 065655" src="https://github.com/user-attachments/assets/65b0fc0f-de58-42fa-a996-4f619f0e845d" />

<img width="1917" height="623" alt="Screenshot 2026-12-25 065742" src="https://github.com/user-attachments/assets/9e5d9192-da54-40d6-82e2-9127b802c220" />

<img width="1917" height="722" alt="Screenshot 2026-12-25 065838" src="https://github.com/user-attachments/assets/b82707d6-b3b7-4c82-aace-c9984a472b3d" />

<img width="1917" height="597" alt="Screenshot 2026-12-25 065956" src="https://github.com/user-attachments/assets/31f430ef-81a6-48a6-84cf-9c5a1183482a" />

<img width="1917" height="761" alt="Screenshot 2026-12-25 070048" src="https://github.com/user-attachments/assets/66135ae5-d67e-4b7b-91e5-6948ddd885fd" />

<img width="1917" height="647" alt="Screenshot 2026-12-25 070102" src="https://github.com/user-attachments/assets/9e25e099-33b0-4414-8b05-d274ffc7648c" />

<img width="1811" height="840" alt="Screenshot 2026-12-25 070149" src="https://github.com/user-attachments/assets/f880321b-26c2-4f91-89c1-1472779ad3b2" />

<img width="1917" height="936" alt="Screenshot 2026-12-25 070251" src="https://github.com/user-attachments/assets/55288344-d2da-4872-b610-ff3ca3ac50ec" />

<img width="1917" height="813" alt="Screenshot 2026-12-25 070316" src="https://github.com/user-attachments/assets/cee2788f-33a2-4cda-8379-812dd7711b55" />

<img width="1917" height="837" alt="Screenshot 2026-12-25 070514" src="https://github.com/user-attachments/assets/b63961fa-afe5-47a9-af62-ac814546a43c" />

<img width="1917" height="646" alt="Screenshot 2026-12-25 070546" src="https://github.com/user-attachments/assets/4d10593a-967d-4eb3-9f5d-e1bd9b02397c" />


<img width="1917" height="852" alt="image" src="https://github.com/user-attachments/assets/cb317680-7813-4995-9a17-a0fa43fea368" />

<img width="1917" height="862" alt="image" src="https://github.com/user-attachments/assets/51159301-8dfc-44e2-aa86-4a2dbed6bc3a" />

<img width="1917" height="751" alt="image" src="https://github.com/user-attachments/assets/258cdeca-9600-48b4-84e5-774dd663f6fa" />

## Assign permission sets

- First we need to create a permission set, but missed the screenshot

<img width="1915" height="745" alt="Screenshot 2026-12-25 071132" src="https://github.com/user-attachments/assets/1cbe7fbf-97f6-47cc-a4db-3608fc7bada6" />

<img width="1917" height="860" alt="Screenshot 2026-12-25 071141" src="https://github.com/user-attachments/assets/5749672d-e7a3-4375-9b5d-2744ccc11b15" />

<img width="1917" height="817" alt="Screenshot 2026-12-25 071315" src="https://github.com/user-attachments/assets/ca5571d3-74e5-4a3f-93db-2018e518f3ea" />

<img width="1917" height="818" alt="Screenshot 2026-12-25 071329" src="https://github.com/user-attachments/assets/0477ce9f-9fc5-471a-86d4-234df5a46bf6" />

<img width="1917" height="828" alt="Screenshot 2026-12-25 071352" src="https://github.com/user-attachments/assets/c8ad013f-4954-4f66-8f56-6c6a84c9624a" />

- Now Assign the permission set to `terraform-user` account

<img width="1917" height="631" alt="image" src="https://github.com/user-attachments/assets/48ffa296-20fa-41a8-a11e-04660c7c423f" />

<img width="1917" height="858" alt="image" src="https://github.com/user-attachments/assets/931fdbe5-f338-4077-bda6-96f6dfb2b44f" />

<img width="1917" height="778" alt="image" src="https://github.com/user-attachments/assets/36215865-8e75-4ad1-9011-1558297fca78" />

<img width="1917" height="585" alt="image" src="https://github.com/user-attachments/assets/ac17c277-03fe-4c63-bd33-9bb2aff9d2ea" />

<img width="1917" height="456" alt="image" src="https://github.com/user-attachments/assets/481b9116-d6b2-43f1-8ea1-0386fafaa9d3" />

<img width="1915" height="802" alt="image" src="https://github.com/user-attachments/assets/a481d2ed-2382-44c0-8980-664bfb042500" />

- Follow CLI Steps

<img width="1917" height="435" alt="image" src="https://github.com/user-attachments/assets/2707d7e8-1142-4552-8ba5-1769343b5bc2" />

- Open browser

<img width="1912" height="893" alt="image" src="https://github.com/user-attachments/assets/71342a54-25fc-47b2-9ca4-dd22a56fa7af" />

<img width="1645" height="372" alt="image" src="https://github.com/user-attachments/assets/c20ff7bb-6733-405f-9e52-10b8f765076d" />

<img width="1917" height="826" alt="image" src="https://github.com/user-attachments/assets/1a62a803-a898-49fe-8d79-018edd9fb28e" />

<img width="1401" height="207" alt="image" src="https://github.com/user-attachments/assets/edc53bc6-2837-4eab-94c9-2978c6dbd487" />
