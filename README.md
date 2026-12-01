# News Intelligence Workflow

**A reusable, company-neutral AI Agent workflow for batch news extraction, Excel database generation, and multilingual HTML sharing.**

一个可复用的新闻情报工作流：让具备本地文件访问能力的 AI Agent 批量处理 Word/PDF 新闻，按统一 Prompt 提取事件，汇总为 Excel 主库，并将选定新闻导入支持中、英、日、韩四语切换的独立 HTML Dashboard。


## 项目工作流（中文）

1. 将 Word（`.docx`）和可提取文本的 PDF 新闻稿放进本地文件夹。
2. Agent 读取 `prompts/02_batch_folder_workflow.md`，再对每份新闻单独执行 `prompts/01_news_extraction_prompt.md`。
3. 按原有筛选逻辑提取事件，校验 23 个字段及中英日韩翻译，并进行跨文件去重。
4. 将结果追加到 Excel 主库，不覆盖原始新闻或已有记录。
5. 在 Excel 中挑选需要分享的新闻，复制表头及 23 列数据，导入 `index.html`。
6. 保存新的自包含 HTML 文件，通过浏览器离线查看或分享。

## Dashboard 预览


<table>
  <tr>
    <td align="center" width="50%">
      <strong>English</strong><br>
      <img src="docs/images/dashboard-preview-en.png" width="100%">
    </td>
    <td align="center" width="50%">
      <strong>简体中文</strong><br>
      <img src="docs/images/dashboard-preview-zh.png" width="100%">
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>日本語</strong><br>
      <img src="docs/images/dashboard-preview-ja.png" width="100%">
    </td>
    <td align="center" width="50%">
      <strong>한국어</strong><br>
      <img src="docs/images/dashboard-preview-ko.png" width="100%">
    </td>
  </tr>
</table>


## What it does

```mermaid
flowchart TD
    A[News folder: DOCX / text-based PDF] --> B[Agent reads batch workflow]
    B --> C[Apply extraction prompt to each file]
    C --> D[Validate 23 fields and translations]
    D --> E[Cross-file deduplication]
    E --> F[Excel master database]
    F --> G[Select rows to share]
    G --> H[Import into standalone HTML]
    H --> I[Save and share multilingual dashboard]
```

### Core features

- **Folder-based batch processing** — process `.docx` and text-based `.pdf` files in a user-specified folder.
- **Reusable extraction rules** — event selection, account allowlist, event separation, deduplication, source assessment, capex conversion, and quality checks.
- **23-column Excel schema** — one consistent master database structure.
- **Four-language sharing dashboard** — English, Simplified Chinese, Japanese, and Korean.
- **Self-contained HTML** — imported data is embedded in the saved HTML file; no server or database is required to open it.
- **Company-neutral by design** — account allowlists are placeholders and must be configured by each user.

## Repository contents

| Path | Purpose |
|---|---|
| `AGENT_WORKFLOW.md` | Instructions for an Agent operating this repository |
| `prompts/01_news_extraction_prompt.md` | Full document-level extraction prompt |
| `prompts/02_batch_folder_workflow.md` | Folder orchestration, Excel writing, validation, and cross-file deduplication |
| `templates/news_database_template.xlsx` | Blank 23-column Excel template and field guide |
| `index.html` | Empty, self-contained multilingual Dashboard preview |
| `config/account_allowlist.example.md` | Example configuration; copy locally and fill in your own lists |
| `docs/USAGE.md` | End-to-end usage instructions |
| `docs/FIELD_DICTIONARY.md` | 23-field dictionary |
| `docs/PRIVACY.md` | Privacy and publishing checklist |
| `docs/GITHUB_UPLOAD_GUIDE.md` | Beginner-friendly GitHub upload instructions |
| `input_news/` | Local input folder placeholder |
| `output/` | Local output folder placeholder |

## Quick start

1. Download or clone this repository.
2. Copy `config/account_allowlist.example.md` to `config/account_allowlist.local.md` and fill in your own Semi / Device account allowlists.
3. Put `.docx` and text-based `.pdf` news documents in a local folder.
4. Ask your Agent to follow `AGENT_WORKFLOW.md` and `prompts/02_batch_folder_workflow.md`, and provide the input folder, private allowlist, and master workbook paths.
5. The Agent applies `prompts/01_news_extraction_prompt.md` to each document and appends validated, deduplicated rows to the Excel master.
6. Select the news rows to share in Excel, including the header and all 23 columns.
7. Open `index.html`, import the copied rows, and click **Save updated HTML**.

See [`docs/USAGE.md`](docs/USAGE.md) for the complete guide.

## Example instruction for your Agent

> Follow this repository's `AGENT_WORKFLOW.md`, `prompts/02_batch_folder_workflow.md`, and `prompts/01_news_extraction_prompt.md`. Process all `.docx` and `.pdf` files in `[INPUT_FOLDER]`, use my private allowlist at `[LOCAL_ALLOWLIST_FILE]`, and append validated, deduplicated events to `[MASTER_WORKBOOK]`. Report unreadable files, duplicates, validation issues, and the exact output path.

## Important requirements and limitations

- Your Agent must be able to read the specified local folder and parse Word/PDF content.
- Your Agent must be able to create or edit `.xlsx` files. If it cannot, the batch instructions require a clearly labelled CSV fallback.
- Scanned PDFs and image-only content are not OCR-processed. Use text-based PDFs.
- GitHub hosts the workflow files; it does **not** automatically install the workflow into every Agent or grant Agents access to local folders.
- The Excel file is a local master database. The HTML dashboard is a standalone sharing/export file, not a live multi-user database.
- The public repository contains only a blank Excel template and an empty Dashboard. Do not publish populated business data.

## Privacy

Never commit original news documents, populated databases, private account lists, or populated sharing HTML files to a public repository. Review [`docs/PRIVACY.md`](docs/PRIVACY.md) before publishing.

## GitHub upload

New to GitHub? Follow [`docs/GITHUB_UPLOAD_GUIDE.md`](docs/GITHUB_UPLOAD_GUIDE.md). You can upload the extracted project folder through the GitHub website; command-line Git is not required.

## License

No license is included yet. Before granting others formal rights to reuse, modify, or redistribute this project, choose a license and confirm that you have permission to publish the included materials.
