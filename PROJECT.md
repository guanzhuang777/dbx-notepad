# 项目信息：Notepad-- for DBX

## 定位

在 DBX 桌面工作台中打开、编辑本地文本文件的插件，是 [yuwenGueen/dbx-code-editor](https://github.com/yuwenGueen/dbx-code-editor)（Apache-2.0）的二次开发分支。当前提供多标签编辑、语法高亮、拖拽 / 粘贴打开文件、悬浮查找替换、Markdown 预览、会话恢复，以及保存前的外部修改检测。

## 结构

- `frontend/`：TypeScript、Vite、CodeMirror 6 的工作台界面。
- `backend/`：Go Sidecar（`module github.com/guanzhuang777/dbx-notepad`），通过 DBX JSON-RPC 桥接读取和保存用户选定的本地文件。
- `manifest.json`：插件身份（`io.dbx.notepad`，publisher `guanzhuang777`）、工作台、Sidecar 与权限声明。
- `assets/`：插件图标。
- `ui/`：构建输出；由 `npm run build` 生成，不提交。
- `dist/`：未签名 `.dbxp` 及元数据；由插件 CLI 生成，不提交。

## Sidecar 与子进程

Sidecar 只为已打开的文件或项目目录建立访问范围；项目搜索跳过符号链接。保存请求携带原始文件修订值，发现外部修改时拒绝覆盖，写入同目录临时文件后替换。

Sidecar 会启动以下子进程：

- `git status --porcelain` 等只读 Git 命令：打开工作区与保存后刷新标签页修改标记；请求差异视图时读取 `git diff`。
- 系统文件对话框：macOS 通过 `/usr/bin/osascript`，Windows 通过 PowerShell，Linux 通过 `zenity` 或 `kdialog`；重复的选择请求会被忽略。
- 开发模式（`dev/start`）下的 `npm` / `go` 命令：仅用于开发宿主构建与本地预览，界面不暴露。

不执行网络请求，不监听端口。

## 数据存放

草稿、最近路径、会话与编辑器偏好存放在用户配置目录的 `io.dbx.notepad/drafts/`；项目文件仍保存在用户选定的原路径。界面另外使用 `host.storage` 保存少量插件状态。

## 当前边界

- 现有文件上限 32 MiB；临时草稿上限 1 MiB。
- 编码自动识别有歧义时，需要用户手动选择编码重新打开。
- 终端、问题面板只有预留布局；侧栏不提供 Git 面板；语言服务器、格式化、重命名与删除文件尚未实现。
- Windows 与 Linux 的选择器与完整桌面体验仍需在对应系统上验收。

## 验证与发布

提交前运行 `npm run check`、`npm run build`，在 `backend/` 中运行 `go test ./...`，并用 `npm run plugin:package` 构建候选包。`manifest.json` 的 ID 与版本必须与 Go Sidecar 元数据一致。发布时推送版本 tag 并创建 GitHub Release，`plugin-release.yml` 会在五个平台干净构建并上传未签名 `.dbxp`、`.artifact.json` 与 `release-candidates.json`，由 DBX Store 审核、签名并纳入目录。
