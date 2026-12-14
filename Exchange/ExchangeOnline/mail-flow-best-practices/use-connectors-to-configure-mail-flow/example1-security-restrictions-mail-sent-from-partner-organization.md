---
title: Example 1 - Require that email sent from your partner organization domain contosobank.com is encrypted using transport layer security (TLS) | Microsoft Learn
description: Example 1 - Security restrictions to mails sent from your partner organization to Microsoft 365 or Office 365.
canonicalUrl: https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/use-connectors-to-configure-mail-flow/example1-security-restrictions-mail-sent-from-partner-organization
platformId: 77dcdb55-7ad6-7a34-2b13-b2c021880257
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
ms.localizationpriority: medium
ms.topic: article
author: v-smandalika
ms.author: v-smandalika
ms.assetid: 1ce4d6a4-41ba-4d1e-9ca9-e826252c1041
ms.reviewer: ''
f1.keywords: NOCSH
ms.collection: exchange-online
audience: ITPro
ms.service: exchange-online
manager: serdars
ms.date: 2023-10-20T00:00:00Z
document_id: 6e9dcabf-6448-1120-cac1-66a2c32606d0
document_version_independent_id: 6b5ec032-0aab-6497-bf0c-6c465f59c6d7
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-Exchange-pr/blob/live/Exchange/ExchangeOnline/mail-flow-best-practices/use-connectors-to-configure-mail-flow/example1-security-restrictions-mail-sent-from-partner-organization.md
site_name: Docs
depot_name: office.OfficeDocs-Exchange
schema: Conceptual
toc_rel: ../../onlinetoc/toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-Exchange/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: mail-flow-best-practices/use-connectors-to-configure-mail-flow/example1-security-restrictions-mail-sent-from-partner-organization
moniker_range_name: ''
source_path: Exchange/ExchangeOnline/mail-flow-best-practices/use-connectors-to-configure-mail-flow/example1-security-restrictions-mail-sent-from-partner-organization.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-Exchange-pr/blob/live/Exchange/ExchangeOnline/mail-flow-best-practices/use-connectors-to-configure-mail-flow/example1-security-restrictions-mail-sent-from-partner-organization.md
---

# Example 1 - Require that email sent from your partner organization domain contosobank.com is encrypted using transport layer security (TLS)

To do this configuration, specify your partner organization domain name to identify mails from that partner, and then choose transport layer security (TLS) encryption when you create the connector for mail flow from your partner to Microsoft 365 or Office 365.

During setup of the connector in the New EAC, use the options as shown in the following screenshots:

![Screenshot that shows the screen on which TLS encryption is done.](../../exchangeonline/media/connector-partner-to-365-encryption-tls.png)

Use the screen shown in the following screenshot to enter your partner organization's domain name(s) so that the connector can identify mails sent by your partner:

![Screenshot that shows the screen on which the domain name is set.](../../exchangeonline/media/domain-name-partner-to-365-encryption-tls.png)

Choose the setting shown in the following screenshot to require encryption for all emails from ContosoBank.com using TLS:

![Screenshot that shows the screen on which the mandatory TLS encryption is configured.](../../exchangeonline/media/requiring-tls-encryption.png)

During setup of the connector in the Classic EAC, use the options as shown in the following screenshots:

![Screenshot that shows to choose to use the sender's domain name.](../../exchangeonline/media/3b3b0cc6-3928-4cab-a022-436821f9d559.png)

Use the screen shown in the following screenshot to enter your partner organization's domain name(s) so that the connector can identify mails sent by your partner:

![Screenshot that shows to add partner organization domain name.](../../exchangeonline/media/6ea7db5c-71ff-41cb-bfcd-89be4106f7e1.png)

Choose the setting shown in the following screenshot to require encryption for all emails from ContosoBank.com using TLS:

![Screenshot that shows choose TLS to encrypt email from partner organization.](../../exchangeonline/media/0de0e09c-8420-419f-87fc-cf66f10098ec.png)

When you choose these settings, all emails from your partner organization's domain, ContosoBank.com, must be encrypted using TLS. Any mail that's not encrypted will be rejected.