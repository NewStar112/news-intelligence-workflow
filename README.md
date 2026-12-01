# News Intelligence Workflow / 新闻情报工作流

**A reusable, company-neutral AI Agent workflow for batch news extraction, Excel database generation, and multilingual HTML sharing.**

**一套可复用、可配置的 AI Agent 新闻处理工作流：批量读取 Word/PDF 新闻，按统一规则提取投资与扩产事件，整理为 Excel 主数据库，并将选定新闻导入支持四种语言的独立 HTML Dashboard。**

> **No coding required for everyday use. / 日常使用无需编程。**  
> You only need an Agent that can read the project files, access the news documents, and create or edit Excel workbooks.  
> 你只需要一个能够读取项目文件、访问新闻文档并创建或编辑 Excel 的 Agent。

---

## 1. Dashboard Preview / Dashboard 页面预览

The images below are screenshots rendered from this project's actual `index.html`, using five sample records selected from the Excel database. They preserve the original dashboard layout and show the four supported interface languages.

以下图片由项目实际的 `index.html` 页面渲染生成，使用 Excel 主库中选取的五条新闻案例，保留原有 Dashboard 布局，分别展示四种界面语言。

<table>
  <tr>
    <td align="center" width="50%">
      <strong>English / 英文</strong><br>
      <img src="docs/images/dashboard-preview-en.png" alt="English dashboard preview" width="100%">
    </td>
    <td align="center" width="50%">
      <strong>简体中文 / Simplified Chinese</strong><br>
      <img src="docs/images/dashboard-preview-zh.png" alt="Chinese dashboard preview" width="100%">
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>日本語 / Japanese</strong><br>
      <img src="docs/images/dashboard-preview-ja.png" alt="Japanese dashboard preview" width="100%">
    </td>
    <td align="center" width="50%">
      <strong>한국어 / Korean</strong><br>
      <img src="docs/images/dashboard-preview-ko.png" alt="Korean dashboard preview" width="100%">
    </td>
  </tr>
</table>

**Important / 注意：** The repository's `index.html` is intentionally an empty demonstration dashboard. The sample records appear in the preview images only; they are not embedded in the public HTML file. Before publishing the repository, confirm that the example records shown in the images are approved for public display.

仓库中的 `index.html` 特意保留为空白演示版。案例新闻只出现在预览图片中，没有写入公开 HTML 文件。公开仓库前，请确认图片中的案例新闻允许对外展示。

---

## 2. What This Project Does / 项目功能

This repository provides reusable prompts, an Excel template, and a standalone multilingual dashboard. It is designed to let different AI Agents follow the same news-processing workflow without depending on one specific Agent platform.

本项目提供可复用的 Prompt、Excel 模板和独立运行的多语言 Dashboard，让不同平台的 AI Agent 都能遵循同一套新闻处理流程，而不依赖某一个特定 Agent 平台。

### Core capabilities / 核心能力

| Capability / 能力 | Description / 说明 |
|---|---|
| Folder-based batch processing / 文件夹批量处理 | Process `.docx` and text-based `.pdf` news files from a user-specified folder. / 批量处理用户指定文件夹中的 Word 和可提取文本的 PDF 新闻。 |
| Document-level extraction / 逐篇新闻提取 | Apply the complete extraction prompt separately to each document. / 对每份新闻独立执行完整提取 Prompt。 |
| Configurable target watchlist / 可配置目标公司白名单 | Track any number of user-selected companies, in one list or optional user-defined groups. / 可自行选择任意数量的目标公司，可使用一份总名单或自定义分组。 |
| 23-column Excel master / 23 字段 Excel 主库 | Store each qualifying event as one row in a consistent schema. / 每条符合条件的事件独立占据一行，统一保存为 23 列结构。 |
| Cross-document deduplication / 跨文件去重 | Check new events against other source documents and the existing master workbook. / 对不同新闻来源及已有主库进行重复事件检查。 |
| Four-language translation / 四语翻译 | Translate selected event fields into Simplified Chinese, Japanese, and Korean while retaining English source fields. / 保留英文原始字段，并将指定事件字段翻译为简体中文、日文和韩文。 |
| Standalone HTML sharing / 独立 HTML 分享 | Import selected Excel rows and save a self-contained HTML file that can be opened offline. / 将 Excel 中选定的新闻导入 HTML，保存为可离线打开的独立文件。 |

