---
title: Recipient Rate Limit | Microsoft Learn
description: Learn how the Recipient Rate Limit works, how it relates to other sending limits, and which options to use for high-volume email.
canonicalUrl: https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/rrl
platformId: 13d87f6d-5697-0e65-22c9-d99c8db6e86a
locale: en-us
uhfHeaderId: MSDocsHeader-Exchange
page_type: conceptual
Manager: serdars
ms.subservice: exo-mail-flow
ms.devlang: powershell
ROBOTS: INDEX,FOLLOW
breadcrumb_path: /exchange/breadcrumb/toc.json
recommendations: true
feedback_system: None
feedback_product_url: ''
ms.date: 2026-12-16T00:00:00Z
ms.topic: concept-article
ms.service: exchange-online
author: sunilbansal-61
ms.author: subansal
manager: rsing
ms.reviewer: subansal
document_id: 35886f70-01a0-a5c2-d22c-093ed5df39a7
document_version_independent_id: d9d2fd7b-c889-c4a9-45f1-4cece7d90f17
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-Exchange-pr/blob/live/Exchange/ExchangeOnline/mail-flow-best-practices/rrl.md
site_name: Docs
depot_name: office.OfficeDocs-Exchange
schema: Conceptual
toc_rel: ../onlinetoc/toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-Exchange/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: mail-flow-best-practices/rrl
moniker_range_name: ''
source_path: Exchange/ExchangeOnline/mail-flow-best-practices/rrl.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-Exchange-pr/blob/live/Exchange/ExchangeOnline/mail-flow-best-practices/rrl.md
---

# Recipient Rate Limit

The Recipient Rate Limit (RRL) is a per-mailbox cap on how many recipients a mailbox can send to over a rolling 24-hour window. When the mailbox reaches the limit, additional sends from that mailbox are blocked until enough time passes for the rolling count to fall below the threshold.

If there is a constant need to email more than the RRL threshold in a rolling 24-hour window, that is a strong signal that your workload is closer to bulk email than normal business messaging. High-volume sending patterns can resemble abusive behavior and can strain shared service resources. RRL helps limit abusive sending and encourages designing email workflows that fit supported, purpose-built channels for bulk or high-volume transactional email.

## What counts as bulk or high-volume email?

- Marketing or promotional campaigns (newsletters, offers, product announcements).
- High-volume transactional email (order confirmations, password resets, alerts) sent at scale.
- Large internal broadcasts (company-wide announcements, HR or emergency notifications).

Bulk email is typically automated, template-driven, and sent to many recipients at scale. Even when messages are legitimate, bulk patterns can look like abuse to protection systems. Designing for the right sending channel is the most reliable approach.

## Key sending limits

| Limit | Applies to | What it means |
| --- | --- | --- |
| Recipient Rate Limit (RRL) | Single mailbox | Caps recipients a mailbox can send to over a rolling 24-hour window. |
| Message Rate Limit (MRL) | Single mailbox | Caps message sending velocity (e.g., messages per minute) regardless of internal/external recipients. |
| Per-message recipient limit | Single message | Admin-customizable limit (up to 1,000) for total To/Cc/Bcc recipients in one message. |

Note

The RRL and MRL aren't customizable by admins but the per-message recipient limit can be set as appropriate.

## Methods for devices and applications to send email

Devices and applications can use one of three primary methods to send mail when the tenant uses Exchange Online:

- SMTP client submission (authenticated)
- SMTP relay via an inbound connector
- Direct Send

Each method has different constraints and different sending-limit behaviors.

### SMTP client submission (authenticated mailbox)

SMTP client submission uses a cloud mailbox to authenticate and send. Because it's mailbox-based, RRL and MRL apply to that mailbox. If your application needs to send at scale, you should implement pacing and retries, and you should design so the mailbox stays comfortably within limits.

You can use OAuth to improve security posture, but this doesn't change the RRL or MRL. Those limits are tied to the mailbox, not the authentication method. If you're modernizing, use OAuth for security and compliance reasons but don't expect it to raise sending limits.

### SMTP relay via connector (inbound connector)

SMTP relay allows an on-premises device or server to send through Exchange Online without a mailbox login. The connection is authenticated using an inbound connector, typically based on one or more static IP addresses, and in many cases certificate-based authentication is preferred over IP-based identification.

Because there isn't a single authenticated mailbox, the per-mailbox RRL doesn't apply in the same way. However, this is not a loophole for unlimited sending. Relay traffic is still subject to 'reasonable limits' and protection systems.

Important

Messages sent to external recipients by SMTP relay still count toward tenant-level external recipient limits. Tenant-level external limits count external recipients regardless of whether messages are sent via mailbox submission or relay.

### Direct Send (internal recipients only)

Direct Send sends unauthenticated email directly to Microsoft 365. It's simple and doesn't require a mailbox, but it can only deliver to recipients in your accepted domains (internal recipients). Direct Send cannot be used to relay to external recipients.

Because sending is treated like other anonymous traffic, standard filtering and throttling protections still apply. Use Direct Send for low-volume internal alerts or device workflows-not for high-volume scenarios.

### Quick decision guide

| Scenario | Recommended option | Why |
| --- | --- | --- |
| App/device sends as a mailbox and must reach external recipients | SMTP client submission (mailbox) within limits, or use purpose-built services for high volume | Per-mailbox limits apply; scale workloads should use purpose-built services. |
| On-premises device/server with static egress IP must send to internal and external recipients | SMTP relay via connector | No mailbox sign-in; identity is connector. External recipients still count toward tenant-level external limits. |
| Internal-only device alerts to your accepted domains | Direct Send | No mailbox required; internal recipients only. |

## Tenant-level external recipient limits (TERRL)

In addition to mailbox-level limits, tenants can also be subject to limits focused on external recipients. These tenant-level limits are especially relevant for applications that send to many recipients outside your organization.

If your primary workload is to send large volumes to external recipients, plan for a purpose-built service that is designed for that scale instead of trying to stretch Exchange Online mailboxes or relay beyond intended use.

## Best practices and alternatives for high-volume email

- Design within limits to pace sending, implement retry logic, and avoid bursts that exceed message sending velocity limits.
- For high-volume scenarios use purpose-built services rather than a standard Exchange Online mailbox.
- For internal high-volume scenarios, consider High Volume Email (HVE) for Microsoft 365 (internal recipients only).
- For external high-volume email, consider Azure Communication Services (ACS) Email or a specialized third-party provider.
- Use OAuth where possible for SMTP client submission; this improves security but does not change sending limits.

## References

- [Exchange Online limits](/en-us/office365/servicedescriptions/exchange-online-service-description/exchange-online-limits)
- [Set up a multifunction device or application to send email using Microsoft 365 or Office 365](/en-us/exchange/mail-flow-best-practices/how-to-set-up-a-multifunction-device-or-application-to-send-email-using-microsoft-365-or-office-365)
- [Authenticate an IMAP, POP, or SMTP connection using OAuth](/en-us/exchange/client-developer/legacy-protocols/how-to-authenticate-an-imap-pop-smtp-application-by-using-oauth)
- [High Volume Email for Microsoft 365](/en-us/exchange/mail-flow-best-practices/high-volume-mails-m365)
- [Azure Communication Services Email overview](/en-us/azure/communication-services/concepts/email/email-overview)