# 🛡️ Domain 1: Design Secure Access to AWS Resources

## 📌 Core Concepts

- **Security** is a **top-level priority** when designing AWS architectures.
- Secure **access** involves:
  - Who/what can **launch, terminate, or interact** with AWS resources
  - **When** and **how** access is given
  - Managing operational permissions

---

## 🧱 AWS Fundamentals to Know

- **Shared Responsibility Model**
- **AWS Global Infrastructure**
- **Resiliency types** of AWS services (Zonal, Regional, Global)

---

## ☁️ Cloud Environments

Understand how to **design secure access** in:

| Environment     | Description                     |
|------------------|----------------------------------|
| **Public Cloud** | AWS, Azure, etc. (owned by providers) |
| **Private Cloud** | Owned and operated internally     |
| **Hybrid Cloud** | Mix of public and private clouds |
| **Multi-Cloud**  | Multiple cloud providers         |

---

## 🔐 IAM (Identity & Access Management)

- **Global service** (applies across all Regions)
- Root user has **full permissions** → high risk
  - Use **MFA**
  - **Avoid using root** for daily tasks

### 🧠 Key Concepts:

| IAM Component | Notes |
|---------------|-------|
| **Users**     | Start with no permissions |
| **Groups**    | Collections of users with shared policies |
| **Roles**     | Temporary credentials, useful for services and federation |
| **Policies**  | Define permissions using JSON documents |

- Follow **principle of least privilege**
- Understand **assume role** and **STS (Security Token Service)** usage
- Know how to integrate with **external identity providers** (e.g., Active Directory)

---

## 🧾 IAM Policy Breakdown

- **Two Types**:
  - **Identity-based**: attached to user, group, or role
  - **Resource-based**: attached to the resource (e.g., S3 bucket)
- **Parts of a Policy Statement**:
  - `Effect`: Allow/Deny
  - `Action`: What the identity can do
  - `Resource`: What it applies to
  - `Condition`: Optional filters
  - `Principal`: (in resource policies) — who has access

🧠 **Tip**: Learn to **read and interpret** policies, not write them from scratch.

---

## 🔎 Traceability (Monitoring Access)

Tools to monitor access and enforce standards:

| Service                | Purpose |
|------------------------|---------|
| **CloudTrail**         | Logs API calls & user activity |
| **CloudWatch**         | Metrics, logs, alarms |
| **AWS Config**         | Tracks configuration changes |
| **AWS Organizations**  | Manage multiple accounts |
| **AWS Control Tower**  | Automate setup of multi-account environments |
| **Service Control Policies (SCPs)** | Restrict permissions across accounts |

---

## ✅ Best Practices Summary

- Avoid root usage — create limited-permission users
- Use IAM roles for **federated access**
- Never hardcode credentials in code — use roles or environment variables
- Enable **multi-factor authentication (MFA)**
- Apply **least privilege**
- Monitor access and automate remediation when possible



---
---
---
---
---



# Domain 1: Design Secure Architectures  
## ✅ Secure Access to AWS Services – Summary Notes

### 🔐 Identity & Access Fundamentals
- Understand **who/what can access AWS services**
- Manage:
  - Who can launch/terminate resources
  - When and how access is given
  - Permissions and operational controls

---

## 🧱 Amazon VPC Overview
- **Two types:** Default VPC vs Custom VPC
  - Default: Preconfigured with public subnets, route tables, internet gateway, etc.
  - Custom: Built manually with full control

- **VPC is Regional**: Exists in one region, one AWS account

---

### 🧠 VPC Security Components
- **Security Groups (SG)** – instance-level firewall (stateful)
- **Network ACLs (NACL)** – subnet-level firewall (stateless)
- **Route Tables** – define traffic routing rules
- **NAT Gateway** – allows private subnets to access the internet without being exposed
- **Internet Gateway (IGW)** – enables internet access for public subnets

Know:
- Default configurations
- Rule logic (e.g., SGs = allow only; NACLs = allow + deny)
- Common pitfalls (e.g., forgetting outbound rules or cross-AZ NAT)

---

## 🧠 Networking Fundamentals (Must Know!)
- Protocols (TCP/UDP/ICMP)
- CIDR blocks (e.g., `10.0.0.0/16`)
- Subnetting: Public vs Private Subnets
  - **Subnet = Zonal scope** (unlike VPC = regional)
- Routing: Custom route tables for traffic control
- Gateways: IGW, NAT, Virtual Private Gateway, etc.

---

### 🧩 VPC Endpoints and Secure Connectivity
- **VPC Endpoint (Gateway or Interface)**:
  - Enables private connectivity to AWS services without public internet
- **PrivateLink**: Secure, scalable way to expose apps/services **across VPCs and accounts**
  - ✅ Better than VPC peering (no routing table updates, less exposure)
- Know when to use: VPN, Direct Connect, Transit Gateway

---

## 🛡️ Data and Application Security
### 🔎 Secure Personally Identifiable Info (PII)
- Use **Amazon Macie** to:
  - Discover/classify PII in S3 using ML
- Other tools:
  - **Amazon Cognito** – Identity pools (auth users), User pools (directory)
  - **Amazon GuardDuty** – Intelligent threat detection
  - **AWS IAM Identity Center** – SSO and identity federation

---

### 🔐 Secrets Management
- **AWS Secrets Manager**
  - Designed for sensitive data (e.g., DB passwords)
  - Supports **auto-rotation**
- **Systems Manager Parameter Store**
  - For general parameters and low-throughput secrets

Know:
- Secrets Manager = better for high volume, secure access
- Parameter Store = better for basic use cases

---

### 🧱 Application Layer Protection
- **AWS WAF** (Web Application Firewall)
  - Protects ALBs, API Gateway, CloudFront
  - Blocks SQL injection, cross-site scripting, etc.
- **AWS Shield**
  - Standard: Free, DDoS protection
  - Advanced: $$$, 24/7 DDoS response team

---

## ✅ Summary – Core Exam Points
- Know **default vs custom VPC** setup differences
- Understand how to **segment networks** with public/private subnets
- Know when to use **security groups vs NACLs**
- Use **VPC endpoints / PrivateLink** to avoid public exposure
- Match services to security use cases:
  - Macie = PII
  - Cognito = Auth
  - GuardDuty = Threat detection
  - Secrets Manager = Secure secret storage
- Understand which services support AWS WAF