### End-to-end workflow / 完整工作流

```mermaid
flowchart TD
    A["News folder / 新闻文件夹<br/>DOCX + text-based PDF"] --> B["Agent reads workflow files<br/>Agent 读取项目规则"]
    B --> C["Apply extraction prompt to each document<br/>逐篇执行新闻提取 Prompt"]
    C --> D["Validate 23 fields and translations<br/>校验 23 字段及翻译"]
    D --> E["Cross-document deduplication<br/>跨文件去重"]
    E --> F["Excel master database<br/>Excel 主数据库"]
    F --> G["Select rows for sharing<br/>选择需要分享的新闻"]
    G --> H["Import into index.html<br/>导入 HTML Dashboard"]
    H --> I["Save standalone multilingual HTML<br/>保存四语独立 HTML"]
```

---

## 3. No-Code Quick Start / 零代码快速开始

You do not need to write code, install a database, or deploy a website to use the core workflow.

使用核心新闻处理流程，不需要编写代码、安装数据库或部署网站。

### Step 1 — Download the project / 第一步：下载项目

Download the repository as a ZIP file and extract it, or provide the public repository URL to an Agent that can read GitHub files.

将 GitHub 仓库下载为 ZIP 并解压；如果你的 Agent 能读取 GitHub 文件，也可以直接提供仓库地址。

**Repository / 项目地址：**  
https://github.com/NewStar112/news-intelligence-workflow

If the Agent cannot access GitHub, upload the project ZIP or the required project files to the Agent.

如果 Agent 无法访问 GitHub，请将项目 ZIP 或所需项目文件上传给 Agent。

### Step 2 — Prepare the news folder / 第二步：准备新闻文件夹

Put the news documents you want to process into one local folder. The workflow supports:

将需要处理的新闻稿件放入同一个本地文件夹。当前工作流支持：

- Microsoft Word `.docx`
- Text-based PDF `.pdf`

Example / 示例：

```text
News/
├── 20261201.docx
├── 20261202.docx
├── 20261203.pdf
└── 20261204.docx
```

Scanned PDFs, screenshots, and image-only documents are not OCR-processed. Use PDFs with selectable, extractable text.

扫描版 PDF、截图及纯图片文档不会进行 OCR。请使用可以选中文字、提取文本的 PDF。

### Step 3 — Configure your target companies and news focus / 第三步：配置目标公司白名单与新闻关注范围

The workflow uses a **user-defined target company/account watchlist**. There is no fixed number of companies and no mandatory two-list structure. You may provide one consolidated list, or create multiple groups using categories that make sense for your own research.

本工作流使用**用户自定义的目标公司/账户白名单**。公司数量不限，也不要求固定为两份名单。你可以只提供一份总名单，也可以按照自己的研究需要设置多个分组。

You can customize three things:

你可以自行设定三个方面：

- **Target companies / accounts** — the companies or accounts whose news you want to follow. / **目标公司/账户**——你希望持续跟踪新闻的公司或客户。
- **Optional groups / categories** — your own business units, industries, product lines, regions, or research themes. Groups are optional; one flat list is enough. / **可选分组/分类**——可以按业务板块、行业、产品线、地区或研究主题分组；分组不是必需的，一份总名单即可。
- **News focus** — the events you want to include or exclude, such as Capex, new factories, facility expansion, M&A, strategic investment, technology partnerships, or supply-chain changes. / **新闻关注范围**——自行定义希望提取或排除的事件，例如资本支出、新建工厂、设施扩建、并购、战略投资、技术合作或供应链变化。

For local configuration, copy `config/account_allowlist.example.md` and rename the copy to `config/account_allowlist.local.md`. Fill in your target companies and, if useful, your own category groups and news focus.

如需使用本地配置，请复制 `config/account_allowlist.example.md`，将副本命名为 `config/account_allowlist.local.md`，填写目标公司名单，并根据需要补充自定义分类和新闻关注范围。

If no local configuration file exists, the Agent should ask which companies/accounts you want to track. It may also ask about optional categories or news topics if these have not been specified. It must **not** require separate Semi and Device lists.

