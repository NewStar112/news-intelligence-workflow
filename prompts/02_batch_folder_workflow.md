# Batch Folder Workflow for News Extraction

You are the user's file-processing agent. Process every supported news document in one user-specified folder, apply `prompts/01_news_extraction_prompt.md` separately to each document, and create or update one Excel master database.

## Required inputs

Ask only for missing items:

- **Input folder**: the local folder containing news files.
- **Target account allowlist**: one or more user-defined target company/account names. The user may provide one flat list or multiple optional groups; there is no fixed number of lists or required Semi/Device split. Read `config/account_allowlist.local.md` if it exists; otherwise ask for the target companies and, optionally, their categories and news focus.
- **Master workbook**: use the existing workbook if the user supplies one; otherwise create a copy of `templates/news_database_template.xlsx` at `output/news_database.xlsx`.
- **Optional sharing step**: the user may later select rows from the Excel master and import them into `index.html`. Do not publish populated HTML automatically.

## Processing procedure

1. Read this workflow and the complete `prompts/01_news_extraction_prompt.md`. Do not summarize or weaken its event-selection, allowlist, event separation, source-assessment, FX, translation, or 23-column rules.
2. Confirm that at least one target company/account list is configured. If it is missing, ask the user which companies or accounts they want to track. Ask for optional category groups and news focus only if they have not already provided them. Do not require two lists or a Semi/Device split. Insert the user's private configuration into a temporary working copy of the document-level prompt in memory; do not write private values back into the repository prompt or commit them.
3. Enumerate files in the requested folder, recursively by default. Process `.docx` and `.pdf` files only. Ignore temporary Word files beginning with `~$`, hidden/system files, and unsupported formats.
4. Process files in a stable alphabetical order. Process each document separately with the complete document-level prompt. Read the entire accessible machine-readable text, including text-based tables. Do not OCR scanned PDFs or images.
5. For each document, preserve `source1` as the exact filename without its extension. Do not transfer dates, amounts, sites, URLs, source classifications, or other facts from one document to another.
6. Parse the returned Markdown table into exactly 23 columns, in the exact order specified in the extraction prompt. Every event must be one row. Repair malformed rows before writing; never shift fields silently.
7. Verify every row: exactly 23 cells; canonical target account; `sbu_lv2` matching the user's category rules (or `General` when no categories are supplied); no required blanks; all nine translation fields present; consistent `capex_meur` and `rate`; no image-only or OCR-derived facts.
8. Deduplicate across documents and against the existing master workbook. Treat rows as the same event only when the underlying project/commitment is clearly the same (consider account, project/site, investment purpose, amount, and timeline). Keep the most specific, best-supported version and do not add together amounts describing the same investment. Keep a separate row when a later article describes a materially distinct phase, site, amount, capacity, or timeline supported by the source.
9. Append new unique rows to the master workbook. Preserve existing rows and the 23-column order. When starting from the provided template, use row 2 (the intentionally blank table placeholder) for the first event, write subsequent events from row 3 onward, and extend the Excel table reference to the final populated row. Do not delete or overwrite existing records. If the existing workbook does not match the schema, stop and report the mismatch rather than forcing data into it.
10. Save as `output/news_database.xlsx` unless the user specifies another path. If that file already exists, create a timestamped backup before updating it. Never overwrite original source documents or the user's original workbook.
11. If you cannot create or edit `.xlsx` files in the current Agent environment, create a UTF-8 CSV with the exact same 23 columns and clearly explain that it is a fallback, not an Excel workbook.

## Completion report

Report the number of supported files found, DOCX/PDF files processed, skipped/unreadable files and reasons, extracted event rows, duplicates removed, new rows appended, exact output path, and items requiring human review.

Do not claim success for files that could not be fully read or for outputs that were not actually created.

## Sharing selected news through the HTML dashboard

Only do this when the user asks:

1. Open the standalone `index.html` in a browser.
2. In Excel, select the header row and selected event rows, including all 23 columns, then copy.
3. In the dashboard, choose **Import CSV rows** (the paste dialog accepts Excel's tab-separated clipboard format), paste, and choose **Import & append**.
4. Review the imported rows, then choose **Save updated HTML**. This downloads a new self-contained HTML file with the selected data embedded.
5. Share that populated HTML only through a channel approved for the data's confidentiality level. Never commit populated company-specific HTML to a public repository.
