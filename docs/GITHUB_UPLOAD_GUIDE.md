# GitHub Beginner Guide / GitHub 上传教程

本项目可以完全通过 GitHub 网页上传，不需要先学习 Git 命令。

## A. 下载并解压项目

1. 下载项目 ZIP。
2. 在电脑上解压。
3. 得到 `news-intelligence-workflow` 文件夹。
4. 不要把真实新闻文件、实际主库或私有白名单放进准备上传的文件中。

**上传的是解压后的文件夹内容，不是只上传 ZIP 压缩包。**

## B. 创建 GitHub 仓库

1. 登录 https://github.com/ 。
2. 点击右上角 `+`，选择 `New repository`。
3. Repository name 填写 `news-intelligence-workflow`。
4. Description 可填写：`A company-neutral AI agent workflow for batch news extraction, Excel database generation, and multilingual HTML sharing.`
5. 希望所有人访问则选择 **Public**；公司政策不允许公开则选择 **Private**。
6. 建议不要勾选自动创建 README、.gitignore 或 License，因为项目包中已经包含这些文件。
7. 点击 `Create repository`。

## C. 上传文件

1. 在新仓库页面点击 `Add file` → `Upload files`。
2. 打开解压后的 `news-intelligence-workflow` 文件夹。
3. 上传前逐一检查：`input_news/` 和 `output/` 中只能有项目自带的 README 占位说明；`config/` 中只能有 `account_allowlist.example.md`，不能有你填写过的本地白名单或真实新闻文件。**通过网页拖拽上传时，不要依赖 `.gitignore` 自动排除文件**；请手动确认上传清单。
4. 选择其余项目文件和子文件夹，拖入 GitHub 上传区域。
5. 检查是否能看到 `README.md`、`AGENT_WORKFLOW.md`、`prompts/`、`templates/`、`docs/` 和 `index.html`。
6. 在页面底部填写提交说明，例如 `Initial release of company-neutral news workflow`。
7. 点击 `Commit changes`。

上传完成后，仓库首页会自动显示 README 项目介绍。

## D. 开启 HTML 在线预览（可选）

如果仓库为 Public，且账户/仓库设置支持 GitHub Pages：

1. 打开仓库 `Settings`。
2. 左侧选择 `Pages`。
3. 在 `Build and deployment` 中选择 `Deploy from a branch`。
4. Branch 选择 `main`，目录选择 `/(root)`。
5. 点击 `Save`。
6. 等待部署完成，GitHub Pages 会显示网站地址。由于根目录有 `index.html`，该地址打开后就是四语 Dashboard 预览。注意：Pages 网站通常会公开到互联网，即使源仓库是 Private（具体取决于套餐/组织设置），因此只能发布空白演示版，不能发布含真实业务数据的 HTML。

不想开启 Pages，也可以在仓库文件列表中打开 `index.html`，或下载到本地用浏览器打开。

## E. 后续更新

以后修改 Prompt、Excel 模板或 HTML：

1. 打开仓库对应文件。
2. 点击铅笔图标编辑，或通过 `Add file` → `Upload files` 上传新版本。
3. 提交 `Commit changes`。GitHub 会保留修改记录。

## 重要说明

- Public 仓库意味着任何人都可以查看和下载其中的文件。
- GitHub 只是文件托管和版本管理，不会自动把工作流安装到其他人的 Agent。
- 其他人需要下载项目，或让具备 GitHub 读取能力的 Agent 访问仓库；Agent 还必须具备本地文件读取和 Excel 写入能力。
- 请先遵守公司数据与信息安全要求。
- 本项目暂不附带开源许可证。若希望他人正式复用、修改和再分发，需要先选择 License，并确认你有权公开这些工作流资产。

官方说明： [GitHub Pages 发布来源配置](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)；[通过网页上传文件](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)。