如果没有本地配置文件，Agent 应询问你希望跟踪哪些公司/账户；如果尚未说明，也可以询问是否需要自定义分类或新闻主题，但**不得强制要求提供 Semi 和 Device 两份名单**。

If no category is specified, the workflow uses `General` in the `sbu_lv2` field. If no news focus is specified, it uses the project's default Capex & Expansion scope. A custom focus can replace or refine that default when it remains compatible with the 23-column template.

如果没有设置分类，工作流会在 `sbu_lv2` 字段中使用 `General`；如果没有指定新闻关注范围，则默认使用本项目的资本支出与扩建新闻范围。自定义关注范围可以在与现有 23 列模板兼容的前提下替换或细化默认范围。

**Scope note / 范围说明：** The current 23-column Excel template is designed primarily for Capex & Expansion intelligence. If you want to track fundamentally different news types, such as earnings-only or product-launch-only news, the Excel fields and HTML dashboard may need to be adapted first.

**范围说明：** 当前 23 列 Excel 模板主要面向资本支出与扩建情报。如果你希望处理完全不同类型的新闻，例如纯财报或纯产品发布，需要先相应调整 Excel 字段和 HTML Dashboard。

### Step 4 — Copy a prompt to your Agent / 第四步：复制 Prompt 给 Agent

Copy one of the ready-to-use prompts below. The Chinese version is intended for Chinese-speaking users; the English version is provided for other users.

复制下面任意一段完整 Prompt 发给 Agent。中文版供中文使用者使用，英文版供其他使用者使用。

<details>
<summary><strong>中文版：复制给 Agent 的 Prompt</strong></summary>

```text
你现在是我的新闻情报处理助手。请使用以下开源项目作为工作流：

项目地址：
https://github.com/NewStar112/news-intelligence-workflow

我不具备编程基础。请直接按照项目中已有的文件和规则完成任务，不要让我编写代码，也不要擅自简化或修改原有新闻提取规则。

一、读取项目文件

请先完整读取以下文件：
1. AGENT_WORKFLOW.md
2. prompts/02_batch_folder_workflow.md
3. prompts/01_news_extraction_prompt.md
4. templates/news_database_template.xlsx
5. config/account_allowlist.example.md

必须严格遵循完整的新闻提取 Prompt，不得自行简化新闻筛选、事件拆分、公司白名单、来源判断、金额换算、翻译及 23 字段输出规则。

如果无法读取项目文件，请明确告诉我，并指导我上传项目 ZIP 或相关文件。不要假装已经读取。

二、确认新闻文件夹

请询问我需要处理的新闻文件夹路径。

如果你无法直接访问我的本地文件夹，请告诉我如何上传新闻文件。不要声称已经读取无法访问的文件夹。

处理文件夹中的全部 .docx 和可提取文本的 .pdf 文件，包括子文件夹中的文件。跳过临时文件、隐藏文件和不支持的格式。

三、确认我的目标公司白名单与新闻关注范围

请检查是否存在我的本地配置文件：
config/account_allowlist.local.md

如果存在，请读取其中的目标公司/账户名单、自定义分组、新闻关注范围和排除范围。

如果不存在，请先询问我希望跟踪哪些公司或账户。公司数量不限，可以是一份总名单，也可以按我自己的业务、行业、产品或研究主题分组；不要求固定为 Semi 和 Device 两份名单。

如我尚未说明，再询问是否需要自定义分类，以及希望提取或排除哪些新闻主题。不要替我推断或编造公司名单及研究重点。

至少确认一份目标公司/账户名单后才能开始正式提取。若没有设置分类，sbu_lv2 使用 General；若没有指定新闻关注范围，则使用项目默认的 Capex & Expansion 范围。

私人白名单和研究偏好只能用于本次处理，不得写入公开仓库或覆盖公开 Prompt 中的占位符。

四、确认 Excel 主库

如果我提供了现有 Excel 主库，请先检查其字段是否与项目的 23 列结构完全一致。更新前先创建备份，只追加新记录，不删除或覆盖已有记录。

如果我没有提供现有主库，请使用：
templates/news_database_template.xlsx

创建一份工作副本，默认保存为：
output/news_database.xlsx

不要修改原始模板或原始新闻文件。

五、批量处理新闻

对每一份新闻文件，分别完整执行：
prompts/01_news_extraction_prompt.md

要求：
1. 按文件名稳定排序，逐篇独立处理。
2. 完整读取可访问的机器可读正文及文本表格，不得只读取第一页或部分内容。
3. 不得混用不同文件中的日期、金额、地点、网址或其他事实。
4. 每条符合条件的独立事件占据 Excel 一行。
5. 严格保留原定 23 个字段及顺序。
6. 先完成英文原始字段，再生成中文、日文、韩文翻译。
7. 对所有新记录进行跨文件去重，并与已有 Excel 主库比对。
8. 不得把图片、截图、扫描页中的内容当作已读取事实，不进行 OCR。
9. 无法完整读取的文件必须列入异常报告，不得假装处理成功。

六、校验并保存 Excel

写入前检查：
- 每行是否恰好有 23 个字段；
- account 是否属于已配置白名单；
- sbu_lv2 分类是否正确；
- 必填字段及九个翻译字段是否完整；
- 金额、汇率和换算结果是否一致；
- source1 是否为准确的原始文件名（不含扩展名）；
- 是否存在重复事件或需要人工核查的数据。

完成后保存 Excel，并确认文件确实生成。若当前环境不能创建或编辑 .xlsx，请提供相同 23 列的 UTF-8 CSV，并明确说明这是替代格式。

七、完成后汇报

请汇报：
1. 找到的新闻文件总数；
2. 成功处理的 DOCX/PDF 数量；
3. 提取的事件行数；
4. 去重数量；
5. 新增记录数量；
6. 无法读取或跳过的文件及原因；
7. 需要人工核查的异常；
8. Excel 的实际保存路径。

八、可选：HTML 分享

只有在我明确提出分享需求时，才指导我：
1. 在 Excel 中选择表头和需要分享的新闻行，复制完整 23 列；
2. 打开项目根目录的 index.html；
3. 使用 Import CSV rows 导入复制内容；
4. 检查导入结果；
5. 点击 Save updated HTML，保存新的自包含 HTML 文件。

不得自动将包含真实业务数据的 Excel 或 HTML 上传到公开 GitHub。

现在请先检查项目文件，确认是否能够读取，然后只向我询问新闻文件夹的位置。每次只询问当前最需要的信息。
```

