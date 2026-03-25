# Compliance Gap Analysis

## Summary
- Total controls checked: 12
- Passed: 5 (42%)
- Failed: 7 (58%)
- Current score: 52 / 100

## Critical Gaps (fix immediately)
### 1. [CIS 1.4] Root user has access keys
- **Risk:** Total account compromise. Root keys cannot be restricted by IAM policies.
- **Remediation:** Delete keys; use IAM roles for administrative tasks.
- **Estimated effort:** 15 min

### 2. [CIS 5.1] SSH open to 0.0.0.0/0
- **Risk:** Allows global brute-force attempts on the API server.
- **Remediation:** Restrict SG to authorized CIDRs or use SSM Session Manager.
- **Estimated effort:** 15 min

## Remediation Roadmap
| Week | Actions |
|---|---|
| Week 1 | Remove Root Keys, Enable Root MFA, Fix SSH Security Groups |
| Week 2 | Enable Multi-region CloudTrail, Setup CloudWatch Alarms for Root activity |

## New Score
After fixing all 3 Critical items, the score would improve to **77/100**.
