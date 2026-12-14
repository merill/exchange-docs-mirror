---
title: Single sign-on with hybrid deployments | Microsoft Learn
description: "Single sign-on enables users to access both the on-premises and Microsoft 365 or Office 365 organizations with a single username and password. It provides users with a familiar sign-on experience and can allow administrators to easily control account policies for Exchange Online organization mailboxes by using on-premises Active Directory management tools. While you don't have to configure a hybrid deployment with single sign-on enabled, we strongly recommend that you do. Without single sign-on, users will need to remember two different sets of credentials, one for your on-premises organization, and one for Microsoft 365 or Office 365. Here are a few other advantages to single sign-on:"
canonicalUrl: https://learn.microsoft.com/en-us/exchange/single-sign-on
platformId: e9953669-cf22-fd99-aa06-7c9b6b6b0a17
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
ms.author: srvar
author: msdmaguire
manager: serdars
f1.keywords: NOCSH
audience: ITPro
ms.topic: install-set-up-deploy
ms.service: exchange-server-it-pro
ms.localizationpriority: medium
ms.collection:
- Hybrid
- Ent_O365_Hybrid
- M365-email-calendar
ms.assetid: 050606f9-718d-4a1f-b7a6-50b08c6e9e07
ms.reviewer: ''
ms.date: 2018-06-25T00:00:00Z
document_id: 50117f9a-45dd-90fb-a592-6a12c6104875
document_version_independent_id: d07fe199-59af-86bf-fe79-c7e2d342a463
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-Exchange-pr/blob/live/Exchange/ExchangeHybrid/single-sign-on.md
site_name: Docs
depot_name: office.OfficeDocs-Exchange
schema: Conceptual
toc_rel: hybridtoc/toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-Exchange/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: single-sign-on
moniker_range_name: ''
source_path: Exchange/ExchangeHybrid/single-sign-on.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-Exchange-pr/blob/live/Exchange/ExchangeHybrid/single-sign-on.md
---

# Single sign-on with hybrid deployments

Single sign-on enables users to access both the on-premises and Microsoft 365 or Office 365 organizations with a single username and password. It provides users with a familiar sign-on experience and can allow administrators to easily control account policies for Exchange Online organization mailboxes by using on-premises Active Directory management tools. While you don't have to configure a hybrid deployment with single sign-on enabled, we strongly recommend that you do. Without single sign-on, users will need to remember two different sets of credentials, one for your on-premises organization, and one for Microsoft 365 or Office 365. Here are a few other advantages to single sign-on:

- **Exchange Online Archiving**: When single sign-on is deployed, on-premises Outlook users are prompted for their credentials when accessing archived content in the Exchange Online organization for the first time. However, users can then temporarily avoid future credential prompting by choosing "save password" and then will only be prompted for credentials again when their on-premises account password is changed. If single sign-on isn't deployed in Exchange organizations and Exchange Online Archiving is enabled, the on-premises user principal name (UPN) must match their Exchange Online account and users will always be prompted for their on-premises credentials when accessing their archive.
- **Policy control**: You can control account policies through Active Directory, which gives you the ability to manage password policies, workstation restrictions, lock-out controls, and more, without having to perform additional tasks in your Microsoft 365 or Office 365 organization.
- **Reduced support calls**: Forgotten passwords are a common source of support calls in all companies. If users have fewer passwords to remember, they are less likely to forget them.

You have three options when deploying single sign-on: password hash synchronization, pass-through authentication and federation, for example, Active Directory Federation Services (AD FS). All options are implemented by Microsoft Entra Connect. We strongly recommend using the password hash synchronization method unless you have a specific need that requires federation. Password hash synchronization provides many of the same benefits of federation without the complexity of its deployment.

To learn more about each option, see [Choose the right authentication method for your Microsoft Entra hybrid identity solution](/en-us/entra/identity/hybrid/connect/choose-ad-authn).

Important

We strongly recommend using MFA for all logins of users or admins in case of Hybrid Deployments.