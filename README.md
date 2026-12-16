# Notepad-- for DBX

在 DBX 桌面工作台中打开、编辑本地文本文件的插件。界面基于 CodeMirror 6，提供多标签编辑、语法高亮、拖拽 / 粘贴打开文件、悬浮查找替换和中文界面。

本项目是 [yuwenGueen/dbx-code-editor](https://github.com/yuwenGueen/dbx-code-editor)（Apache-2.0）的二次开发分支（fork），在其基础上调整了界面、打开文件方式与交互细节。原始版权与许可见 [LICENSE](LICENSE)。

发布工作流在版本 tag 上干净构建 macOS Intel / Apple Silicon、Windows x64、Linux x64 / ARM64 五种桌面包，并把产物、摘要与 `release-candidates.json` 上传到对应的 GitHub Release。

## 功能

- **打开文件**：拖拽文件到窗口、在 Finder / 资源管理器中复制文件后按 `⌘V` / `Ctrl+V`、粘贴一行文件路径，或使用系统文件对话框。
- 多标签编辑、切换与关闭；可创建临时文件，临时文件保存在本机，下次打开插件时恢复。
- 按文件名和内容自动选择语言模式，也可手动指定；支持 Markdown 侧边预览。
- 悬浮式查找替换窗口：可拖动、透明度可调、「全部」列举匹配结果并可点击跳转。
- 另存为、矩形（列）选择、撤销重做、多光标、折叠、自动换行、字体与字号调整、明暗主题、中英文界面。
- 从「文件 → 导入 Word 为 Markdown」导入 `.docx`，在本机转换为 Markdown 草稿。
- 重新打开上次会话的文件、光标及滚动位置；保存前检测磁盘外部修改，避免无提示覆盖。
- 自动识别 UTF-8、带 BOM 的 UTF-8、UTF-16 及部分旧编码；可手动用 GB18030、Big5、Shift-JIS、EUC-KR、Windows-1252 等编码重新打开。

单个现有文件最多 **32 MiB**，解码后的文本最多 **64 MiB**；单个临时文件草稿最多 **1 MiB**。项目文件名索引最多 12,000 个文件，项目文本搜索最多返回 500 条匹配。符号链接不会在项目树内继续遍历。侧栏不提供 Git 面板，语言服务器与代码格式化尚未实现；底部的「终端」和「问题」面板是布局预留，不能执行 shell 命令。

## 常用快捷键

| 功能 | macOS | Windows / Linux |
| --- | --- | --- |
| 文件名查找 / 命令面板 | `⌘P` / `⌘⇧P`（或 `F1`） | `Ctrl+P` / `Ctrl+Shift+P`（或 `F1`） |
| 打开文件 / 保存 / 另存为 | `⌘O` / `⌘S` / `⌘⇧S` | `Ctrl+O` / `Ctrl+S` / `Ctrl+Shift+S` |
| 新建临时文件 / 关闭当前标签 | `⌘N` / `⌘W` | `Ctrl+N` / `Ctrl+W`（或 `Ctrl+F4`） |
| 文件内查找 / 替换 / 项目搜索 | `⌘F` / `⌘H` / `⌘⇧F` | `Ctrl+F` / `Ctrl+H` / `Ctrl+Shift+F` |
| 切换标签 / 显示项目面板 | `⌃Tab` / `⌘B` | `Ctrl+Tab` / `Ctrl+B` |
| 转到行 / 选择当前行 | `⌃G` / `⌘L` | `Ctrl+G` / `Ctrl+L` |
| 注释当前行 / 块注释 | `⌘/` / `⇧⌥A` | `Ctrl+/` / `Shift+Alt+A` |
| 移动当前行 / 复制当前行 | `⌥↑/↓` / `⇧⌥↑/↓` | `Alt+↑/↓` / `Shift+Alt+↑/↓` |
| 删除当前行 / 插入一行 | `⌘⇧K` / `⌘Enter`、`⌘⇧Enter` | `Ctrl+Shift+K` / `Ctrl+Enter`、`Ctrl+Shift+Enter` |
| 选择下一个相同内容 / 全部相同内容 | `⌘D` / `⌘⇧L` | `Ctrl+D` / `Ctrl+Shift+L` |
| 在上方或下方添加光标 | `⌘⌥↑/↓` | `Ctrl+Alt+↑/↓` |
| 折叠 / 展开当前代码块 | `⌘⌥[` / `⌘⌥]` | `Ctrl+Shift+[` / `Ctrl+Shift+]` |
| 切换底部面板 / 选择语言模式 | `⌘J` / `⌘K M` | `Ctrl+J` / `Ctrl+K M` |
| 增大、减小、重置编辑器字号 | `⌘⌥+`、`⌘⌥-`、`⌘⌥0` | `Ctrl+Alt++`、`Ctrl+Alt+-`、`Ctrl+Alt+0` |
| 自动换行 | `⌥Z` | `Alt+Z` |

行编辑、多光标和折叠快捷键需要先让编辑区获得焦点。浏览器或 DBX 宿主可能优先处理新建窗口、关闭窗口等系统级快捷键。

## 数据与权限

打开的项目文件仍在其原来的本地路径，保存时写回原文件。Go Sidecar 以当前用户身份运行，只允许访问用户打开的文件或文件夹范围，并在写入前检查文件修订值。插件不连接外部服务，也不读取 DBX 数据库连接或凭据。

- `host.storage`：保存少量插件状态（最近路径、字体与主题偏好、查找窗口位置与透明度等）。
- `host.ai`：保留自上游的「AI 生成提交说明」代码路径；本版界面未暴露该入口，正常使用不会发起 AI 请求。

临时文件草稿存放在系统用户配置目录下的 `io.dbx.notepad/drafts/`，例如 macOS 上是 `~/Library/Application Support/io.dbx.notepad/drafts/`。

## 原生 Sidecar 行为

插件自带 Go Sidecar（`bin/dbx-plugin-notepad`），仅通过 stdio JSONL 与宿主通信，不监听端口。它会在以下情况启动子进程：

| 子进程 | 触发条件 | 说明 |
| --- | --- | --- |
| `git status --porcelain`、`git -C <dir> diff` | 打开工作区、保存文件后刷新状态；请求文件差异视图时 | 只读命令，用于标签页修改标记与差异视图 |
| `git add` / `git reset` / `git commit` / `git fetch` / `git pull` / `git push` / `git switch` 等 | 仅当界面调用 `git/action` 时执行 | Sidecar 保留完整的 Git 动作处理（暂存、提交、创建或切换分支、fetch/pull/push/sync）；本版本界面没有挂载 Git 面板，正常使用不会触发，但该能力仍在包内，其中 fetch/pull/push 会访问网络 |
| `/usr/bin/xcode-select -p`（macOS） | 解析 Git 可执行文件路径时 | 用于定位 Command Line Tools 提供的 `git` |
| Finder 选中项查询：`/usr/bin/osascript -e 'tell application "Finder" …'`（仅 macOS） | 文件被拖入编辑器后立即执行一次 | 取回拖入文件的原始磁盘路径，使 `⌘S` 能写回原文件；需要一次性的系统「自动化 → 访达」授权，未授权、非 Finder 拖拽或取不到时静默回退为「保存到项目根目录 / 上次使用的文件夹」 |
| `/usr/bin/osascript`（macOS）、`powershell`（Windows）、`zenity` / `kdialog`（Linux） | 用户点击「打开文件 / 打开文件夹」时 | 弹出系统文件选择对话框；重复请求会被忽略 |
| `npm` / `go` 命令 | 仅开发模式（`dev/start` RPC，界面不暴露） | 在开发宿主中构建并启动本地预览，用于插件调试 |

Sidecar 自身不主动联网：只有界面调用 `git/action` 的 `fetch` / `pull` / `push` / `sync` 时才会走网络（本版本界面未挂载 Git 面板，正常使用不会触发）。

写入范围仅限三处：项目根目录内用户保存的文件、用户拖入文件的原始路径（只接受 `drop/sources` 刚登记且大小与修改时间未变的那个文件）、以及配置目录下的草稿。

## 本地开发与打包

需要 Node.js 22+ 和 Go 1.22+：

```bash
npm ci
npm run check
npm run build
npm run plugin:dev
```

开发宿主会打印 `http://127.0.0.1:5190/` 一类的本地地址。请打开该地址；直接打开 `frontend/index.html` 无法连接 DBX Host Bridge 或 Go Sidecar。

在 `backend/` 运行 `go test ./...` 验证后端。构建当前平台的未签名安装包：

```bash
npm run plugin:package
```

输出位于 `dist/`，不提交到 Git。未签名包只能在 DBX 插件中心启用「允许未签名的开发包」后用于本地测试；正式商店包由 DBX Store 审核并签名。发布方式见 [DBX 插件开发文档](https://dbxio.com/en/docs/plugin-development) 与 [DBX Store 投稿指南](https://github.com/t8y2/dbx-store/blob/main/CONTRIBUTING.md)。

发布时先推送版本 tag，再在 GitHub 上创建该 tag 的 Release；`.github/workflows/plugin-release.yml` 会在 Release 发布后于五个平台干净构建未签名包并上传。

每次准备发布用户可见的更新时，在 `frontend/src/release-notes.json` 最前面增加中英文条目，并同步 `manifest.json`、`package.json`、`package-lock.json` 和 `backend/main.go` 的版本号。运行 `npm run notes:sync` 生成商店文案和 [更新日志](CHANGELOG.md)；`npm run check` 会检查这些内容是否一致。

## 许可

Apache-2.0。基于 [yuwenGueen/dbx-code-editor](https://github.com/yuwenGueen/dbx-code-editor) 二次开发。
