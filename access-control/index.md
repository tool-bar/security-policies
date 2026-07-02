# Access Control Policy

Last updated: 2026-07-01

## Purpose

Access to Toolbar systems must be granted only when needed, limited to the minimum privileges required, and removed when no longer needed.

## Scope

This policy covers access to source code, production infrastructure, vendor accounts, customer-support tooling, security evidence, company devices, and other systems that can affect Toolbar or customer data.

## Policy

- Internal access must follow least privilege.
- Production, database, vendor admin, and source-code access requires approval from the security owner or delegated engineering owner.
- Shared accounts should not be used unless the vendor does not support named users and the exception is documented.
- MFA must be enabled where supported for administrative accounts.
- Privileged access must be reviewed at least quarterly.
- Access must be removed within one business day after employment, contractor engagement, or vendor access ends.
- Access that is no longer required for a role must be removed during the next access review or sooner when identified.
- Direct production data access should be avoided when support or debugging can be completed through application views, logs, or anonymized/aggregated data.

## Customer Identity

Toolbar customer users authenticate through customer-controlled identity providers such as Microsoft or Google. Customers remain responsible for MFA, conditional access, lifecycle controls, provisioning, deprovisioning, and role assignment in their own identity environment.

## Reviews

The security owner should run:

- Monthly review of access changes since the previous review.
- Quarterly review of all privileged access.
- Triggered review after personnel changes, vendor changes, incidents, or material infrastructure changes.
