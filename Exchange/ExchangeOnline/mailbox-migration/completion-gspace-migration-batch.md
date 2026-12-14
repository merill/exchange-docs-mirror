---
title: Completion of migration batch in Exchange Online | Microsoft Learn
description: Overview to completion of migration batch
canonicalUrl: https://learn.microsoft.com/en-us/exchange/mailbox-migration/completion-gspace-migration-batch
platformId: fef2f8e0-ea61-2152-a2d3-790040b85380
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
ms.author: mchollinger
author: AshaIyengar21
manager: serdars
audience: Admin
ms.topic: upgrade-and-migration-article
ms.service: exchange-online
ms.localizationpriority: medium
search.appverid: MET150
f1.keywords: NOCSH
ms.custom: seo-marvel-jun2021
ms.date: 2026-12-05T00:00:00Z
document_id: 1cc48705-e64b-5df4-b40e-d0096b858342
document_version_independent_id: 9f537fbd-cdc9-1e72-53fa-ef52a6a0dc4f
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-Exchange-pr/blob/live/Exchange/ExchangeOnline/mailbox-migration/completion-gspace-migration-batch.md
site_name: Docs
depot_name: office.OfficeDocs-Exchange
schema: Conceptual
toc_rel: ../onlinetoc/toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-Exchange/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: mailbox-migration/completion-gspace-migration-batch
moniker_range_name: ''
source_path: Exchange/ExchangeOnline/mailbox-migration/completion-gspace-migration-batch.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-Exchange-pr/blob/live/Exchange/ExchangeOnline/mailbox-migration/completion-gspace-migration-batch.md
---

# Completion of migration batch in Exchange Online

Based on whether you're using EAC, or PowerShell cmdlets to perform the migration, the completion process differs.

## Finalizing your migration

After you have successfully migrated all of your Google Workspace users to Microsoft 365 or Office 365, you can switch your primary MX record to point to Microsoft 365 or Office 365. The update to the MX record propagates slowly, taking up to the length of time in the record's previous TTL (time to live). At this point, you're free to decommission your source Google Workspace tenant.