</details>

<details>
<summary><strong>English: Copy-and-paste prompt for your Agent</strong></summary>

```text
You are my news intelligence processing assistant. Use the following public project as the workflow reference:

Repository:
https://github.com/NewStar112/news-intelligence-workflow

I am a non-technical user. Follow the existing project files and rules directly. Do not ask me to write code, and do not simplify or modify the original extraction rules.

1. Read the project files

Read these files in full:
- AGENT_WORKFLOW.md
- prompts/02_batch_folder_workflow.md
- prompts/01_news_extraction_prompt.md
- templates/news_database_template.xlsx
- config/account_allowlist.example.md

Follow the complete extraction prompt, including event selection, event separation, account allowlists, source assessment, currency conversion, translations, and the exact 23-column output schema.

If you cannot access the repository files, tell me clearly and explain how to upload the project ZIP or the required files. Never claim to have read files you could not access.

2. Ask for the input folder

Ask me for the local folder containing the news documents.

If you cannot access my local folder directly, explain how I can upload the documents. Do not claim to have read an inaccessible folder.

Process all .docx and text-based .pdf files in the folder, including subfolders. Skip temporary files, hidden files, and unsupported formats.

3. Confirm my target companies and news focus

Check whether my local configuration file exists:
config/account_allowlist.local.md

If it exists, read the target company/account watchlist, optional user-defined groups, news topics to include, and exclusions.

If it does not exist, ask which companies or accounts I want to track. There is no fixed number of companies and no required two-list structure. I may provide one consolidated list or multiple groups based on my own business units, industries, products, regions, or research themes.

If I have not specified them, ask whether I want custom category labels and which news topics or event types I want to include or exclude. Do not infer or invent my target companies or research focus.

At least one target company/account list must be confirmed before extraction. If no category is configured, use `General` in `sbu_lv2`. If no news focus is specified, use the project's default Capex & Expansion scope.

Use private watchlists and research preferences only for this task. Never write them into the public repository or replace the placeholders in the public prompt.

4. Confirm the Excel master workbook

If I provide an existing Excel master workbook, verify that its schema exactly matches the project's 23 columns. Create a backup before updating it. Append new records only; do not delete or overwrite existing records.

If I do not provide an existing master workbook, create a working copy of:
templates/news_database_template.xlsx

Save it by default as:
output/news_database.xlsx

Never modify the original template or source news documents.

5. Process the news documents in batches

Apply the complete file:
prompts/01_news_extraction_prompt.md

separately to every news document.

Requirements:
- Process files in stable alphabetical order.
- Read the complete accessible machine-readable text and text-based tables, not just the first page or a partial extract.
- Never mix dates, amounts, locations, URLs, or facts between documents.
- Write one row per distinct qualifying event.
- Preserve the exact 23-column schema and column order.
- Finalize the English source fields before producing Chinese, Japanese, and Korean translations.
- Deduplicate across documents and against the existing Excel master.
- Do not treat images, screenshots, or scanned pages as readable facts. Do not perform OCR.
- Report files that cannot be fully read. Never claim successful processing for inaccessible files.

6. Validate and save the Excel workbook

Before writing, validate:
- Exactly 23 fields per row;
- Each account is on the configured allowlist;
- Correct sbu_lv2 classification;
- Required fields and all nine translation fields are present;
- Capex, exchange rate, and converted amount are consistent;
- source1 exactly matches the source filename without its extension;
- Duplicate events and records requiring human review are identified.

Save the Excel workbook and verify that the file was actually created. If the current environment cannot create or edit .xlsx files, provide a UTF-8 CSV with the same 23 columns and clearly label it as a fallback.

7. Provide a completion report

Report:
- Total supported files found;
- DOCX/PDF files successfully processed;
- Number of extracted event rows;
- Number of duplicates removed;
- Number of new rows appended;
- Unreadable or skipped files and reasons;
- Records requiring human review;
- Actual output path of the Excel workbook.

8. Optional: HTML sharing

Only when I explicitly request sharing, guide me to:
- Select the header and the required news rows in Excel, including all 23 columns;
- Open the project's root index.html;
- Import the copied content using Import CSV rows;
- Review the imported records;
- Click Save updated HTML to download a new self-contained HTML file.

Never automatically upload populated business data or sharing HTML to a public GitHub repository.

Start by checking whether you can read the project files. Confirm access, then ask me only for the input folder. Ask one question at a time.
```

