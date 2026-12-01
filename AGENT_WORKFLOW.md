# AGENT_WORKFLOW.md

This repository contains a reusable news-extraction workflow. When the user asks you to process a folder of news documents:

1. Read `prompts/02_batch_folder_workflow.md`.
2. Read and apply the complete `prompts/01_news_extraction_prompt.md` separately to every supported document.
3. Use the user's own target company/account allowlist and optional category groups or news-focus settings. A single flat list is sufficient; there is no required Semi/Device split. The public example file is only a template, not a real allowlist.
4. Use `templates/news_database_template.xlsx` as the schema reference. The master database has exactly 23 columns in the order defined by the extraction prompt.
5. Process `.docx` and text-based `.pdf` files. Do not OCR scanned or image-only content.
6. Append validated, unique event rows to the requested master workbook; preserve existing rows and back up before modifying.
7. Do not place source news files, populated databases, private allowlists, or populated sharing HTML files in this public repository.
8. Do not claim that a local folder was read or a workbook was written unless the current Agent environment actually had access and completed the operation.

Suggested user instruction:

> Follow `AGENT_WORKFLOW.md`, `prompts/02_batch_folder_workflow.md`, and `prompts/01_news_extraction_prompt.md`. Process every supported news document in `[INPUT_FOLDER_PATH]`, use my private target company/account watchlist and optional news-focus settings at `[ALLOWLIST_PATH]`, and append the extracted events to `[MASTER_WORKBOOK_PATH]`. Report skipped files, duplicates, validation issues, and the exact output path.
