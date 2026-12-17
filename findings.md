# Security Findings and Remediation

| Finding | Action Taken | Status |
|---|---|---|
| Inactive firewall | Enabled and tested UFW | Resolved |
| Outstanding security updates | Installed and verified three package updates | Resolved |
| Pending system reboot | Restarted and verified the system | Resolved |
| Administrative file permissions | Investigated ownership, permissions and syntax | Reviewed |
| Administrator privileges | Investigated accounts and passwordless sudo commands | Reviewed |
| Automated maintenance | Verified scheduled update activity | Reviewed |
| Physical and boot security | Assessed existing protections | Deferred |

## Verification

A follow-up Lynis audit confirmed that all three original summary warnings had been resolved.

The hardening index improved from 58 to 61, with 257 tests performed in both assessments.

## Risk Management

Recommendations were assessed individually rather than applied automatically. Changes that could adversely affect system stability were deferred.

Device-specific details of outstanding security weaknesses are withheld from this public-facing findings summary.