</details>

### Step 5 — Receive the Excel master / 第五步：获得 Excel 主数据库

The Agent should process each document separately, validate the extracted rows, deduplicate events, and append new records to the master workbook.

Agent 应逐篇处理新闻、校验提取结果、进行事件去重，并将新增记录追加到主数据库。

If this is the first run, the default output is `output/news_database.xlsx`, created from the blank template. If you already have a master workbook, provide it to the Agent and ask it to back up the workbook before appending records.

如果是首次运行，默认使用空白模板创建 `output/news_database.xlsx`。如果你已经有主数据库，请将其提供给 Agent，并要求它在追加记录前先备份。

### Step 6 — Share selected news in HTML / 第六步：通过 HTML 分享选定新闻

1. Open the project's `index.html` in a browser. / 使用浏览器打开项目的 `index.html`。
2. In Excel, select the header row and the news rows you want to share. Include all 23 columns. / 在 Excel 中选择表头及需要分享的新闻行，必须包含全部 23 列。
3. Copy the selected cells. / 复制选中的单元格。
4. In the dashboard, choose **Import CSV rows**, paste the copied content, and choose **Import & append**. / 在 Dashboard 中选择 **Import CSV rows**，粘贴内容，再选择 **Import & append**。
5. Review the imported records and click **Save updated HTML**. / 检查导入记录，点击 **Save updated HTML**。
6. Share the downloaded HTML file through an approved channel. / 通过合适的渠道分享下载后的 HTML 文件。

The saved HTML embeds the selected records and can be opened offline. It is a static sharing/export file, not a live multi-user database.

保存后的 HTML 会将所选新闻嵌入文件本身，可以离线打开。它是静态分享/导出文件，不是多人实时同步数据库。

