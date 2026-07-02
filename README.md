# Toolbar Security Policies

Last updated: 2026-07-01

This folder contains Toolbar's company-level security policies. The policies are a work in progress and will continue to change as Toolbar's product, team, vendors, and customer commitments evolve.

Toolbar takes security seriously and uses these policies to define ownership, recurring reviews, and evidence expectations for operating the service. All Toolbar team members are introduced to the policies through onboarding, training, and regular work together so they know who to ask, how to handle sensitive information, and what to do if something looks wrong.

These documents are published openly under the [MIT License](LICENSE). Anyone may use, copy, adapt, or improve them for their own organization.

The structure takes inspiration from other public security policies, including [Tailscale](https://github.com/tailscale/security-policies/tree/main), while the content is specific to Toolbar's company routines, personnel expectations, and vendor model.

## Scope

These policies apply to:

- Toolbar AS systems, source code, production infrastructure, company devices, and connected vendor accounts.
- Employees, founders, contractors, and service providers with access to Toolbar systems or customer data.
- Customer workspace data processed by Toolbar as a SaaS management and access lifecycle platform.

Customer organizations remain responsible for their own identity provider configuration, MFA and conditional access policies, user provisioning and deprovisioning, access reviews, and the accuracy of data connected to Toolbar.

## Policy Index

- [Operating routines and evidence](operating-routines.md)
- [Access control](access-control/index.md)
- [Business continuity and disaster recovery](bcp-dr/index.md)
- [Change management](change-management/index.md)
- [Data retention and deletion](data-retention-deletion/index.md)
- [Incident response and disclosure](incident-response-disclosure/index.md)
- [Information classification](information-classification/index.md)
- [Password and authentication](password-and-authentication/index.md)
- [Personnel security](personnel-security/index.md)
- [Risk management](risk-management/index.md)
- [Vendor management](vendor-management/index.md)
- [Vulnerability management](vulnerability-management/index.md)

## Document Control

Security policy changes should be reviewed through Git. The security owner reviews this folder at least annually and after material changes to Toolbar's product, infrastructure, vendors, or data processing model.

The security owner should keep non-public evidence in a private location when it contains customer data, vendor contracts, screenshots of admin consoles, incident details, secrets, or other non-public information.

## Security Contact

Security and privacy questions can be sent to `olav@toolbar.no` or `notices@toolbar.no`.
