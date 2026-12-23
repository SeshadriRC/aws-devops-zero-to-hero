Great! Let's configure your GoDaddy domain `myapp-prac.online` with **AWS Route 53**, step by step.

We'll use your Jenkins EC2 instance as our first practical application. Once this is working, you can use the same domain for other applications such as Grafana, Kubernetes apps and APIs.

## **What we are going to build**

<img width="980" height="432" alt="image" src="https://github.com/user-attachments/assets/e15e48ff-f333-4179-b248-7a1713367600" />


**Overall process:**

1. Get your Jenkins EC2 public IP.
2. Create a Route 53 hosted zone.
3. Copy the four Route 53 nameservers.
4. Update nameservers in GoDaddy.
5. Create a DNS record for Jenkins.
6. Test domain resolution.
7. Configure HTTPS.

Let's do it one step at a time.

## **Step 1 – Get your Jenkins EC2 public IP**

SSH into your Jenkins server and execute:

```bash
curl -s https://checkip.amazonaws.com
```

Example output:

```plaintext
13.xx.xx.xx
```

This is your public IP address.

Keep it handy. We will use it to create the DNS record.

**Important:** If your EC2 instance does not have an Elastic IP, its public IP can change after stopping and starting the instance. For a stable DNS record, associate an Elastic IP.

## **Step 2 – Create a Public Hosted Zone in Route 53**