---

## 4. Excel Master Schema / Excel 主数据库字段

The master workbook uses exactly 23 columns. Do not rename or reorder them.

主数据库固定使用以下 23 个字段，不得擅自改名或调整顺序。

| # | Field / 字段 | Description / 说明 |
|---:|---|---|
| 1 | `sbu_lv2` | User-defined business, industry, or research category; use `General` if none is configured. / 用户自定义的业务、行业或研究分类；未设置时使用 `General`。 |
| 2 | `account` | Canonical account name from the approved allowlist. / 白名单中的标准公司名称。 |
| 3 | `country` | Country of the project or investment. / 项目或投资所在国家。 |
| 4 | `site` | City, province/state, industrial park, or region. / 城市、省州、工业园区或地区。 |
| 5 | `expansion` | Factual description of the investment or expansion event. / 投资或扩建事件的客观描述。 |
| 6 | `capex` | Investment amount in the original currency and unit. / 原始币种及单位下的投资金额。 |
| 7 | `capex_meur` | Investment amount converted to million EUR, or `N/A`. / 换算为百万欧元的金额，或 `N/A`。 |
| 8 | `rate` | Exchange rate used for conversion. / 金额换算使用的汇率。 |
| 9 | `timeline` | Announcement, construction, start, or target timing. / 公告、开工、建设或目标时间。 |
| 10 | `news_publish_date` | Publication date of the supporting article. / 新闻发布日期。 |
| 11 | `announce_source` | `Official` or `Non-official`. / 来源性质：官方或非官方。 |
| 12 | `source1` | Exact source filename without its extension. / 原始新闻文件名，不含扩展名。 |
| 13 | `source2` | Original source URL, or `N/A`. / 原始来源网址，或 `N/A`。 |
| 14 | `comment` | Factual event summary. / 事件客观摘要。 |
| 15–17 | `timeline_zh`, `expansion_zh`, `comment_zh` | Simplified Chinese translations. / 简体中文翻译。 |
| 18–20 | `timeline_ja`, `expansion_ja`, `comment_ja` | Japanese translations. / 日文翻译。 |
| 21–23 | `timeline_ko`, `expansion_ko`, `comment_ko` | Korean translations. / 韩文翻译。 |

For detailed definitions, see [`docs/FIELD_DICTIONARY.md`](docs/FIELD_DICTIONARY.md).

字段详细定义请参阅 [`docs/FIELD_DICTIONARY.md`](docs/FIELD_DICTIONARY.md)。

---

## 5. Repository Contents / 项目文件结构

```text
news-intelligence-workflow/
├── README.md
├── AGENT_WORKFLOW.md
├── index.html
├── .gitignore
├── config/
│   └── account_allowlist.example.md
├── prompts/
│   ├── 01_news_extraction_prompt.md
│   └── 02_batch_folder_workflow.md
├── templates/
│   └── news_database_template.xlsx
├── docs/
│   ├── USAGE.md
│   ├── FIELD_DICTIONARY.md
│   ├── PRIVACY.md
│   └── images/
│       ├── dashboard-preview-en.png
│       ├── dashboard-preview-zh.png
│       ├── dashboard-preview-ja.png
│       └── dashboard-preview-ko.png
├── input_news/
│   └── README.md
└── output/
    └── README.md
```

| File / 文件 | Purpose / 用途 |
|---|---|
| `AGENT_WORKFLOW.md` | Main operating instructions for an Agent. / Agent 的总执行说明。 |
| `prompts/01_news_extraction_prompt.md` | Complete document-level news extraction rules. / 单篇新闻完整提取规则。 |
| `prompts/02_batch_folder_workflow.md` | Folder processing, validation, deduplication, and Excel writing. / 文件夹批处理、校验、去重和 Excel 写入规则。 |
| `templates/news_database_template.xlsx` | Blank 23-column Excel master template. / 23 字段空白 Excel 模板。 |
| `config/account_allowlist.example.md` | Example account-list configuration. / 公司白名单配置示例。 |
| `index.html` | Empty, self-contained, four-language dashboard. / 空白数据版四语独立 Dashboard。 |
| `docs/USAGE.md` | Additional usage instructions. / 补充使用说明。 |
| `docs/FIELD_DICTIONARY.md` | Field definitions. / 字段解释。 |
| `docs/PRIVACY.md` | Privacy and publishing guidance. / 隐私与公开发布注意事项。 |
| `docs/images/` | Four dashboard preview screenshots. / 四张 Dashboard 预览图。 |

