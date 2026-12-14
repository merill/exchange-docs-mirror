---
title: Sharing in Exchange Online | Microsoft Learn
description: You may need to coordinate schedules with people in different organizations or with friends and family members so that you can work together on projects or plan social events. With Microsoft 365 and Office 365, administrators can set up different levels of calendar access in Exchange Online to allow businesses to collaborate with other businesses and to let users share their schedules with others. Business-to-business calendar sharing is set up by creating organization relationships. User-to-user calendar sharing is set up by applying sharing policies.
canonicalUrl: https://learn.microsoft.com/en-us/exchange/sharing/sharing
platformId: c3428f98-9fa9-81e9-3e08-1adbc29f0dec
locale: en-us
uhfHeaderId: MSDocsHeader-Exchange
page_type: conceptual
Manager: serdars
ms.subservice: sharing
ms.devlang: powershell
ROBOTS: INDEX,FOLLOW
breadcrumb_path: /exchange/breadcrumb/toc.json
recommendations: true
feedback_system: None
feedback_product_url: ''
ms.localizationpriority: medium
ms.topic: concept-article
author: navanethan-msft
ms.author: nagangat
ms.assetid: 7a7bc6fe-3ab8-4d39-a655-ec3390a1437e
ms.reviewer: ''
f1.keywords: NOCSH
ms.collection:
- exchange-online
- M365-email-calendar
- essentials-manage
audience: ITPro
ms.service: exchange-online
manager: dansimp
ms.date: 2026-12-02T00:00:00Z
document_id: 39cc4696-4255-cf58-5f79-830a1d544623
document_version_independent_id: fa1c6a8d-b156-4132-dd0a-70b31ec199ac
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-Exchange-pr/blob/live/Exchange/ExchangeOnline/sharing/sharing.md
site_name: Docs
depot_name: office.OfficeDocs-Exchange
schema: Conceptual
toc_rel: ../onlinetoc/toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-Exchange/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: sharing/sharing
moniker_range_name: ''
source_path: Exchange/ExchangeOnline/sharing/sharing.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-Exchange-pr/blob/live/Exchange/ExchangeOnline/sharing/sharing.md
---

# Sharing in Exchange Online

You may need to coordinate schedules with people in different organizations or with friends and family members so that you can work together on projects or plan social events. With Microsoft 365 and Office 365, administrators can set up different levels of calendar access in Exchange Online to allow businesses to collaborate with other businesses and to let users share their schedules with others. Business-to-business calendar sharing is set up by creating organization relationships. User-to-user calendar sharing is set up by applying sharing policies.

Note

Organization Sharing functionality of the Classic Exchange admin center experience is available in the new Exchange admin center as we continue to work on updated versions. If you're using **Edge** incognito and this page isn't working, enable the [third-party cookies](https://support.microsoft.com/microsoft-edge/temporarily-allow-cookies-and-site-data-in-microsoft-edge-597f04f2-c0ce-f08c-7c2b-541086362bd2).

## Sharing Scenarios in Exchange Online

The following sharing scenarios are supported in Exchange Online:

| Sharing goal | Setting to use | Requirements |
| --- | --- | --- |
| Share calendars with another Microsoft 365 or Office 365 organization | Organization relationships | None, ready to configure |
| Share calendars with an on-premises Exchange organization | Organization relationships | The on-premises Exchange administrator has to set up an authentication relationship with the cloud (also known as "federation") and must meet minimum software requirements |
| Share a Microsoft 365 or Office 365 user's calendar with another internet user | Sharing policies | None, ready to configure |
| Share a Microsoft 365 or Office 365 user's calendar with an Exchange on-premises user | Sharing policies | The on-premises Exchange administrator has to set up an authentication relationship with the cloud (also known as "federation") and must meet minimum software requirements |

## Sharing documentation

The following table contains links to articles that will help you learn about and manage sharing in Exchange Online.

| Topic | Description |
| --- | --- |
| [Organization relationships in Exchange Online](organization-relationships/organization-relationships) | Learn more about the one-to-one relationships between organizations that enable calendar free/busy sharing. |
| [Sharing policies in Exchange Online](sharing-policies/sharing-policies) | Learn more about the person-to-person policies that enable calendar sharing. |