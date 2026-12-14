---
title: Perform Google Workspace migration to Microsoft 365 or Office 365 using Exchange Online PowerShell | Microsoft Learn
description: Instructions for migrating from Google Workspace to Microsoft 365 or Office 365 in stages by migrating users in batches using PowerShell
canonicalUrl: https://learn.microsoft.com/en-us/exchange/mailbox-migration/perform-gspace-migration-powershell
platformId: b313c42b-d797-3ced-2e3f-1455392610ce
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
document_id: bf3e6c99-8dc8-a5e1-8d3e-ee42dc11aa22
document_version_independent_id: 6ce4bffc-15aa-cc88-bbec-ad41b4bd0dcb
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-Exchange-pr/blob/live/Exchange/ExchangeOnline/mailbox-migration/perform-gspace-migration-powershell.md
site_name: Docs
depot_name: office.OfficeDocs-Exchange
schema: Conceptual
toc_rel: ../onlinetoc/toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-Exchange/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: mailbox-migration/perform-gspace-migration-powershell
moniker_range_name: ''
source_path: Exchange/ExchangeOnline/mailbox-migration/perform-gspace-migration-powershell.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-Exchange-pr/blob/live/Exchange/ExchangeOnline/mailbox-migration/perform-gspace-migration-powershell.md
---

# Perform Google Workspace migration to Microsoft 365 or Office 365 using Exchange Online PowerShell

## Create a migration endpoint in Microsoft 365 or Office 365

1. [Connect to Exchange Online PowerShell](/en-us/powershell/exchange/connect-to-exchange-online-powershell).
2. Find the email address for the super admin within the Google Workspace environment. This email address is used to test connectivity between Google Workspace and Microsoft 365 or Office 365. The following steps use 'admin123' as an example.
3. Run the following command:

    ```PowerShell
    Test-MigrationServerAvailability -Gmail -ServiceAccountKeyFileData $([System.IO.File]::ReadAllBytes("C:\\somepath\\yourkeyfile.json")) -EmailAddress admin123@fabrikaminc.net
    ```
4. Verify the test is successful.
5. If successful, run the following command:

    ```PowerShell
    New-MigrationEndpoint -Gmail -ServiceAccountKeyFileData $([System.IO.File]::ReadAllBytes("C:\\somepath\\yourkeyfile.json")) -EmailAddress admin123@fabrikaminc.net -Name gmailEndpoint
    ```

## Create a migration batch in Microsoft 365 or Office 365

1. [Connect to Exchange Online PowerShell](/en-us/powershell/exchange/connect-to-exchange-online-powershell).
2. Create a CSV file containing the set of all of the users you want to migrate. You need the filename in the upcoming command. The allowed headers are:

    - EmailAddress (required). Contains the primary email address for an existing Microsoft 365 or Office 365 mailbox.
    - Username (optional). Contains the Gmail primary email address, if it differs from EmailAddress.

    ```CSV
    EmailAddress
    will@fabrikaminc.net
    user123@fabrikaminc.net
    ```
3. Run the following command:

    ```PowerShell
    New-MigrationBatch -SourceEndpoint gmailEndpoint -Name gmailBatch -CSVData $([System.IO.File]::ReadAllBytes("C:\\somepath\\gmail.csv")) -TargetDeliveryDomain "o365.fabrikaminc.net"
    ```

    Tip

    See [New-MigrationBatch](/en-us/powershell/module/exchangepowershell/new-migrationbatch) for an explanation of all of the individual parameters you can use with this cmdlet.
4. Run the following command to start the migration batch:

    ```PowerShell
    Start-MigrationBatch -Identity gmailBatch
    ```

    Note

    When the batch starts, all the users to be migrated will be converted from MailUsers to Mailboxes. The Microsoft 365 or Office 365 Exchange license must be assigned only after this moment. You have 30 days to assign the license.

For more information, see the following articles:

- [Completion of migration batch in PowerShell](completion-gspae-migration-batch-powershell)
- [Overview of the process](how-it-all-works-in-the-backend)