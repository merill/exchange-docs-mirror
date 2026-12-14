---
title: Enable 2-step verification for your Google apps users in Exchange Online | Microsoft Learn
description: If you want to migrate email for your Google app users to Microsoft 365 or Office 365, the users need to create an app password that you use together with their Google apps password to connect to their Gmail. Before they can create an app password, you have to allow them to turn on two-step verification in the Google Admin console.
canonicalUrl: https://learn.microsoft.com/en-us/exchange/mailbox-migration/migrating-imap-mailboxes/enable-2-step-verification-for-google-apps
platformId: 36d82908-9273-d58f-929a-2c8289a5ac76
locale: en-us
uhfHeaderId: MSDocsHeader-Exchange
page_type: conceptual
Manager: serdars
ms.subservice: exo-mailbox-migration
ms.devlang: powershell
ROBOTS: INDEX,FOLLOW
breadcrumb_path: /exchange/breadcrumb/toc.json
recommendations: true
feedback_system: None
feedback_product_url: ''
ms.localizationpriority: medium
ms.topic: how-to
author: AshaIyengar21
ms.author: mchollinger
ms.assetid: 4c70c606-5e95-4cf7-abce-cf85f1ac4179
ms.reviewer: tonymathew
ms.collection:
- exchange-online
- M365-email-calendar
search.appverid:
- MET150
- MOE150
- MBS150
- BCS160
audience: Admin
f1.keywords: CSH
ms.custom: Adm_O365
ms.service: exchange-online
manager: serdars
ms.date: 2026-12-05T00:00:00Z
document_id: a437a2a0-990b-ac03-40f1-3d15797d70a3
document_version_independent_id: bcebb73e-7960-32ca-e964-a6c30e25ea25
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-Exchange-pr/blob/live/Exchange/ExchangeOnline/mailbox-migration/migrating-imap-mailboxes/enable-2-step-verification-for-google-apps.md
site_name: Docs
depot_name: office.OfficeDocs-Exchange
schema: Conceptual
toc_rel: ../../onlinetoc/toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-Exchange/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: mailbox-migration/migrating-imap-mailboxes/enable-2-step-verification-for-google-apps
moniker_range_name: ''
source_path: Exchange/ExchangeOnline/mailbox-migration/migrating-imap-mailboxes/enable-2-step-verification-for-google-apps.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-Exchange-pr/blob/live/Exchange/ExchangeOnline/mailbox-migration/migrating-imap-mailboxes/enable-2-step-verification-for-google-apps.md
---

# Enable 2-step verification for your Google apps users in Exchange Online

If you want to migrate email for your Google app users to Microsoft 365 or Office 365, the users need to create an app password that you use together with their Google apps password to connect to their Gmail. Before they can create an app password, you have to allow them to turn on two-step verification in the Google Admin console.

## Enable two-step verification

In order for your users to create an app password, they have to first enable two-step verification.

**To enable two-step verification for your Google apps domain**

1. Sign in to the Google Admin console.
2. On the console, choose **Security**.

    ![In the Google Admin console choose Security.](../../exchangeonline/mailbox-migration/media/f0c0536d-527c-419d-b0c8-02e452fb4b4d.png)
3. On the **Security** page, choose **Basic settings**.

    ![On the Security page choose Basic settings.](../../exchangeonline/mailbox-migration/media/ff1dd30f-6e45-43ca-9fd0-ed7de9e12131.png)

    And then check the check-box next to **Allow users to turn on 2-step verification**.

    ![Check Allow users to turn on 2-step verification.](../../exchangeonline/mailbox-migration/media/e7870fee-90c5-47c8-8428-4130bf4c951c.png)
4. Your users can now turn on two-step verification and create an app password as described here: [Prepare your Gmail account for connecting to Outlook and Microsoft 365 or Office 365](prepare-gmail-or-g-suite-accounts).