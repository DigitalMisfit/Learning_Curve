# AWS Solutions Architect Associate (SAA-C03)
## Domain 1 Study Plan: Design Secure Architectures

_Last Updated: 2025-09-06_

---

### ⚙️ Focus Areas

**Domain 1: Design Secure Architectures**  
- **Weight:** 30% of the exam  
- **Goal:** Develop practical, exam-ready understanding of AWS security services, IAM, VPC, data protection, and cross-account access patterns.  
- **Time Commitment:** ~12–15 hours total across 7–10 days  
- **Primary Techniques:**  
  - ✍️ Handwritten notes → Transcribe to GitHub (Feynman Method)  
  - 🗣️ Rubber Duck / Self-Explanation  
  - 🧪 Flashcards + Daily Recall  
  - 🔬 Realistic hands-on practice (SkillBuilder labs + AWS Free Tier)

---

### 🧭 Recommended Flow

#### 🧱 Day 1–2: IAM + Access Fundamentals (Domain 1.1)

**Primary Goals:**
- Understand IAM identities, groups, policies, STS, federation, root user best practices.
- Clarify Identity vs Resource policies.

**Actions:**
- ✅ Complete: *SkillBuilder – IAM Deep Dive with Labs*
- 📝 Take notes (handwritten first, then markdown)
- 🧠 Rubber Duck topics: IAM policy structure, role assumptions, least privilege.
- 🔄 Optional: Revisit IAM modules from Cloud Practitioner

---

#### 🔐 Day 3–4: VPC Security + Secure Access (Domain 1.2)

**Primary Goals:**
- Design secure VPCs (NACLs vs Security Groups, Subnets, Route Tables)
- Use Site-to-Site VPN, PrivateLink, Direct Connect, Transit Gateway
- Recognize public vs private subnet use cases

**Actions:**
- ✅ Complete: *AWS Builder Lab – Create VPC with public and private subnets*
- ✅ Explore: *SkillBuilder Quest – VPC Security Scenarios*
- 🧠 Rubber Duck explain: VPC Resiliency, Endpoint Services, Peering vs PrivateLink
- 📝 Feynman Note Topics: NAT Gateways, CIDR, Subnetting, VPC Endpoints

---

#### 🛡️ Day 5–6: Data Security, Encryption & Compliance (Domain 1.3)

**Primary Goals:**
- Encrypt data at rest vs in transit
- KMS vs CloudHSM
- S3 encryption methods (SSE-KMS, SSE-S3, SSE-C, client-side)
- Understand AWS Artifact, Macie, Secrets Manager, and compliance concepts

**Actions:**
- ✅ Complete: *SkillBuilder – Data Protection & Encryption Fundamentals*
- ✅ Use: *AWS Artifact* (AWS Console) to explore compliance reports
- 🧠 Rubber Duck: Symmetric vs Asymmetric encryption, key rotation
- 📝 Markdown: EBS vs S3 encryption, lifecycle, compliance layers

---

#### 📦 Day 7: Disaster Recovery + Review (Wrap Up)

**Primary Goals:**
- Understand Disaster Recovery strategies: Backup/Restore, Pilot Light, Warm Standby, Active/Active
- Review Domain 1 highlights and clarify weak spots

**Actions:**
- ✅ Read: *AWS Disaster Recovery Whitepaper*
- ✅ Complete: *AWS Backup SkillBuilder Lab*
- 🧠 Quiz Yourself: Data recovery RTO/RPO concepts, cross-region backups
- 📚 Review: GitHub notes + flashcards + walkthrough questions

---

## 🧪 Bonus Study Tools

**Flashcards to Drill**  
- IAM policy logic (Allow vs Deny)  
- IAM vs STS vs Cognito  
- VPC subnet types, NACL vs Security Groups  
- KMS key types  
- Macie / GuardDuty / Secrets Manager – Use Cases  

**AWS Well-Architected Framework**  
- ✅ Review Security Pillar → [Well-Architected PDF](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)

---

## 🧭 Key Navigation Links

| Resource                                | Link |
|-----------------------------------------|------|
| AWS SkillBuilder                        | https://skillbuilder.aws |
| IAM Deep Dive Course                    | https://explore.skillbuilder.aws/learn/course/external/view/elearning/13459/deep-dive-with-security-aws-identity-and-access-management-iam-includes-labs |
| AWS Whitepapers                         | https://aws.amazon.com/whitepapers/ |
| AWS Free Tier Labs                      | https://explore.skillbuilder.aws/learn/course/external/view/elearning/12004/getting-started-with-aws-hands-on |
| Security Pillar (Well-Architected) PDF  | https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/security-pillar.pdf |
