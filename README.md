
# NovaPay — AI-Agent-Driven Cloud Account Audit & Cost Mapping on AWS

**Author:** Alfred Shepherd Jr.  
**Role:** Cloud & DevOps Engineer  
**Project Type:** Hands-on cloud engineering engagement based on a real-world fintech scenario

## Project Overview

NovaPay is a simulated financial payments platform deployed within my AWS environment. This project demonstrates my ability to leverage agentic AI, cloud engineering, infrastructure auditing, security analysis, and cost optimization to evaluate an existing cloud environment.

Using Claude Code, I directed a team of specialized AI agents to perform a read-only audit of AWS resources, identify infrastructure deployed outside Infrastructure as Code (IaC), evaluate security risks, and estimate monthly operational costs.

![Solution Architecture](architecture.png)

## The Problem

The engineering team's guiding principle was:

> "If it isn't in code, it doesn't exist."

The objective was to determine:

- What resources actually exist within the AWS account?
- Which resources are managed through Infrastructure as Code?
- Which resources were manually provisioned?
- What security vulnerabilities exist?
- What is the estimated monthly infrastructure cost?
- Where can operational costs be reduced?

The serverless application infrastructure was deployed through AWS CloudFormation. However, a legacy EC2 payouts server, its security group, and associated EBS volumes were manually provisioned through the AWS Management Console.

These unmanaged resources introduced potential security, operational, governance, and financial risks.

## What I Did — Directing AI Agents

- Configured specialized AI agents within Claude Code, with individual role definitions stored in `.claude/agents/`.
- Established a dedicated `cloud-engineer` agent operating under a restricted, read-only AWS IAM identity.
- Applied the principle of least privilege to prevent unauthorized infrastructure modifications.
- Directed the agent to discover AWS resources associated with the `project=novapay` tag.
- Compared discovered resources against the CloudFormation stack to identify infrastructure provisioned outside IaC.
- Directed the agent to generate an AWS infrastructure map illustrating managed and unmanaged resources.
- Evaluated infrastructure costs using publicly available AWS pricing.
- Reviewed agent-generated execution plans before granting approval.
- Independently reviewed audit evidence, identified risks, and established remediation priorities.

## Results

### Infrastructure Inventory

The audit identified approximately 30 resources deployed through AWS CloudFormation and four manually provisioned resources that were not managed through Infrastructure as Code:

| Resource | Management Status |
|---|---|
| Legacy EC2 payouts server | Manually provisioned |
| Legacy EC2 security group | Manually provisioned |
| 8 GB EBS root volume | Manually provisioned |
| 30 GB unattached EBS volume | Manually provisioned |

### Cloud Cost Analysis

The manually provisioned legacy infrastructure generated an estimated monthly cost of **$4.24**, including **$2.40 per month** for an unattached 30 GB EBS volume.

| Cost Metric | Estimated Cost |
|---|---:|
| Legacy infrastructure monthly cost | $4.24 |
| Unattached EBS volume monthly cost | $2.40 |
| Unattached EBS volume annual cost | $28.80 |
| Potential reduction in legacy infrastructure costs | 56.6% |

These figures are estimates based on publicly available AWS pricing and are not actual AWS billing statements.

The infrastructure inventory and pricing breakdown are documented in `infra/INVENTORY.md`.

### Security and Operational Findings

The audit identified three significant risks supported by technical evidence.

#### Finding 1 — Publicly Accessible S3 Receipts Bucket

**Remediation Priority: Critical**

The S3 receipts bucket had Block Public Access disabled and a bucket policy permitting public access.

This configuration could expose customer receipts to unauthorized individuals with access to the object URLs.

**Recommendation:**

- Enable S3 Block Public Access.
- Remove unauthorized public bucket permissions.
- Enforce least-privilege access policies.
- Validate application functionality after remediation.

#### Finding 2 — Infrastructure Outside Infrastructure as Code

**Remediation Priority: High**

Four legacy infrastructure resources were manually provisioned outside the CloudFormation stack.

These resources were not governed by the same version-controlled deployment process as the serverless application.

**Recommendation:**

- Document existing resource configurations.
- Evaluate importing supported resources into CloudFormation.
- Establish version-controlled infrastructure definitions.
- Implement infrastructure review and approval procedures.
- Reduce unauthorized manual infrastructure changes.

#### Finding 3 — Unattached EBS Storage Volume

**Remediation Priority: Medium**

A 30 GB EBS volume was identified without an associated EC2 instance.

The volume continued to generate an estimated monthly charge of $2.40 despite having no active attachment.

**Recommendation:**

- Confirm resource ownership and business requirements.
- Verify data retention requirements.
- Create a snapshot if necessary.
- Remove the unused volume after receiving approval.

## Remediation Strategy

My recommended remediation order prioritizes data security, infrastructure governance, and operational cost optimization.

| Priority | Remediation | Objective |
|---|---|---|
| 1 | Secure the publicly accessible S3 bucket | Prevent unauthorized data exposure |
| 2 | Bring legacy infrastructure under IaC management | Improve governance and reproducibility |
| 3 | Remove the unused EBS volume after validation | Eliminate unnecessary recurring costs |

