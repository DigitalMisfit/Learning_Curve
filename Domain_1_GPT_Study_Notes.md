## Domain 1.1 – Design Secure Access to AWS Resources

- Understand IAM (users, groups, roles) and the principle of least privilege.
- IAM is a **global service**. Root user access is dangerous — always use MFA.
- IAM roles can be assumed by users or services, internally or federated.
- Know how to read IAM policies (Effect, Action, Resource, Condition).
- Learn difference between **Identity policies** and **Resource policies**.
- Understand AWS STS, federation, SSO, and directory services.
- Avoid hardcoding credentials; use IAM roles or environmental variables.
- Implement traceability via **CloudTrail**, **CloudWatch**, **VPC Flow Logs**.
- Learn how **AWS Organizations**, **Control Tower**, and **SCPs** enforce security in multi-account environments.


---
---
---
---
---


## Domain 1.2 – Design Secure Workloads and Applications

- VPC is a **regional service**, subnets are **zonal**.
- Know the difference between **default** and **custom** VPCs.
- Use **security groups** (stateful) and **NACLs** (stateless) for traffic control.
- Understand public vs private subnets, NAT gateways, route tables.
- Use **VPC peering** vs **Transit Gateway** vs **PrivateLink** appropriately.
- Use **VPC endpoints** to securely connect to AWS services (gateway vs interface).
- Understand **Site-to-Site VPN**, **Client VPN**, and **Direct Connect**.
- Learn firewalls & proxy integrations (WAF, Shield, GuardDuty, Macie, etc).
- Understand secrets management: **Secrets Manager** vs **SSM Parameter Store**.


---
---
---
---
---


## Domain 1.3 – Determine Appropriate Data Security Controls

- Understand encryption **at rest** and **in transit**.
- Learn difference between **symmetric** and **asymmetric** encryption.
- Encryption terms: plaintext, ciphertext, keys, algorithms.
- Use **KMS** vs **CloudHSM** appropriately (KMS = managed, HSM = hardware).
- Learn key rotation, types of keys, access policies for encryption keys.
- For S3: know **client-side** vs **server-side** encryption.
- Server-side encryption options: SSE-S3, SSE-KMS, SSE-C.
- Understand compliance tools: **AWS Artifact**, **Cloud Adoption Framework**.
- Use layered security (defense in depth): IAM, detective controls, incident response.
- Know data protection strategies: **backup & restore**, **pilot light**, **warm standby**, **multi-site active-active**.
- Understand snapshot/backup tools: RDS, EBS, DynamoDB, Aurora, EFS, Redshift, etc.
- Learn **S3 Lifecycle Policies** vs **Intelligent Tiering**.


-----
-----
-----
-----
-----


## Domain 1 – Wrap-Up Summary

- Focus on the **principle of least privilege**.
- Review IAM: roles vs users, identity vs resource policies, SCPs.
- Understand federation, SSO, and Directory Service integration.
- Review security monitoring: CloudTrail, CloudWatch, VPC Flow Logs.
- Study AWS WAF, Shield, Secrets Manager, Parameter Store.
- Know when to use KMS vs CloudHSM.
- Be able to compare AWS security services and choose based on use case.