# 使用说明

## 1. 准备环境

下载并解压本项目。将待处理新闻放入本地文件夹，可包含 `.docx` 和可提取文本的 `.pdf` 文件。

首次使用时：

1. 复制 `config/account_allowlist.example.md`。
2. 将副本命名为 `config/account_allowlist.local.md`。
3. 填写自己希望跟踪的目标公司名单；可以是一份总名单，也可以按自定义业务、行业、产品、地区或研究主题分组，公司数量和分组数量均不限。还可以填写希望提取或排除的新闻主题；如不填写，默认采用项目的 Capex & Expansion 新闻范围。
4. 不要将本地白名单提交到公开 GitHub 仓库。

## 2. 让 Agent 批量处理文件夹

Agent 需要具备读取本机文件夹、解析 Word/PDF、读取 Markdown Prompt，以及创建/编辑 `.xlsx` 的能力。

向 Agent 发送：

> 请按照项目根目录的 `AGENT_WORKFLOW.md`、`prompts/02_batch_folder_workflow.md` 和 `prompts/01_news_extraction_prompt.md` 执行。处理文件夹 `[填写本地文件夹路径]` 中所有 `.docx` 和 `.pdf` 新闻，使用我的本地目标公司白名单及可选新闻关注配置 `[填写 account_allowlist.local.md 路径]`，将提取结果追加到 `[填写主库 Excel 路径]`。请逐篇处理、跨文件去重、校验 23 个字段，并汇报无法读取的文件和异常记录。

Agent 应按单篇 Prompt 处理每份新闻，再汇总到 Excel 主库。不要把原始新闻文件或实际业务主库上传到公开仓库。

## 3. Excel 主库

首次使用时，以 `templates/news_database_template.xlsx` 为模板，另存为 `output/news_database.xlsx`。

主数据表为 `News_Database`，字段严格按照 23 列排列。`Field_Guide` 工作表解释了每个字段。更新前备份已有主库，不应覆盖原始新闻文件。

## 4. 将选中的新闻分享至 HTML

1. 用浏览器打开项目根目录的 `index.html`。
2. 在 Excel 中选中表头和需要分享的新闻行，必须包含全部 23 列。
3. 复制后，在 HTML 右上角选择语言（English / 中文 / 日本語 / 한국어）。
4. 点击 **Import CSV rows**，将 Excel 内容粘贴到弹窗中。
5. 点击 **Import & append**，检查导入结果。
6. 点击 **Save updated HTML**，浏览器会下载一个新的自包含 HTML 文件。

新 HTML 会把导入的数据嵌入文件本身，可以离线打开，不需要服务器或数据库。保存操作会下载新文件，不会自动覆盖原始 `index.html`。

## 5. 能力边界

- GitHub 负责存放和分发 Prompt、模板及空白 Dashboard，不会自动读取你电脑上的文件夹。
- Agent 必须有本地文件夹访问权限；如果没有，需要手动上传文件或使用支持本地文件访问的 Agent 环境。
- 扫描版 PDF / 图片中的文字不会自动 OCR；请使用可提取文本的 PDF。
- 当前 Excel 是本地文件主库；HTML 是导出式分享页面，不是多人实时同步数据库。
