# Operating Routines and Evidence

Last updated: 2026-07-01

This page defines Toolbar's recurring security review routines and evidence records.

Evidence should include the date, scope, reviewer, result, and any follow-up owner or due date. Keep customer data, secrets, private vendor evidence, and incident-sensitive details out of policy documents.

## How To Run Reviews

Each routine should have a review record that names the systems checked, the reviewer, the result, and any follow-up actions for identified gaps.

## Monthly

| Routine | Owner | Evidence |
| --- | --- | --- |
| Complete monthly security review: vulnerability/code security signals, monitoring/runtime signals, and admin-access changes since the last review. | Security owner or delegated engineering owner | Monthly security review record plus follow-up actions if needed. |

## Quarterly

| Routine | Owner | Evidence |
| --- | --- | --- |
| Complete quarterly security review: privileged access, material asset classifications, retention, vendor/subprocessor changes, and open risks/security gaps. | Security owner | Quarterly security review record plus follow-up actions if needed. |

## Annually

| Routine | Owner | Evidence |
| --- | --- | --- |
| Complete backup and recovery verification using the annual default cadence. | Engineering owner | Backup and recovery verification record with result, RPO/RTO observations, and follow-up actions. |
| Complete annual security program review: policies, security awareness training, incident response tabletop, material vendors, and business continuity assumptions. | Security owner | Annual security program review record plus follow-up actions if needed. |

## Triggered Reviews

Run an extra review when any of the following happens:

- A new subprocessor or high-risk vendor is introduced.
- A new integration processes customer data.
- A material authentication, authorization, data processing, logging, or retention change ships.
- A security incident or near miss occurs.
- A customer contract adds security, retention, residency, or notification requirements.
- Production access is granted to a new person or vendor.

## Small Evidence Templates

Use the templates in `templates/` for consistent records:

- [Access review](templates/access-review.md)
- [Incident postmortem](templates/incident-postmortem.md)
- [Risk register](templates/risk-register.md)
- [Vendor review](templates/vendor-review.md)
