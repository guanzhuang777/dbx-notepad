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

Sidecar 只为已打开的文件或项目目录建立访问范围；项目搜索跳过符号链接。保存请求携带原始文件修订值，发现外部修改时拒绝覆盖，写入同目录临时文件后替换。拖入文件的写回另有一条独立约束：`drop/sources` 会把刚查到的候选路径连同大小、修改时间登记为白名单，`file/save` 只接受白名单内的路径；首次保存用大小与修改时间校验，之后用文件修订值校验。

Sidecar 会启动以下子进程：

- `git status --porcelain`、`git diff` 等只读 Git 命令：打开工作区与保存后刷新标签页修改标记；请求差异视图时读取差异。
- `git add` / `git reset` / `git commit` / `git fetch` / `git pull` / `git push` / `git switch` 等写操作：由 `git/action` RPC 触发，Sidecar 保留完整实现（含网络操作），但本版本界面没有挂载 Git 面板，正常使用不会调用。
- `/usr/bin/xcode-select -p`（macOS）：解析 Git 可执行文件路径时调用。
- Finder 选中项查询 `/usr/bin/osascript -e 'tell application "Finder" …'`（仅 macOS）：文件拖入后执行一次，取回原始磁盘路径，使保存能写回原文件；依赖系统「自动化 → 访达」授权，未授权或匹配不到时静默回退。
- 系统文件对话框：macOS 通过 `/usr/bin/osascript`，Windows 通过 PowerShell，Linux 通过 `zenity` 或 `kdialog`；重复的选择请求会被忽略。
- 开发模式（`dev/start`）下的 `npm` / `go` 命令：仅用于开发宿主构建与本地预览，界面不暴露。

Sidecar 自身不主动联网；仅当界面调用 `git/action` 的 fetch/pull/push/sync 时才走网络。不监听端口。

## 数据存放

草稿、最近路径、会话与编辑器偏好存放在用户配置目录的 `io.dbx.notepad/drafts/`；项目文件仍保存在用户选定的原路径。界面另外使用 `host.storage` 保存少量插件状态。

## 当前边界

- 现有文件上限 32 MiB；临时草稿上限 1 MiB。
- 编码自动识别有歧义时，需要用户手动选择编码重新打开。
- 终端、问题面板只有预留布局；侧栏不提供 Git 面板；语言服务器、格式化、重命名与删除文件尚未实现。
- Windows 与 Linux 的选择器与完整桌面体验仍需在对应系统上验收。

## 验证与发布

提交前运行 `npm run check`、`npm run build`，在 `backend/` 中运行 `go test ./...`，并用 `npm run plugin:package` 构建候选包。`manifest.json` 的 ID 与版本必须与 Go Sidecar 元数据一致。发布时推送版本 tag 并创建 GitHub Release，`plugin-release.yml` 会在五个平台干净构建并上传未签名 `.dbxp`、`.artifact.json` 与 `release-candidates.json`，由 DBX Store 审核、签名并纳入目录。
