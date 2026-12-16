# Document Workspace

A Windows desktop app that turns Indonesian tax and bookkeeping documents into Excel recaps and MYOB import files. It reads Coretax PDFs and Excel exports straight from your own folders, and keeps all data on your computer.

Current version: **v1.8.0**

![BPPU documents](screenshots/documents.png)

## What it does

- Point a module at a folder and the app scans and indexes every file in it. Rescan picks up new files.
- Tax modules: Faktur Pajak, Nota Retur, BPPU, BP21, and BPA1 from Coretax.
- Bookkeeping modules: General Journal, FP Keluaran and FP Masukan lists, and the Sales & Purchase Journal.
- Filter documents by tax period, status, and tags.
- Open a document to read it in a structured view: parties, NPWP, line items, and totals.
- Search transactions across all Coretax modules by NPWP, party name, or document number.
- Recap to Excel, export MYOB import files, and rename files in bulk.
- Manage several companies from one profile, and switch between them in the sidebar.

![Faktur Pajak detail](screenshots/document-detail.png)

## Preview before you export

Every action opens in a dialog that shows the result before any file is written. Each row is marked success, warning, or failed, and the downloaded file always matches the preview. MYOB files are checked for dates, amounts, account codes, and duplicate invoice numbers at this step.

![Recap preview](screenshots/action-preview.png)

## Coretax search

![Coretax search](screenshots/coretax.png)

## Changelog

Notes for each version are on the [Releases](https://github.com/sieryo/document-workspace-releases/releases) page.
