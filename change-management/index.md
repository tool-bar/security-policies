# Change Management Policy

Last updated: 2026-07-01

## Purpose

Toolbar uses change management controls to reduce the risk of unauthorized, untested, or poorly documented changes to its systems and processes.

## Scope

This policy applies to code, infrastructure, vendor configuration, customer workspace changes, and operational process changes that can affect Toolbar, customers, or security controls.

## Policy

### Code Changes

Code changes that affect production behavior, customer data, or security controls should be made through version control and reviewed before being merged and rolled out.

Toolbar uses pull requests for reviewable code changes. Application pull requests should run the standard checks where practical, including install, lint, typecheck, tests, build, high-severity dependency audit, and lockfile vulnerability scanning.

Exceptionally, a change may be shipped without the normal review sequence when required to mitigate an incident, restore service, protect customers, or reduce active risk. Emergency changes must be reviewed and documented after the fact within two business days.

### Testing

Changes should be tested in a way that matches their security, privacy, availability, and customer impact.

Security-sensitive changes should receive focused testing or documented review from the security owner or delegated engineering owner. This includes changes affecting authentication, authorization, customer data, subprocessors, retention, secrets, incident handling, or other security controls.

Test data should not contain production customer data unless explicitly approved and protected.

### Dependencies

Dependency updates may be handled through the normal pull request workflow. The reviewer or change owner should consider release notes, security advisories, and compatibility risk before merging material dependency updates.

### Documentation

Documentation changes may be made without separate security review unless they change customer-facing commitments, security policies, legal/privacy statements, subprocessors, retention, or other compliance-relevant content.

### Infrastructure and Vendor Configuration

Infrastructure and vendor configuration changes that affect production systems, customer data, or security controls must be communicated to the affected team members before or during the change. Where the change is codified or reviewable, it should be reviewed before deployment.

### Customer Workspace Changes

Toolbar may make changes to a customer workspace at the customer's request, or when required by law, contract, urgent security issue, or incident response. Customer workspace changes should be documented in a support request, customer communication, incident record, or other reviewable record.

### Roles and Responsibilities

The security owner is responsible for reviewing and updating this policy annually. The change owner is responsible for ensuring that material changes are reviewed, tested, documented, and followed up when needed.
