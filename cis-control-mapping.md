# CIS Control Mapping — 2-Tier Application

| CIS Control | Description | AWS Service | Status | Evidence / Remediation |
|---|---|---|---|---|
| CIS 1.4 | No root user access keys | IAM | ❌ Not compliant | Action: Delete active root access keys in IAM console immediately. |
| CIS 1.5 | MFA enabled for root user | IAM | ❌ Not compliant | Action: Enable Virtual MFA for the root account. |
| CIS 3.1 | CloudTrail enabled in all regions | CloudTrail | ❌ Not compliant | Action: Create a multi-region organizational trail. |
| CIS 5.1 | Restrict SSH access (0.0.0.0/0) | EC2/VPC | ❌ Not compliant | Action: Modify Security Group to restrict port 22 to specific IP ranges. |
| CIS 2.1.1 | S3 Block Public Access enabled | S3 | ✅ Compliant | Verified: Account-level block public access is active. |
