# Privacy and Publishing Checklist

This repository publishes reusable workflow assets, not company-specific intelligence.

## Safe-to-publish assets in this package

- Company-neutral extraction Prompt with blank account-list placeholders.
- Empty 23-column Excel template.
- Empty, self-contained multilingual HTML dashboard.
- Generic documentation and setup examples.

## Do not publish

- Original news Word/PDF files.
- Populated Excel master databases.
- Company-specific account/customer allowlists.
- Populated HTML dashboards containing non-public business information.
- Internal source lists, comments, email excerpts, credentials, API keys, or access tokens.
- Any data that your employer or client has not authorized for public release.

## Before every GitHub upload

1. Review the files being committed.
2. Confirm the account allowlist contains placeholders only.
3. Confirm the Excel template contains headers only and no business rows.
4. Confirm the HTML has no company branding and no populated records.
5. Check the commit list before pressing **Commit changes**.

`.gitignore` reduces accidental uploads when using Git locally, but it does not automatically filter files selected in GitHub's browser upload interface. Manually check the upload selection and ensure `input_news/` and `output/` contain only their README placeholders. Do not put confidential files in the upload selection. If confidential information is accidentally committed to a public repository, deleting the file in a later commit does not remove it from Git history; take the repository private immediately and follow your organization's incident process.


## GitHub Pages warning

A published GitHub Pages site is publicly available on the internet in the usual Pages configuration, even when the source repository is private on plans that permit private-repository Pages. Publish only the empty demonstration dashboard from this project. Never point Pages at a folder containing populated company-specific data.
