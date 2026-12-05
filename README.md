# aws-secure-3tier-architecture-labs
Hands-on AWS Secure 3-Tier Architecture (VPC, Subnets, IAM) &amp; Troubleshooting Labs (S3 403 Access Denied, EC2 SSH).
aws, vpc, iam, s3, ec2, cloud-security, troubleshooting, 3-tier-architecture

# AWS Secure 3-Tier Architecture & Troubleshooting Labs

Hands-on cloud infrastructure and troubleshooting labs focused on designing a secure 3-tier AWS network architecture and resolving common real-world access and connectivity issues.

## Lab Architecture Overview
- **Presentation Tier (Public Subnets):** Internet-facing Application Load Balancer (ALB) and Bastion/NAT Gateway across Availability Zones.
- **Application Tier (Private Subnets):** EC2 compute instances isolated from direct public internet access, communicating via strict Security Group chaining.
- **Data Tier (Isolated Private Subnets):** Backend database/storage tier with no public IP assignment and least-privilege IAM role access.

---

## Labs Included

### 1. 3-Tier VPC, Subnets & IAM Security Setup
- Designed a custom VPC with segmented Public, Private App, and Private Data subnets.
- Configured Route Tables, Internet Gateway (IGW), and NAT Gateway for controlled outbound traffic.
- Applied Security Groups (stateful, least-privilege port rules) and Network ACLs for layered defense.
- Implemented IAM Roles with least-privilege policies instead of hardcoding access keys on EC2 instances.

### 2. Troubleshooting: AWS S3 `403 Access Denied`
- **Scenario:** Application/user requests to an S3 bucket failed with `403 Forbidden (AccessDenied)`.
- **Root Cause Checklist:**
  - Verified Bucket Policy vs. IAM User/Role Policy permissions (`s3:GetObject`, `s3:PutObject`).
  - Checked **Block Public Access** settings and explicit `Deny` statements.
  - Validated KMS key policy permissions (if SSE-KMS encryption was enabled) and Object Ownership/ACL settings.
- **Resolution:** Aligned IAM role permissions with the bucket policy and verified access via AWS CLI and console tests.

### 3. Troubleshooting: EC2 SSH Connection Failures
- **Scenario:** Unable to connect to an EC2 Linux instance via SSH (`Connection timed out` / `Permission denied`).
- **Root Cause Checklist:**
  - **Network & Firewall:** Checked Security Group inbound rule for TCP Port `22` (restricted to source IP), NACL rules, and Public Subnet Route Table (`0.0.0.0/0 -> IGW`).
  - **Key & Permissions:** Verified `.pem` key file permissions (`chmod 400 key.pem`) and correct AMI username (`ec2-user` / `ubuntu`).
  - **Instance Health:** Checked EC2 status checks and system logs.
- **Resolution:** Corrected Security Group source IP, fixed private key permissions, and verified SSH login.

---

## Key Skills Demonstrated
- **AWS Networking:** VPC, Subnets, Route Tables, IGW, NAT Gateway, Security Groups, NACLs
- **Identity & Storage:** IAM Roles & Policies, S3 Bucket Policies, SSE-KMS
- **Compute & Troubleshooting:** EC2, SSH Diagnostics, Cloud Security Best Practices
