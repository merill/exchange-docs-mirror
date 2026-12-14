---
title: Microsoft 365 Mail migration app in Google Marketplace | Microsoft Learn
description: Documentation regarding the Google Marketplace app that helps with the migration of mailboxes into Microsoft 365.
canonicalUrl: https://learn.microsoft.com/en-us/exchange/mailbox-migration/google-marketplace-app-migration
platformId: 6347c52d-64e3-3fef-58c7-58e5c746770f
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
author: MicrosoftHeidi
ms.author: heidip
manager: jtremper
ms.date: 2026-12-14T00:00:00Z
ms.topic: upgrade-and-migration-article
ms.service: exchange-online
ms.localizationpriority: Medium
ms.collection: ''
ms.reviewer: tonymathew
search.appverid: MET150
f1.keywords: ''
audience: ITAdmin
document_id: d55c5f5c-a995-58b6-2d16-5a90fd4ff7ae
document_version_independent_id: 96ce0ffa-b48b-590a-254f-4bea361de710
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-Exchange-pr/blob/live/Exchange/ExchangeOnline/mailbox-migration/google-marketplace-app-migration.md
site_name: Docs
depot_name: office.OfficeDocs-Exchange
schema: Conceptual
toc_rel: ../onlinetoc/toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-Exchange/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: mailbox-migration/google-marketplace-app-migration
moniker_range_name: ''
source_path: Exchange/ExchangeOnline/mailbox-migration/google-marketplace-app-migration.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-Exchange-pr/blob/live/Exchange/ExchangeOnline/mailbox-migration/google-marketplace-app-migration.md
---

# Microsoft 365 Mail migration app in Google Marketplace

## Introduction

Microsoft 365 provides Simplified Gmail Migration (SGM) in the Microsoft 365 admin center to help small and medium-sized businesses migrate mailboxes from Google Workspace (GWS) to Exchange Online (EXO).

To make the migration from GWS mail to EXO a seamless experience, we're introducing a Google marketplace app called **Microsoft 365 Mail Migration**. This article explains the purpose and the details of the app, and also provides you a link to the SGM solution in MAC.

Note

To install this app in your Google Admin console, you need administrator privileges.

## Purpose

When you, the tenant admin in charge of migration, log into the MAC, you can start your SGM experience from the [Google Workspace Migration page](https://admin.microsoft.com/Adminportal/Home#/featureexplorer/migration/GoogleMigration).

You need to log in to the Google Admin Console using your admin credentials. The experience then guides you to install the Microsoft 365 Mail Migration app from the Google marketplace in your Google Admin Console.

By installing the app, you're granting the following permissions via the respective APIs:

| Purpose | API |
| --- | --- |
| Get primary domain when creating migration endpoint | https://www.googleapis.com/auth/admin.directory.customer.readonly |
| Get tenant user count | https://www.googleapis.com/auth/admin.reports.usage.readonly |
| Get ID token | https://www.googleapis.com/auth/userinfo.email |
| Scan tenant users | https://www.googleapis.com/auth/admin.directory.resource.calendar.readonly |
| Migrate Contacts | https://www.googleapis.com/auth/contacts |
| Migrate Tasks | https://www.googleapis.com/auth/tasks.readonly |
| Migrate Calendar | https://www.googleapis.com/auth/calendar |
| Migrate Gmail | https://www.googleapis.com/auth/gmail.settings.sharinghttps://www.googleapis.com/auth/userinfo.emailhttps://www.googleapis.com/auth/userinfo.profilehttps://mail.google.com/ |

The app includes an OAuth2 client and a service account. The OAuth2 client is used to do Google OAuth and the service account is used for migration purposes. The app will create a migration endpoint, and query the GWS primary domain to scan and present tenant user and resource information. With the permissions mentioned in this article being granted, the service account will sync the user's data of your selection from GWS to EXO. In this experience, you choose the data (Mail, Calendar, Contacts, Tasks, Rules, Permissions, and Delegates) as well as the duration (all or between date ranges) you want to migrate for each user.

Important

The app does **not** modify or delete your data from GWS mail, calendar, contacts, or tasks.

## Ready to migrate your GWS mailboxes to Microsoft 365 Exchange?

When you're ready to migrate, start your migration from the consolidated [Google Workspace Migration page](https://admin.microsoft.com/Adminportal/Home#/featureexplorer/migration/GoogleMigration), where you can migrate not only your GWS mailboxes but your GWS Drive contents as well.

Important

See the Microsoft privacy assurance for enterprise solutions in this article: [Privacy & Data Management Overview](/en-us/compliance/assurance/assurance-privacy).