All proposed infrastructure modifications should undergo documented review, approval, testing, and implementation through controlled processes.

The audit itself was conducted using read-only access. Remediation recommendations do not represent completed infrastructure changes.

## AWS Account Map

The account map distinguishes infrastructure managed through CloudFormation from resources manually provisioned through the AWS Management Console.

- **Green:** Infrastructure managed through CloudFormation.
- **Orange:** Infrastructure manually provisioned outside CloudFormation.

![AWS Account Map](account-map.png)

## Technical Evidence

The following evidence demonstrates the agent-driven audit process, infrastructure discovery, cost analysis, and human-led decision-making.

| Evidence | Screenshot |
|---|---|
| AI agent execution plan and human approval | ![Agent Execution Plan](01-plan-and-go.png) |
| Specialized agent configurations and CLAUDE.md | ![AI Agent Configuration](02-agents-and-claude-md.png) |
| Infrastructure inventory and estimated monthly costs | ![Infrastructure Cost Analysis](04-inventory-costs.png) |
| Security findings and remediation decisions | ![Risk Assessment](06-surprises-and-decision.png) |

Sensitive account identifiers, credentials, resource addresses, and personal information must be redacted from all publicly published evidence.

## How It Works

1. NovaPay operates within an AWS environment containing CloudFormation-managed infrastructure and manually provisioned resources.
2. Specialized AI agents operate under predefined responsibilities and security boundaries.
3. The cloud-engineer agent uses a dedicated, restricted, read-only IAM identity.
4. The agent discovers AWS resources and compares them against the CloudFormation stack.
5. Infrastructure findings are documented through resource inventories and architecture diagrams.
6. AWS public pricing is used to estimate infrastructure costs.
7. Security and operational risks are identified and supported by technical evidence.
8. I review the findings, validate recommendations, and establish remediation priorities.
9. Approved documentation and sanitized evidence are maintained in GitHub for version control and traceability.

## Human-in-the-Loop AI Governance

This project demonstrates that AI agents can accelerate cloud engineering activities without transferring infrastructure ownership or decision-making authority to artificial intelligence.

My responsibilities included:

- Defining agent roles and responsibilities.
- Establishing access restrictions.
- Reviewing and approving execution plans.
- Validating technical findings.
- Evaluating security and financial risks.
- Establishing remediation priorities.
- Maintaining accountability for engineering decisions.

The AI agents assisted with discovery, analysis, and documentation while I maintained oversight and control.

## What I Learned

### Agentic AI and Human Oversight

AI agents can significantly accelerate infrastructure discovery and technical documentation. However, their effectiveness depends on clearly defined responsibilities, restricted permissions, accurate instructions, and human validation.

### Infrastructure as Code and Cloud Governance

Manually provisioned infrastructure introduces operational inconsistencies and reduces reproducibility. Infrastructure as Code provides a version-controlled, auditable, and repeatable approach to cloud resource management.

### Cloud Security and Cost Optimization

Even a relatively small cloud environment can contain security misconfigurations and unnecessary recurring expenses. Continuous infrastructure auditing is essential for identifying unauthorized exposure, unmanaged resources, and wasted cloud spending.

### Least-Privilege Access

Providing AI agents with dedicated read-only IAM identities reduces the risk of unauthorized changes while allowing them to perform meaningful infrastructure analysis.

## Technology Stack

### AWS Cloud Services

- AWS CloudFormation
- Amazon S3
- AWS Identity and Access Management (IAM)
- Amazon CloudFront
- Amazon API Gateway
- AWS Lambda
- Amazon DynamoDB
- Amazon EventBridge
- Amazon CloudWatch
- Amazon EC2
- Amazon EBS

### Agentic AI and Development Tools

- Claude Code
- Specialized AI Agents
- AWS CLI
- Git
- GitHub
- Mermaid
- Markdown

## Professional Skills Demonstrated

- AWS Cloud Engineering
- Agentic AI Orchestration
- Cloud Infrastructure Auditing
- Infrastructure as Code (IaC)
- Cloud Security
- IAM and Least-Privilege Access
- Cloud Cost Optimization
- FinOps Fundamentals
- Risk Assessment
- Cloud Governance
- Human-in-the-Loop AI Governance
- Technical Documentation
- Git Version Control
- DevOps Engineering

## About the Author

**Alfred Edwin Vernon Shepherd Jr.**

Cloud and technology professional with enterprise technical support experience, cloud infrastructure knowledge, and a background in technical management.

Focused on Cloud Engineering, DevOps, Cloud Security, Agentic AI, and IT Governance, Risk, and Compliance (GRC).

- [LinkedIn](https://www.linkedin.com/in/alfred-shepherd-b0931a7)
- [GitHub](https://github.com/Almost2108)

---

Built hands-on during the AI Agents Bootcamp — The Cloud Bootcamp.

This project is an educational engineering engagement based on a real-world fintech scenario.
