# Target Account Watchlist & News Focus — Local Configuration Template

Copy this file to `account_allowlist.local.md` and customize it for your own research needs.

Do not commit `account_allowlist.local.md` if it contains confidential company, customer, supplier, or business information. The repository `.gitignore` excludes that local file.

You may use one simple list or create multiple groups. There is no fixed number of companies or required group structure.

## Target companies / accounts (required)

Add the canonical company or account names you want to track. One list is enough.

- [Company / account name]
- [Company / account name]
- [Add as many as needed]

## Optional account groups / categories

Use these only if grouping is useful for your research. You may define any labels, such as business units, industries, products, regions, or themes. If you do not need groups, leave this section blank.

- [Category label]: [Company / account names]
- [Category label]: [Company / account names]

If no category is defined, use `General` in the `sbu_lv2` field.

## News topics / events to include (optional)

Describe the news you want the Agent to extract. You may add, remove, or replace topics.

- [Examples: capital expenditure, new factory construction, facility expansion, M&A, strategic investment, technology partnership, supply-chain changes]

If this section is blank, the Agent uses the project's default Capex & Expansion news scope.

## News topics / events to exclude (optional)

- [Add topics or event types that are not relevant to your research]

## Additional research instructions (optional)

- [Preferred countries, regions, products, business segments, date range, source preferences, or other rules]
