# Information Classification Policy

Last updated: 2026-07-02

## Purpose

Toolbar catalogs and classifies data and in-scope assets to understand security risk and apply appropriate controls.

## Scope

This policy applies to customer data, production data, credentials, source code, employee information, financial records, vendor and security records, business records, and systems used to operate Toolbar.

## Policy

### Asset Cataloging

Toolbar should catalog material assets with:

- Description: what the asset is.
- Risk: high, medium, or low.
- Use: how the asset is used.
- Location: where it is stored, processed, or backed up.
- Sharing: whether it is shared with vendors, subprocessors, customers, or other third parties.
- Owner: who is responsible for the asset.

New data categories, new systems, or material changes in data use should be reviewed for alignment with Toolbar's privacy, contractual, retention, and security obligations.

### Approved Systems

High-risk data must be stored, processed, and shared only through approved company systems or approved vendors. Customer data, secrets, production credentials, and security evidence must not be stored in personal accounts or unmanaged personal storage.

Customer data, secrets, production credentials, and non-public source code must not be entered into external tools, including AI tools, unless the tool has been approved for that data use.

## Asset Risk Classification

| Risk category | Definition |
| --- | --- |
| High risk | Data or systems where unauthorized disclosure, modification, loss, or compromise could materially affect customers, users, Toolbar operations, legal obligations, or security posture. Examples include customer workspace data, production databases, production credentials, connector tokens, payment/accounting records, incident records, security evidence, DPA records, and systems with production or administrative access. |
| Medium risk | Non-public data or systems where unauthorized disclosure or compromise could have limited business, operational, or security impact. Examples include internal planning documents, non-public product metrics, support records, vendor reviews, access review records, and internal engineering documentation without secrets or production access. |
| Low risk | Public or low-sensitivity data and systems where unauthorized disclosure or compromise would not materially affect customers, users, Toolbar operations, or security. Examples include approved public website content, public policies, public subprocessor information, and non-production test resources without customer data or privileged access. |

When multiple classifications may apply, the highest applicable classification should be used. Assets that are not classified and contain customer, credential, security, legal, employee, financial, or production information should be treated as high risk until reviewed.

## Roles and Responsibilities

The security owner is responsible for maintaining the asset classification approach and reviewing material assets at least annually and when new data categories, systems, subprocessors, or material data uses are introduced.
