# Security built in at every stage, level, tier.

## Design Secure Access to AWS Resources

### Fundamentals: What is AWS?

- What is cloud computing?
- AWS Global Infrastructure
- Shared Responsibility Model
- AWS Well Architected Framework
- AWS Fundamentals
- Public, Private, Hybrid, and Multi-cloud designs
- AWS Accounts
- IAM

## Domain 1.1: Focus Areas

### Know how to:

- Apply AWS security best practices to IAM and Root Users.
- Design a flexible authorization model that includes IAM Users, Groups, Roles, and Policies.
- Desgn a role-based, access control strategy.
- Design a security strategy for multiple AWS accounts.
- Determine the appropriate use of resource policies for AWS services.
- Determine when to federate a directory service with IAM roles.
- Design and configure active directory to federation access to IAM roles or users.

- Beste practices for controlling apps access to AWS API's.
- Read and interperet policy documents.
- Granular persmision controls

## 2 ypes of Policies:

## Identity Based Policies
- Attached to IAM user, group, or role.
- Controls persmissions that grant access to resources.

## Resource Based Policies
- Attached to the resource, used to specifiy who can access the resource and what they can do with it.


### **Is a Bucket Policy, the same as a Resource Policy?**


## Understand the ***PRINCIPLE*** part of the policy

- Learn the methods, services and tools available to create traceability.  Traceability helps to monitor, alert and audit actions and changes to your environment in real time. It also helps to integrate log and metric collection with systems to automatically investigate and take action.

---
---
--- 
## LEARN  
- Traceability
- Multiple AWS Accounts
- Enforce Security Standards
- Automation - Monitor, Alert, Action

---
---
---

- AWS Cloudtrail
- Amazon Cloudwatch
- AWS Organizations
- *permissions*



---
---
---
---
---



## Lesson 4
## Domain 1.2?
# Design Secure Workloads & Applications

Understand...

How people, tool & Apps will securely access necessary AWS services.
- Who or what, can launch or terminate resources
- How & when they can be launched or terminated
- What operational conditions allow or deny access

Know how to design, build and secure an Amazon Virtual Private Cloud (VPC)
- There are 2 tyes:  Default and Custome
- Know the differences and initial security configuration.
-A VPC is a *Regional Service*

**Domain 1.2 Focus Areas**

- Design VPC architectures with security components
- Determine neetwork segmentation strategies.
- Integrate AWS services to secure applications
- Secure external network connections to and from the AWS cloud.
- Securing tiers
- Security groups, network access control lists, route tables and NAT gateways
- Subnets
- Endpoint services

## Security Design Strategies

- Security at every layer
    Amazon Macie
    Amazon Cognito (user pools, identity pools, ID federation)
    AWS Shield
     - AWS Shield Advanced
    Amazon GuardDuty
    AWS Secrets Manager

- What service helps secure P.I.I. (Personally Identifiable Information)
    Such as Name, Address, Email, SSN, Passport, etc...
Amazon Macie?

- Firewalls and proxy servers

- Integrated Security Services 

- Secure Connections



---
---
---
---
---



## Lesson 5
## Domain 1.3

# Determine Appropriate Data Security Controls

Understand the Principles of least privilege

Encryption
    -for data at rest
    -for data in transit

Terms and Concepts to know:
    -Plaintext
    -Algorithm
    -Key (Password)
    -Ciphertext
    -Symmetric
    -Asymmetric

**Focus Areas: Know how to do the following:**

Encrypt data a rest

encrypt data in transit

implement access policies for encryption keys

Why use AWS KMS instead of AWS CloudHSM for managing data encryption keys?

How can they be used together?

How to best manage encryption keys across Regions?

What type of keys exist?

What are their capabilities?

How often can you rotate each type of key?

How to implement access policies for encryption keys?

Understand the main differences between services and why choose one or the other.

How to use AWS Certificate Manager to encrypt data in transit and how certificates are renewed

---

### Amazon S3 encryption

2 methods:
    - Client Side

    - Server Side
        SSE-C
        SSE-S3
        SSE-KMS

## Compliance & Compliance Requirements

Align AWS technologies to meet compliance requiments

Rotate encryption keys & renewing certificates

Implement policies for data access, lifecycle, and protection

Implement data backup and replications

### Security & Compliance is a shared responsibility between AWS and the customer

**Know AWS Artifact**
    - How to use, self service central respository for AWS security and compliance reports and online agreements.

---

## Data retention, Classification and Recovery

**Best Practices**  
    - General data security patterns
    - Clear mapping of security patterns to cloud security controls

5 Capabilities:
    - IAM
    - Detective Controls
    - Infrastructure Security
    - Data Protection
    - Incident Response

Root kyes vs. data keys


---


## DIVE DEEPER

# AWS KMS & S3

Know these:
    - Data management and storage
    - Performance
    - Access patterns

Understand the different services and their performance impacts

AWS KMS = **(I think)** Is a managed service that helps secure, evaluate, and audit security of data.

S3 Lifecycle configurations Vs. S3 Intelligent tiering

### **The best solution is the most secure solution**

Cloud Storage:

    - How does it work?
    - What are the benefits?
    - What are the requirements?
    - What are the types?
    - Disaster Recovery
    - RPO and RTO
    - Back-up and restore services
    - AWS service areas

## Back-up and Restore - Dive Deeper

- EBS Snapshot
- DynamoDB Backup
- RDS and Aurora databases
- DynamoDB tables
- EFS File Systems
- Storage Gateway Volumes
- Amazon FSx for Windows and Lustre

**Focus on data security patterns and the corresponding AWS ssecurity controls** 


---


# **DOMAIN 1 WRAP UP**

## Design secure access to AWS resources

## Design secure workloads and applications

## Determine the appropriate data security controls

**STUDY THESE**

    - AWS Control Tower
    - AWS Organizations
    - AWS Service Catalog
    - AWS Identity and Access Management (IAM)
    - AWS IAM Identity Center (Successor to AWS Single Sign-on)
    - AWS CloudTrail
    - Amazon CloudWatch
    - AWS X-ray
    - Amazon Virtual Private Cloud (Amazon VPC)
    - AWS WAF
    - AWS Shield
    - AWS Secrets Manager
    - AWS Key Management Service (AWS KMS)
    - AWS CloudHSM


- What services follow principles of least privilege when working in a multi-account environment?

    A. Control Tower
    B. Service Catalog
    C. Organizations

## Have a Solid Understanding of:

IAM
    - When would you use an IAM role vs. a user?


Know the differences between:

    - Identity Policy
    - Resource Policy
    - Permissions Policy
    - Service Control Policy


- How are policies evaluated when they overlap?

- Different ways to Federate into AWS

- AWS Single Sign-on Service

- Use cases for AWS Directory Service

- What monitoring services exist?

- How to set-up a VPC with the appropriate security controls

- Understand different AWS security services, their capabilities, and their appropriate use cases.