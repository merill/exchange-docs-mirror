---
title: Built-in security add-on for on-premises mailboxes | Microsoft Learn
description: Admins can learn about using the Built-in security add-on for on-premises mailboxes, including hybrid environments.
canonicalUrl: https://learn.microsoft.com/en-us/exchange/standalone-eop/standalone-eop
platformId: d40ce79e-fd09-63c0-0085-e405ad79217d
locale: en-us
uhfHeaderId: MSDocsHeader-Exchange
page_type: conceptual
Manager: serdars
ms.subservice: ''
ms.devlang: powershell
ROBOTS: INDEX,FOLLOW
breadcrumb_path: /exchange/breadcrumb/toc.json
recommendations: true
feedback_system: None
feedback_product_url: ''
f1.keywords: NOCSH
ms.author: chrisda
author: chrisda
manager: deniseb
ms.date: 2026-12-09T00:00:00Z
audience: ITPro
ms.topic: overview
ms.localizationpriority: medium
ms.assetid: ''
ms.service: exchange-online
document_id: 99f5438a-2743-f7cd-037c-805971181fe7
document_version_independent_id: f3c85cbb-19fc-1c72-ce21-5af06966f326
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-Exchange-pr/blob/live/Exchange/ExchangeHybrid/standalone-eop/standalone-eop.md
site_name: Docs
depot_name: office.OfficeDocs-Exchange
schema: Conceptual
toc_rel: ../hybridtoc/toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-Exchange/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: standalone-eop/standalone-eop
moniker_range_name: ''
source_path: Exchange/ExchangeHybrid/standalone-eop/standalone-eop.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-Exchange-pr/blob/live/Exchange/ExchangeHybrid/standalone-eop/standalone-eop.md
---

# Built-in security add-on for on-premises mailboxes

The built-in security features for all cloud mailboxes are present in all organizations with cloud mailboxes and help protect your cloud organization against malware, spam, and phishing (spoofing). For more information, see [Built-in security features for all cloud mailboxes](/en-us/defender-office-365/eop-about).

Organizations with on-premises email environments and no cloud mailboxes can use **the Built-in security add-on for on-premises mailboxes** as a separate subscription. The add-on provides core email security features, including anti-malware, anti-spam, and anti-phishing protection. However, some features available for Exchange Online mailboxes aren't supported for on-premises mailboxes. The on-premises email organization can use Microsoft Exchange or other SMTP email products.

Tip

If you have an on-premises Exchange organization and you purchased additional Exchange Enterprise CAL with Services licenses, the built-in security features for all cloud mailboxes are part of the included services.

If you configured a hybrid deployment between your on-premises Exchange Organization and Exchange Online, you can configure the built-in security features for all cloud mailboxes to protect your on-premises mailboxes. For more information about hybrid, see [Exchange Server hybrid deployments](../exchange-hybrid).

The Built-in security add-on for on-premises mailboxes can simplify the management of your on-premises email organization and alleviate many of the burdens that come with maintaining on-premises hardware and software.

The articles in this content area apply to the Built-in security add-on for on-premises mailboxes. To learn more about the Built-in security add-on for on-premises mailboxes, check out the [Exchange Online Protection service description](/en-us/office365/servicedescriptions/exchange-online-protection-service-description/exchange-online-protection-service-description).

- **General**:
    - [Set up the Built-in security add-on for on-premises mailboxes](set-up-your-eop-service)
    - [Best practices for configuring the Built-in security add-on for on-premises mailboxes](best-practices-for-configuring-eop)
    - [Exchange admin center in the Built-in security add-on for on-premises mailboxes](exchange-admin-center-eop)
    - [The Built-in security add-on for on-premises mailboxes in China](standalone-eop-china)
- **Permissions**:
    - [Permissions in Exchange Online (and in the Built-in security add-on for on-premises mailboxes)](/en-us/exchange/permissions-exo/permissions-exo)
    - [Manage role groups in Exchange Online (and in the Built-in security add-on for on-premises mailboxes)](/en-us/exchange/permissions-exo/role-groups)
- **Recipients**:
    - [Manage recipients in the Built-in security add-on for on-premises mailboxes](manage-recipients-in-eop)
    - [Manage mail users in Exchange Online (and in the Built-in security add-on for on-premises mailboxes)](/en-us/exchange/recipients-in-exchange-online/manage-mail-users)
- **Auditing**:
    - [Auditing reports in the Built-in security add-on for on-premises mailboxes](auditing-reports-in-eop)
    - [View the admin audit log](/en-us/exchange/security-and-compliance/exchange-auditing-reports/view-administrator-audit-log)
    - [Run an administrator role group report](/en-us/exchange/security-and-compliance/exchange-auditing-reports/search-role-group-changes)
- **Anti-spam**:
    - [Deliver cloud-detected spam to the Junk Email folder in on-premises mailboxes](configure-eop-spam-protection-hybrid)
- **Scripts**:
    - [Sample script to view settings for the Built-in security add-on for on-premises mailboxes in multiple organizations](sample-script-standalone-eop-settings-to-multiple-tenants)