# Business Continuity and Disaster Recovery Policy

Last updated: 2026-07-01

## Purpose

Toolbar should be able to recover production-critical data and continue core operations after provider, deployment, application, or other disruptive events.

## Scope

This policy covers production application hosting, database services, background workers, email delivery, monitoring, public status communication, and critical vendors required to provide Toolbar.

## Policy

- Production-critical systems should use managed providers or documented recovery procedures.
- Production deployments should be repeatable from source control and the hosting provider.
- Backup and recovery assumptions must be verified periodically. Toolbar's default cadence is annual unless risk, customer commitments, incidents, material infrastructure changes, or material data-store changes require earlier verification.
- Critical services, vendors, and continuity assumptions must be reviewed at least annually.
- Data stores not covered by managed database backups must be classified as re-creatable, separately backed up, out of scope, or documented exception.
- Suspected outages and security incidents must follow the incident response process. Material gaps identified during continuity or recovery reviews must be tracked to resolution.

## Backup and Recovery

Toolbar relies primarily on managed provider backup, redundancy, and recovery capabilities. Production application servers are stateless and can be redeployed from source control and the hosting provider. Production-critical durable customer and application data is primarily stored in the managed production database.

The engineering owner must maintain backup and recovery evidence that identifies:

- Production-critical data stores and their backup or recovery path.
- Backup frequency, retention, and restore mechanism.
- Who can initiate a restore and how restore access is controlled.
- Expected or observed recovery point and recovery time.
- Any data or configuration outside the managed database backup path that must be recreated, separately backed up, or documented as an exception.

Periodic backup and recovery verification supports availability control expectations. Annual verification is Toolbar's default operating routine unless risk, customer commitments, incidents, material infrastructure changes, or material data-store changes require earlier verification.

The annual backup and recovery verification should confirm, at minimum:

- A current production database backup or restore point exists.
- The restore path is documented and understood.
- A restore, clone, downloaded backup inspection, previous completed restore, or provider-supported equivalent supports recovery of production-critical data without modifying production.
- Data outside the database backup path has a documented recovery decision or is out of scope for the review.

## Continuity Planning

The security owner should maintain a continuity note that identifies critical services and vendors, manual support or communication workarounds, decision owners for incidents and customer communications, and how to reach key team members or vendors if normal systems are unavailable.
