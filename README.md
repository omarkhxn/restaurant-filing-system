# Restaurant filing management system (Dec 2026)

Freelance project for Pepe's Piri Piri Bayswater (A&A Partners Ltd), London.

This describes how I made the system. It holds no data, no code and no links, because the system holds the restaurant's private documents. The director can give a reference on request.

## The problem

The director's inbox held about 1,000 emails of invoices, bills and statements. There was no clear record of what had arrived, what was paid or what was due for renewal.

## What I did

1. **Sorted the backlog.** I went through about 1,000 emails, removed exact copies and gave each document a clear name: supplier, date and document type.
2. **Agreed the folders with the director.** Invoices, bills, orders and receipts, bank and payouts, contracts and leases, certificates and insurance, head office, tax and accountant, and shop fit-out. Money documents are filed by year and month. Staff papers go in a separate private folder, in line with GDPR.
3. **Built the system with Claude AI.** It runs on the restaurant's own Google account (Gmail, Google Drive, Google Sheets and Apps Script), so it costs £0 a month.
4. **Tested it on real documents.** Before handover I ran it on 186 real documents, and it filed 0 in the wrong place.
5. **Handed it over.** I wrote the setup and user guides for the director, and set it up on her Mac.

## How it works

- An Outlook rule forwards supplier emails with attachments to the restaurant's Gmail. The director can also upload a photo or scan.
- Every 10 minutes the system reads each new document: the supplier, the date and the total. It skips duplicate copies.
- It suggests a name, a folder and a month. Nothing is filed until the director clicks Accept in a simple web page called the Document Hub.
- A Google Sheet keeps a register of every document.
- The director gets renewal reminders before a licence, certificate or contract is due, and a short summary email every Monday.
- At the end of each month she can make an accountant pack in one click. Staff papers never go into it.

## Skills used

Claude AI, Google Apps Script, Google Sheets, Google Drive, Gmail, data cleaning, GDPR.
