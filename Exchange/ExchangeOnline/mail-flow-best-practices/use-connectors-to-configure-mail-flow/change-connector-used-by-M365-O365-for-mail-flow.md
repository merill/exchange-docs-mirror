---
title: Change a connector that Microsoft 365 or Office 365 is using for mail flow | Microsoft Learn
description: You can change a connector that Microsoft 365 or Office 365 is using for mail flow.
canonicalUrl: https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/use-connectors-to-configure-mail-flow/change-connector-used-by-m365-o365-for-mail-flow
platformId: 5cc8417b-2ac9-f816-e3cf-a41442cc99a3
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
ms.date: 2026-12-03T00:00:00Z
document_id: 5aad5fa1-e273-5717-5b2d-f2d5dba94baf
document_version_independent_id: c5f6185f-734d-01d8-8b53-7738ff69ec91
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-Exchange-pr/blob/live/Exchange/ExchangeOnline/mail-flow-best-practices/use-connectors-to-configure-mail-flow/change-connector-used-by-M365-O365-for-mail-flow.md
site_name: Docs
depot_name: office.OfficeDocs-Exchange
schema: Conceptual
toc_rel: ../../onlinetoc/toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-Exchange/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: mail-flow-best-practices/use-connectors-to-configure-mail-flow/change-connector-used-by-m365-o365-for-mail-flow
moniker_range_name: ''
source_path: Exchange/ExchangeOnline/mail-flow-best-practices/use-connectors-to-configure-mail-flow/change-connector-used-by-M365-O365-for-mail-flow.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-Exchange-pr/blob/live/Exchange/ExchangeOnline/mail-flow-best-practices/use-connectors-to-configure-mail-flow/change-connector-used-by-M365-O365-for-mail-flow.md
---

# Change a connector that Microsoft 365 or Office 365 is using for mail flow

To change settings for a connector, follow these steps:

In the Exchange admin center, go to **Mail flow** &gt; **Connectors**, and select the **Edit** icon on the connector you want to edit.

![Screenshot that shows the screen on which the connector settings can be edited.](../../exchangeonline/media/connector-editing-screen-new-eac.png)

The connector wizard opens, and you can make changes to the existing connector settings. While you change the connector settings, Microsoft 365 or Office 365 continues to use the existing connector settings for mail flow. When you save changes to the connector, Microsoft 365 or Office 365 starts using the new settings.