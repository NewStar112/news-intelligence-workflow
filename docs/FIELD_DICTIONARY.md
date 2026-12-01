# Field Dictionary / 字段字典

The Excel master database and HTML import dialog use the same exact 23-column schema. Do not rename or reorder columns.

| # | Field | Description |
|---:|---|---|
| 1 | `sbu_lv2` | User-defined business, industry, or research category. Use `General` if no category is configured. |
| 2 | `account` | One canonical company/account name from the configured allowlist. |
| 3 | `country` | Country where the investment/project is located. |
| 4 | `site` | City, province/state, industrial park, or region explicitly stated. |
| 5 | `expansion` | Concise factual description of the investment or expansion. |
| 6 | `capex` | Amount in the original currency and unit. |
| 7 | `capex_meur` | Amount converted to million EUR; number/range only, or `N/A`. |
| 8 | `rate` | FX rate used for conversion, including `approx.` when applicable. |
| 9 | `timeline` | Announcement, start, construction, completion, or target timing. |
| 10 | `news_publish_date` | Publication date of the supporting news article. |
| 11 | `announce_source` | `Official` or `Non-official`. |
| 12 | `source1` | Exact source document filename without extension. |
| 13 | `source2` | Original source URL explicitly present in the article, otherwise `N/A`. |
| 14 | `comment` | Factual 2–4 sentence event summary. |
| 15 | `timeline_zh` | Simplified Chinese translation of `timeline`. |
| 16 | `expansion_zh` | Simplified Chinese translation of `expansion`. |
| 17 | `comment_zh` | Simplified Chinese translation of `comment`. |
| 18 | `timeline_ja` | Japanese translation of `timeline`. |
| 19 | `expansion_ja` | Japanese translation of `expansion`. |
| 20 | `comment_ja` | Japanese translation of `comment`. |
| 21 | `timeline_ko` | Korean translation of `timeline`. |
| 22 | `expansion_ko` | Korean translation of `expansion`. |
| 23 | `comment_ko` | Korean translation of `comment`. |

## Data conventions

- Use `Undisclosed` when a required fact is not stated.
- Use `N/A` when a conversion or source URL is unavailable under the extraction rules.
- Do not infer a location from company headquarters.
- Do not mix facts from different articles or events.
- Finalize English source fields before translating the nine localized fields.