---

## 6. Requirements and Limitations / 使用条件与能力边界

- **Local file access / 本地文件访问：** The Agent must be able to access the specified folder. If it cannot, upload the files manually or use an environment that supports local file access.  
  Agent 必须具备访问指定文件夹的能力。如果不支持，请手动上传文件，或使用支持本地文件访问的环境。

- **Excel editing / Excel 编辑：** The Agent must be able to create or edit `.xlsx` files. If not, the workflow allows a clearly labelled UTF-8 CSV fallback.  
  Agent 必须能够创建或编辑 `.xlsx` 文件。如果不支持，可以按工作流输出明确标注的 UTF-8 CSV 替代文件。

- **PDF handling / PDF 处理：** Only extractable text-based PDFs are supported. Scanned or image-only PDFs are not OCR-processed.  
  仅支持可提取文本的 PDF，不对扫描版或纯图片 PDF 进行 OCR。

- **GitHub access / GitHub 访问：** GitHub hosts and distributes the project files. It does not automatically install the workflow into every Agent or grant access to a user's computer.  
  GitHub 负责托管和分发项目文件，不会自动将工作流安装到所有 Agent，也不会自动授予 Agent 访问用户电脑的权限。

- **Excel and HTML roles / Excel 与 HTML 的用途：** Excel is the local master database. The HTML dashboard is a static sharing/export file, not a live synchronized database.  
  Excel 是本地新闻主数据库；HTML Dashboard 是静态分享/导出文件，不是实时同步数据库。

- **Agent differences / Agent 能力差异：** Different Agent platforms have different file-access and spreadsheet-editing capabilities. The user may need to upload files or grant the required access.  
  不同 Agent 平台的文件访问和表格编辑能力不同，使用者可能需要上传文件或授予相应权限。

---

## 7. Privacy and Safe Publishing / 隐私与安全发布

This repository is intended to publish reusable workflow assets, not private business intelligence.

本仓库用于公开可复用的工作流资产，不用于公开私人商业情报。

**Do not commit the following to a public repository:**

**以下内容不得提交到公开仓库：**

- Original Word/PDF news documents. / 原始 Word/PDF 新闻文件。
- Populated Excel master databases. / 已填充真实新闻的 Excel 主库。
- Private company, customer, or account allowlists. / 私人公司、客户或账户白名单。
- Populated HTML dashboards containing non-public business information. / 含有非公开业务信息的 HTML 页面。
- Internal source lists, confidential comments, credentials, API keys, or access tokens. / 内部来源清单、保密备注、账号凭据、API Key 或访问令牌。
- Any information that your employer or client has not authorized for public release. / 雇主或客户未授权公开的任何信息。

The `.gitignore` file helps reduce accidental uploads when using Git locally, but it does not automatically filter files selected in GitHub's browser upload interface. Always review the upload list manually.

使用 Git 本地操作时，`.gitignore` 可以降低误上传风险，但 GitHub 网页上传不会自动根据它过滤文件。请务必手动检查上传清单。

If confidential information is accidentally committed, deleting the file in a later commit does not erase it from Git history. Make the repository private immediately and follow your organization's incident-response process.

如果不慎提交了保密信息，之后删除文件并不会自动清除 Git 历史记录。应立即将仓库改为 Private，并遵循所在组织的信息安全事件处理流程。

For more details, see [`docs/PRIVACY.md`](docs/PRIVACY.md).

更多注意事项请参阅 [`docs/PRIVACY.md`](docs/PRIVACY.md)。

---

## 8. License / 开源许可

No open-source license is included at this stage. Public visibility does not automatically grant permission to reuse, modify, or redistribute the project. Select a license only after confirming that you have the right to publish and license all included materials.

目前项目尚未附带开源许可证。仓库公开不代表其他人自动获得复制、修改或再分发的授权。请先确认自己拥有公开及授权项目内容的权利，再选择合适的许可证。
