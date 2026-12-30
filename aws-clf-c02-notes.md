# AWS Certified Cloud Practitioner (CLF-C02) Study Notes

Concise high-yield notes covering all 4 domains of the AWS CLF-C02 exam.

> Free 20-question interactive quiz & full cheat sheets: **[exam.0ub.com/aws-clf-c02/](https://exam.0ub.com/aws-clf-c02/)**

## 1. Shared Responsibility Model

- **AWS ("Security OF the Cloud"):** Physical data centers, guards, HVAC, physical servers, host OS, hypervisor, Regions, Availability Zones, Edge Locations.
- **Customer ("Security IN the Cloud"):** Customer data, encryption choices, IAM users/roles/MFA, S3 bucket policies, Security Groups, EC2 guest OS patching.
- **Managed Services Shift (RDS, Lambda, DynamoDB):** AWS takes over OS patching, leaving the customer responsible for data, schema, and IAM access.
- Full matrix: [AWS Shared Responsibility Model Cheat Sheet](https://exam.0ub.com/aws-clf-c02/shared-responsibility-model/)

## 2. Core AWS Services Lookalikes

| Lookalike Pair | Key Exam Difference |
| --- | --- |
| **CloudWatch vs CloudTrail** | CloudWatch = performance metrics, logs, alarms. CloudTrail = API audit trail ("who did what"). |
| **S3 vs EBS vs EFS** | S3 = object storage (global/durable). EBS = block storage attached to 1 EC2 in 1 AZ. EFS = shared Linux NFS across multiple AZs. |
| **RDS vs DynamoDB** | RDS = managed relational SQL database. DynamoDB = serverless NoSQL key-value database (single-digit ms). |
| **Security Group vs NACL** | Security Group = stateful, instance-level, allow rules only. NACL = stateless, subnet-level, allow & deny rules. |
| **GuardDuty vs Inspector vs Macie** | GuardDuty = threat detection (AI/ML). Inspector = EC2/container/Lambda vulnerability scanning. Macie = discovers PII in S3. |

## 3. EC2 Pricing & AWS Support Plans

- **On-Demand:** Pay per second/hour, zero commitment (spiky/short-term workloads).
- **Savings Plans / Reserved Instances (1–3 yr):** Up to 72% off for steady-state predictable usage.
- **Spot Instances:** Up to 90% off for stateless, fault-tolerant batch jobs (2-minute interruption notice).
- **Dedicated Hosts:** Physical server dedicated to you for BYOL or strict regulatory compliance.
- **Support Plans:** Basic (Free, 7 Trusted Advisor checks) -> Developer (business-hours email) -> Business (24/7, <1 hr urgent, full Trusted Advisor) -> Enterprise (<15 min critical + dedicated **Technical Account Manager (TAM)**).

Full comparison tables: [EC2 Pricing & Support Plans](https://exam.0ub.com/aws-clf-c02/ec2-pricing-support-plans/) | [S3 Storage Classes](https://exam.0ub.com/aws-clf-c02/s3-storage-classes/) | [Well-Architected 6 Pillars](https://exam.0ub.com/aws-clf-c02/well-architected-framework/)
