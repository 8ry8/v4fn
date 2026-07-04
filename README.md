# v4fn
⚖️ V4 Legal AI Naming Dashboard  A standardized metadata generation tool optimized for Legal Document Analysis, Provenance Tracking, and AI Ingestion (like Google NotebookLM).  This repository hosts a 100% client-side, zero-server Single Page Application (SPA) designed to enforce a strict 9-part file nomenclature protocol.
⚖️ 
V4 Legal AI Naming Dashboard

A standardized metadata generation tool optimized for Legal Document Analysis, Provenance Tracking, and AI Ingestion (like Google NotebookLM).

This repository hosts a 100% client-side, zero-server Single Page Application (SPA) designed to enforce a strict 9-part file nomenclature protocol. By standardizing file names before ingestion, Large Language Models (LLMs) can accurately parse document types, chronological relevance, case associations, and privilege limits directly from the metadata.

🧩 The 9-Part Nomenclature Protocol

This dashboard enforces the following period-delimited structure to ensure perfect computational sorting and context-rich AI citations:

[YYYY.MM.DD].[CASE].[TYPE].[TITLE].[VER].[PRIV].[ORIGIN].[AUTHOR].[ID]

Formula Breakdown:

Date (YYYY.MM.DD): ISO 8601 format to force mathematical chronological sorting across all operating systems.

Case (CamelCase): The legal matter, client, or entity.

Type: 4-6 letter structural format code (e.g., TRAN for Transcript, PBILL for Personal Bill, BACKPW for Backup Passwords).

Title (CamelCase): Human-readable subject matter without spaces.

Version: Draft status or finality (v01, FIN, EXE).

Privilege: Legal confidentiality shield (PUBL, CONF, PRIV, SECR).

Origin: Source alignment or provenance (CLNT, OPPS, FIRM, COUR, 3RDP).

Author: First Initial + Last Name of the creator/witness.

ID (FILEXXXXXX): Absolute 6-digit identifier tracking back to the master index.

✨ Key Features

Absolute Data Privacy: The dashboard operates entirely within the browser's local memory. No typed text, client names, or generated metadata are ever transmitted to a server.

Persistent Local Logging: Utilizes HTML5 localStorage to automatically save your generated index log. You can close your browser or restart your machine without losing your session data.

One-Click Export: Instantly download your master index as a .csv file. The export script is injected with a UTF-8 BOM, ensuring Microsoft Excel, Google Sheets, and Apple Numbers read the data without formatting errors.

AI-Ready Copying: One-click copy-to-clipboard functionality for rapid file renaming.

🚀 Usage Instructions

Open the [Live GitHub Pages URL].

Enter the document parameters in the left-hand column.

Review the generated "AI Output String" in the right-hand column.

Click the output box to copy the formatted string and paste it as your new filename.

Click "Append to Log" to save the entry to your Local Index Log and automatically increment your FILEXXXXXX ID.

When finished with a batch, click "Export" to download the ledger as a .csv file for your master records.

🛠️ Technology Stack

HTML5: Semantic, single-file structure.

Tailwind CSS: Utility-first CSS framework (loaded via CDN) for a responsive, modern glassmorphism UI.

Vanilla JavaScript: Zero-dependency logic for string generation, localStorage manipulation, and CSV blob creation.

Lucide Icons: Clean, consistent iconography.

Disclaimer: This tool is a localized metadata formatter. Always ensure sensitive documents are properly redacted prior to uploading them to cloud-based AI environments.
