---
title: Configure mobile phones to access email in Exchange Online | Microsoft Learn
description: You can configure a mobile phone to use Microsoft Exchange ActiveSync. You should perform this procedure on each mobile phone in your organization.
canonicalUrl: https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/exchange-activesync/configure-email-on-mobile-phone
platformId: a2c76f89-f68c-44d5-64f3-55bb8762c2d8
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
ms.localizationpriority: medium
ms.topic: article
author: Srividyavaranasi
ms.author: srvar
ms.assetid: 8d6e2cea-265a-43d9-a074-076f35658436
ms.reviewer: ''
ms.collection:
- exchange-online
- M365-email-calendar
audience: ITPro
ms.service: exchange-online
f1.keywords: NOCSH
manager: serdars
ms.date: 2026-12-03T00:00:00Z
document_id: 76e5ae32-b6bf-3623-cbf9-f39ebd842eaf
document_version_independent_id: 1d48750a-76ef-e18c-c50d-b5557248438f
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-Exchange-pr/blob/live/Exchange/ExchangeOnline/clients-and-mobile-in-exchange-online/exchange-activesync/configure-email-on-mobile-phone.md
site_name: Docs
depot_name: office.OfficeDocs-Exchange
schema: Conceptual
toc_rel: ../../onlinetoc/toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-Exchange/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: clients-and-mobile-in-exchange-online/exchange-activesync/configure-email-on-mobile-phone
moniker_range_name: ''
source_path: Exchange/ExchangeOnline/clients-and-mobile-in-exchange-online/exchange-activesync/configure-email-on-mobile-phone.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-Exchange-pr/blob/live/Exchange/ExchangeOnline/clients-and-mobile-in-exchange-online/exchange-activesync/configure-email-on-mobile-phone.md
---

# Configure mobile phones to access email in Exchange Online

You can configure a mobile phone to use Microsoft Exchange ActiveSync. You should perform this procedure on each mobile phone in your organization.

## Prerequisites

- You've reviewed the manufacturer's documentation for the mobile phone you want to configure.
- Exchange ActiveSync is enabled for the user's mailbox. The mobile email client supports Exchange ActiveSync protocol version 16.1 or later and modern authentication.

Note

For device-specific information about setting up Microsoft Exchange-based email on a phone or tablet, see [Set up Office apps and email on a mobile device](https://support.microsoft.com/office/7dabb6cb-0046-40b6-81fe-767e0b1f014f).

## Configure a mobile phone to use Exchange ActiveSync

Most mobile phones and devices are capable of using Autodiscover to configure the mobile email client to use Exchange ActiveSync. To configure an Exchange Online email account, use a mobile email client that supports modern authentication (OAuth 2.0). Enter the user's email address and follow the sign-in prompts, including multifactor authentication if required.

If the mobile phone is unable to contact the Exchange server automatically through Autodiscover, you'll need to set up the mobile phone manually. Manual setup requires the user's email address and password, as well as the Exchange ActiveSync server name. In most organizations, the Exchange ActiveSync server name is the same as the Outlook on the web (formerly known as Outlook Web App) server name without the /owa, for example, mail.contoso.com.