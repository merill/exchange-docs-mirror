---
title: Remote Connectivity Analyzer tests for Exchange Online | Microsoft Learn
description: The Microsoft Exchange Remote Connectivity Analyzer (ExRCA) helps you make sure that connectivity for your Exchange servers is set up correctly. If you're having problems, it can also help you find and fix these problems. The ExRCA website can run tests to check for Microsoft Exchange ActiveSync, Exchange Web Services, Microsoft Outlook, and internet email connectivity.
canonicalUrl: https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/remote-connectivity-analyzer-tests
platformId: bd90101f-37a6-5d6f-cc8c-74607ea240ff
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
ms.assetid: 251505e6-0907-44cd-859f-bd9402e6a397
ms.reviewer: ''
ms.collection: exchange-online
audience: ITPro
ms.service: exchange-online
f1.keywords: NOCSH
manager: serdars
ms.date: 2026-12-04T00:00:00Z
document_id: 21b5e59e-b1df-376c-22f3-fedf3a1e2fe9
document_version_independent_id: 459dc342-6e86-2a47-3552-bfafdf968710
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-Exchange-pr/blob/live/Exchange/ExchangeOnline/clients-and-mobile-in-exchange-online/remote-connectivity-analyzer-tests.md
site_name: Docs
depot_name: office.OfficeDocs-Exchange
schema: Conceptual
toc_rel: ../onlinetoc/toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-Exchange/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: clients-and-mobile-in-exchange-online/remote-connectivity-analyzer-tests
moniker_range_name: ''
source_path: Exchange/ExchangeOnline/clients-and-mobile-in-exchange-online/remote-connectivity-analyzer-tests.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-Exchange-pr/blob/live/Exchange/ExchangeOnline/clients-and-mobile-in-exchange-online/remote-connectivity-analyzer-tests.md
---

# Remote Connectivity Analyzer tests for Exchange Online

The [Microsoft Exchange Remote Connectivity Analyzer (ExRCA)](https://testconnectivity.microsoft.com/) helps you make sure that connectivity for your Exchange service is set up correctly. If you're having problems, it can also help you find and fix these problems. The ExRCA website can run tests to check for Microsoft Exchange ActiveSync, Exchange Web Services, Microsoft Outlook, and internet email connectivity.

## Remote Connectivity Analyzer tests

You can perform several tests with the ExRCA. The following tests work on Exchange 2010 and later versions, including Exchange Online:

- Exchange DNS (only available in the Office 365 tab)
- Exchange ActiveSync
- Exchange Web Services
- Outlook
- Internet email

### Exchange Domain Name Server (DNS) tests

You can run the following tests for Exchange DNS:

- **Help Identify My Issue with Exchange DNS (only available in the Office 365 tab)**: This test will check the external domain name settings for your verified domain in Office 365. The test will look for issues with mail delivery such as not receiving incoming email from the Internet and Outlook client connectivity issues that involve connecting to Outlook and Exchange Online.

### Exchange ActiveSync tests

You can run the following tests for Exchange ActiveSync:

- **Exchange ActiveSync**: This test simulates the steps that a mobile device uses to connect to an Exchange server using Exchange ActiveSync.

### Exchange Web Services connectivity tests

Note

Exchange Web Services (EWS) is being retired in Exchange Online. EWS functionality and related connectivity tests may be unavailable as the retirement progresses. For supported application integration scenarios, migrate to Microsoft Graph.

The Exchange Web Services tests check the settings for many of the Exchange Web Services. You can run the following tests for Exchange Web Services:

- **Synchronization, Notification, Availability, and Automatic Replies**: These tests walk through many basic Exchange Web Services tasks to confirm that they're working. This is useful for IT administrators who want to troubleshoot external access using Exchange Web Services clients in supported environments.
- **Service Account Access (Developers)**: This test verifies a service account's ability to access a specified mailbox, create and delete items in it, and access it via Exchange impersonation. This test is primarily used by application developers to test the ability to access mailboxes with alternate credentials.
- **Free/Busy (only available in the Office 365 tab)**: This test verifies that an Office 365 mailbox can access the free/busy information of an on-premises mailbox, and vice versa (one direction per test run).

### Microsoft Office Outlook Connectivity tests

You can run the following tests for Outlook connectivity:

- **Outlook Connectivity**: This test checks Outlook connectivity from the internet. Exchange Online supports MAPI over HTTP; [RPC over HTTP is no longer supported for Exchange Online](/en-us/troubleshoot/exchange/administration/rpc-over-http-end-of-support).

### Internet email tests

You can run the following tests for internet email:

- **Inbound SMTP E-Mail**: This test walks through the steps an internet email server uses to send inbound SMTP email to your domain.
- **Outbound SMTP E-Mail**: This test checks your outbound IP address for certain requirements. This includes Reverse DNS, Sender ID, and RBL checks.
- **POP Email**: This test walks through the steps an email client uses to connect to a mailbox using POP3.
- **IMAP Email**: This test walks through the steps an email client uses to connect to a mailbox using IMAP.