1. Open the [AWS Route 53 Console](https://console.aws.amazon.com/route53/?utm_source=chatgpt.com).
2. Select **Hosted zones** from the left navigation.
3. Click **Create hosted zone**.
4. Enter the following details:

<img width="952" height="327" alt="image" src="https://github.com/user-attachments/assets/305a5e7c-6fd6-466b-af1b-ecf612fc75e0" />


5\. Click **Create hosted zone**.

You should now see two default records:

- NS (Name Server)
- SOA (Start of Authority)

The NS record contains four AWS nameservers.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon Route 53+1



## **Step 3 – Copy the four Route 53 nameservers**

Open your newly created hosted zone.

You should see something similar to this:

**NS record**

<img width="942" height="272" alt="image" src="https://github.com/user-attachments/assets/6a34b37d-270b-4dee-958b-0bd827e703f2" />


## **Step 4 – Update nameservers in GoDaddy**

Now open your [GoDaddy Domain Portfolio](https://dcc.godaddy.com/domains?utm_source=chatgpt.com).

1. Select `myapp-prac.online`.
2. Open **DNS**.
3. Select **Nameservers**.
4. Click **Change Nameservers**.
5. Select **I'll use my own nameservers**.
6. Enter all four nameservers copied from Route 53.
7. Save and confirm.

[A Simple Guide: Changing Domain DNS Nameservers in GoDaddy | Blitzmetrics](https://images.openai.com/static-rsc-4/yottFEEBDMdvi7Uxqki_lNxPjAcVz8UOqHc3Z45KA7snw9whIbWimzyDTlPEDDXMHJztuMuO8NebcaTHgd8W6C1qe4N1Cq3OcCzPXE7CeOlReG04WHGvm4TQfS7FzjWyS65N1uHLHu8f00EX5hreq61iiFVNTBB9-FStlEfzB-E?purpose=inline)

[blitzmetrics.com](https://blitzmetrics.com/changing-domain-dns-nameservers-in-godaddy/?utm_source=chatgpt.com)

GoDaddy's official instructions: [Change my domain nameservers](https://www.godaddy.com/en-in/help/change-my-domain-nameservers-664?commerce_reseller_content=true%5C\&utm_source=chatgpt.com).



Important

&#x20;Changing nameservers moves DNS management to Route 53. If you already use GoDaddy email or other DNS records, recreate the necessary records in Route 53 before switching.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.godaddy.com\&sz=32)

Domains - GoDaddy Help IN+1



DNS propagation can take up to 48 hours.

## **Step 5 – Create a DNS A record for Jenkins**

After updating nameservers, return to Route 53.

1. Open Hosted zones.
2. Select `myapp-prac.online`.
3. Click **Create record**.
4. Configure:

<img width="973" height="512" alt="image" src="https://github.com/user-attachments/assets/977eb1eb-ab52-4523-98a1-cbb7fe30788c" />


5\. Click **Create records**.

Your DNS mapping will be:

```plaintext
jenkins.myapp-prac.online
             |
             v
       Route 53 A Record
             |
             v
       Jenkins EC2 Elastic IP
```

AWS instructions: [Creating Route 53 records](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-creating.html?trk=article-ssr-frontend-pulse_little-text-block\&utm_source=chatgpt.com).

## **Step 6 – Verify DNS resolution**

From your Jenkins EC2 or local Ubuntu terminal, run:

```bash
nslookup jenkins.myapp-prac.online
```

Or:

```bash
dig jenkins.myapp-prac.online
```

Expected result:

```plaintext
Name:    jenkins.myapp-prac.online
Address: YOUR_ELASTIC_IP
```

You can also check:

```bash
curl -I http://jenkins.myapp-prac.online
```

This last command will work only if Jenkins or a web server is listening on port 80. DNS resolution alone does not make Jenkins accessible over HTTP.

## **Step 7 – Configure HTTPS (after DNS works)**

For a proper setup, I recommend:

```plaintext
Browser
   |
   | HTTPS :443
   v
Application Load Balancer
   |
   | HTTP :8080 (or HTTPS)
   v
Jenkins EC2
```

You can use AWS Certificate Manager (ACM) for a certificate and configure HTTPS on an Application Load Balancer. Restrict direct access to Jenkins port 8080 so users access it through the secured endpoint.


---
# Practicals

- Associated elastic IP address

<img width="1917" height="811" alt="image" src="https://github.com/user-attachments/assets/195af5f5-abcb-4613-9a1b-d1cf7cc00d41" />

<img width="1917" height="872" alt="image" src="https://github.com/user-attachments/assets/7badad49-45ec-44e9-82b6-f14eac95cd13" />

- Hosted zones

<img width="1917" height="831" alt="image" src="https://github.com/user-attachments/assets/a085e78b-0e60-4d08-b8c3-cccd6e045c22" />

<img width="1917" height="946" alt="image" src="https://github.com/user-attachments/assets/0dfbcd8b-75e0-4dfd-9d52-36c1eb71b796" />

<img width="1917" height="870" alt="image" src="https://github.com/user-attachments/assets/4da4e137-db98-417c-bb63-24c268a17477" />

<img width="1908" height="906" alt="image" src="https://github.com/user-attachments/assets/40b82f23-f378-4baf-bc88-c57d1a40412a" />

<img width="1917" height="965" alt="image" src="https://github.com/user-attachments/assets/df839a3d-72c2-4b2a-a6e5-1afa7ddd9daf" />

## Step 4 – Update nameservers in GoDaddy

<img width="1917" height="952" alt="image" src="https://github.com/user-attachments/assets/ae502255-de9b-4b71-8ec1-d15e51d47c1b" />

<img width="1915" height="817" alt="image" src="https://github.com/user-attachments/assets/52d8c211-95a0-43e8-846a-eed35bd5eb66" />

<img width="987" height="767" alt="image" src="https://github.com/user-attachments/assets/98a14063-a94b-415c-8eb1-013d9a845817" />

<img width="1917" height="946" alt="image" src="https://github.com/user-attachments/assets/1a756d21-d41b-43f0-9fc4-5f863f2255b6" />

## Step 5 - Create a record

<img width="1934" height="956" alt="image" src="https://github.com/user-attachments/assets/ec92610c-02b4-4408-9acc-900874851cbe" />

<img width="1917" height="692" alt="image" src="https://github.com/user-attachments/assets/a7342370-abda-474b-bea3-7e298697abe2" />

<img width="1917" height="842" alt="image" src="https://github.com/user-attachments/assets/826ce38e-cf3c-4be1-8cac-f862b01e4066" />


## Step 6 - Verify DNS Resolution

<img width="1058" height="342" alt="image" src="https://github.com/user-attachments/assets/45aae6e1-08f0-4f94-9dcf-706e14a6fec1" />

<img width="1396" height="766" alt="image" src="https://github.com/user-attachments/assets/cae2b577-2a14-4e7b-8e34-27181d568307" />
