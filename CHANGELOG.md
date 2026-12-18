# 更新日志 / Changelog

## v0.10.7 · 2026-12-18

### 中文

- 修复首次拖入文件后按保存却在当前目录生成副本、没有写回原文件的问题：保存前会重新识别拖放来源，并在 macOS 上通过 Spotlight 按文件名和原始大小唯一反查；存在多个同名同大小候选时不自动覆盖。
- 修复连续输入时左下角保存状态频繁闪烁的问题：相同状态不再重复写入页面，快速草稿保存不再闪现“正在保存”，只有较慢的保存才显示进行中状态。
- 关闭未保存文件标签时新增“保存并关闭”：保存成功后才关闭标签；取消保存或另存为失败时保留标签和已编辑内容。
- 项目面板默认收起；展开后作为固定侧栏推动编辑区收窄，不再覆盖编辑器内容，并适配不同窗口宽度。
- 移除冗余的底部面板开关，界面布局更聚焦于文档编辑。
- 状态栏显示当前文件完整路径，空间不足时省略前部目录并保留文件名。
- 关闭文件标签时同步清理上一个文件的“已保存”提示，避免提示条残留。

### English

- Fixed a bug where saving a file dropped into the plugin for the first time created a copy in the current folder instead of writing back to the original file: the drop source is recovered before save, and macOS Spotlight is used to find a unique match by file name and original size; ambiguous same-name/same-size candidates are never overwritten automatically.
- Fixed the save status flickering while typing: unchanged status text is no longer rewritten, fast draft saves no longer flash the saving state, and the in-progress indicator appears only for slower saves.
- Added Save and Close to the unsaved-file confirmation: the tab closes only after a successful save, while canceling or a failed Save As keeps the tab and edited content.
- The project panel now starts collapsed; opening it reserves layout space and narrows the editor instead of covering content, with responsive widths for smaller windows.
- Removed the redundant bottom-panel toggle to keep the interface focused on document editing.
- The status bar now shows the current file's full path, truncating leading directories while preserving the file name when space is limited.
- Closing a file tab now clears the previous file's Saved notice so stale messages no longer remain.

## v0.10.6 · 2026-12-18

### 中文

- 修复数百万字的大文件拖入后按 ⌘S 提示「Plugin bridge request is too large」：写回原文件现在会自动拆成分块请求，再在本地 sidecar 合并并原子替换。
- 拖入文件保存到项目或另存为时，大内容也改为先创建文件、再分块写入，避免 workspace/create 单条请求超过插件桥接限制。
- 超过临时草稿容量的大文件不再发送完整 draft/save 快照，避免左下角误报「临时随笔保存失败」；状态栏会明确显示已跳过临时快照。
- 拖入文件写回改为临时文件落盘后原子重命名，保存中断时更不容易留下写坏的原文件。

### English

- Fixed "Plugin bridge request is too large" when pressing ⌘S on a dropped file with millions of characters: writing back to the original path is now split into chunk requests and atomically committed by the local sidecar.
- When a dropped large file is saved into a project or via Save As, the app now creates the file first and writes the content in chunks, so a single workspace/create request can no longer exceed the bridge limit.
- Large files beyond the temporary draft limit no longer send a full draft/save snapshot, preventing the misleading "Temporary note save failed" message; the status bar clearly shows that the temporary snapshot was skipped.
- Dropped-file writes now use a temporary file followed by an atomic rename, reducing the chance of leaving a corrupted original if saving is interrupted.

## v0.10.5 · 2026-12-16

### 中文

- 拖入文件的写回范围收紧：只允许写入刚由拖拽查询登记、且大小与修改时间未变的那一个文件，首次保存即校验，不再接受任意绝对路径。
- 拖入文件的原路径匹配改为「文件名 + 文件大小」双重比对，避免同名不同内容的文件被误写回。
- README 与 PROJECT 补充拖拽查询 Finder 选中项、Git 动作与网络访问、xcode-select 等子进程的如实说明。

### English

- Writing back a dropped file is now restricted to the single path registered by the drag query whose size and modification time are unchanged, validated from the very first save; arbitrary absolute paths are rejected.
- Matching a dropped file to its original path now compares both name and size, so a same-named but different file is never overwritten.
- README and PROJECT now document the Finder selection lookup, Git actions and network access, and the xcode-select subprocess truthfully.

## v0.10.4 · 2026-12-14

### 中文

- 拖拽或 ⌘V 粘贴打开的文件，在已打开项目时按 ⌘S 会直接写入项目根目录（同名文件自动追加序号），不再每次弹出另存为窗口。
- 保存成功后标签页会绑定到真实文件路径，之后 ⌘S 均为直接覆盖保存；⌘⇧S 仍可另存到其他位置。
- 只有 ⌘N 新建的临时文件按 ⌘S 才会弹出另存为；从文件树、最近文件、打开文件、拖拽或粘贴打开的文档一律直接保存。
- 未打开项目时拖入文件按 ⌘S，现在会自动存进上一次使用的文件夹（没有历史则存到「文稿/Notepad--」），全程不再弹出任何窗口。
- 拖拽/粘贴文件的重启恢复也保留「直接保存」标记，恢复后不会再退回另存为窗口。
- 拖入文件现在会尽量取回其磁盘原路径（macOS 通过 Finder 选中项反查），按 ⌘S 直接覆盖原文件，不再生成「xxx (2).txt」副本。

### English

- Dropped or pasted files now save directly into the project root on ⌘S (auto-numbered when the name exists) instead of opening Save As every time.
- After the first save the tab is bound to the real path, so later ⌘S overwrites in place; ⌘⇧S still allows saving elsewhere.
- Only brand-new ⌘N temporary files open Save As on ⌘S; files opened from the tree, recent files, Open File, drag-and-drop or paste always save in place.
- With no project open, ⌘S on a dropped file now saves silently into the most recently used folder (or Documents/Notepad--) — no dialogs at all.
- The direct-save flag survives a restart for dropped and pasted files, so restored tabs no longer fall back to Save As.
- Dropped files now recover their original disk path when possible (via the Finder selection on macOS), so ⌘S overwrites the original file instead of creating a "name (2).txt" copy.

## v0.10.3 · 2026-12-14

### 中文

- 右键菜单的「美化 JSON / 压缩 JSON」支持只处理选中片段：选中一段 JSON 后即可单独美化或压缩，其他内容保持不变。
- 在非 JSON 文件（如 Markdown、日志、纯文本）中选中合法 JSON 片段后，同样可以美化或压缩。
- 「格式化/美化文档」对 JSON 文件也改为按选中范围处理，未选中时仍美化整篇。
- 纯文本 / 临时文件中夹带的 JSON 片段现在会自动着色，美化后立刻可见语法高亮。
- 修复拖入 Windows 记事本保存的 UTF-16 编码 txt 时被误判为二进制文件、无法打开的问题（按 BOM 与 UTF-16 字节特征解码）。
- 欢迎页提示改为「拖放文件到这里打开，或按 ⌘V 粘贴」，与粘贴打开功能一致。

### English

- Beautify / Minify JSON in the context menu can now format just the selected snippet while leaving the rest untouched.
- Selecting a valid JSON fragment inside a non-JSON file (Markdown, logs, plain text) works too.
- Format / beautify document also respects the selection for JSON files, and still formats the whole document when nothing is selected.
- JSON blocks embedded in plain-text or temporary files are now syntax-highlighted, so beautified JSON is colored immediately.
- Fixed dropped UTF-16 .txt files (common from Windows Notepad) being misdetected as binary; BOM and UTF-16 byte patterns are now decoded correctly.
- The welcome hint now reads \"Drop files here or press Ctrl+V\" to match the paste-to-open feature.

## v0.10.2 · 2026-12-14

### 中文

- 插件标识调整为 io.dbx.notepad，发布者调整为 guanzhuang777，与 GitHub 账号一致。
- Go 模块路径改为 github.com/guanzhuang777/dbx-notepad，产物可在版本 tag 上干净重建。
- 文档补充 fork 归属与原生 Sidecar 子进程说明（Git 只读命令、系统文件对话框、开发模式命令）。
- 移除仓库中误提交的旧构建产物，草稿目录迁移到 io.dbx.notepad。
- 发布工作流支持推送版本 tag 时自动创建 Release，并在五个平台构建、上传未签名包与 release-candidates.json。

### English

- Plugin id is now io.dbx.notepad and publisher is guanzhuang777, matching the GitHub account.
- Go module path is now github.com/guanzhuang777/dbx-notepad so packages can be rebuilt cleanly from the version tag.
- Docs now state the fork attribution and the sidecar subprocesses (read-only git commands, system file dialogs, dev-mode commands).
- Removed a stale build artifact from the repository; drafts now live under io.dbx.notepad.
- The release workflow can now create the release from a pushed version tag and build/upload unsigned packages plus release-candidates.json on five platforms.

## v0.9.6 · 2026-12-11

### 中文

- 更新插件描述：拖拽或 Ctrl+V 打开文档，支持语法高亮，界面美化。

### English

- Updated the plugin description: open documents by drag & drop or Ctrl+V, with syntax highlighting and a polished UI.

## v0.9.5 · 2026-12-11

### 中文

- 修复欢迎页内容偏左上显示的问题，现改为在编辑区水平、垂直居中。
- 放大「拖放文件到这里打开」提示，更醒目。
- 支持用 ⌘V / Ctrl+V 打开文件：可直接粘贴在 Finder 中复制的文件，或粘贴文件路径文本。

### English

- Fixed the welcome page sitting in the top-left corner; it is now centered both horizontally and vertically.
- Enlarged the "Drop files here to open" hint for better visibility.
- Press ⌘V / Ctrl+V to open files: paste files copied in Finder, or paste a file path.

## v0.9.4 · 2026-12-11

### 中文

- 更换欢迎页文案：原「每一次的打开，都是为了更好」改为「打开即写，专注每一行」，文件选择页标题同步更新。

### English

- Updated the welcome copy to "Open, write, focus." and refreshed the file-picker heading.

## v0.9.3 · 2026-12-11

### 中文

- 安装或更新插件后不再自动弹出更新说明，界面打开即用；需要查看时仍可从命令面板手动打开。

### English

- Release notes no longer pop up automatically after installing or updating; open them manually from the command palette if needed.

## v0.9.2 · 2026-12-11

### 中文

- 移除「源代码管理」入口：左侧活动栏不再显示 Git 图标，状态栏不再显示 Git 状态按钮，侧栏不再挂载源代码管理面板。
- 移除「AI 编程」侧栏与活动栏入口，界面更专注于文本编辑。
- 标签页仍保留文件修改状态标记，保存后自动刷新文件树。

### English

- Removed Source Control: the Git icon is gone from the activity bar, the Git status chip is gone from the status bar, and the Source Control panel is no longer mounted.
- Removed the AI coding sidebar and its activity-bar entry to keep the UI focused on editing.
- Tab-level modified markers and tree refresh on save are preserved.

## v0.9.1 · 2026-12-11

### 中文

- 修复查找 / 替换悬浮窗完全不弹出的问题：插件 UI 运行在沙箱 iframe 中，localStorage 被禁用会抛异常，现改为内存 + 宿主存储，读取失败不再中断窗口创建。
- 窗口透明度滑块真正生效：窗口背景改用 CSS 变量驱动，拖动滑块可实时看到半透明变化。
- 查找高亮异常不再影响查找窗口，快捷键（⌘F / ⌘H）与菜单、工具栏按钮行为保持一致。

### English

- Fixed the Find / Replace window never appearing: the plugin UI runs in a sandboxed iframe where localStorage throws, so settings now fall back to memory plus host storage instead of aborting window creation.
- The opacity slider now actually works — the window background is driven by a CSS variable updated live while dragging.
- Highlight failures no longer break the Find window; ⌘F / ⌘H shortcuts behave the same as the menu and toolbar button.

## v0.9.0 · 2026-12-11

### 中文

- 查找 / 替换重写为独立悬浮窗（UE / Word 风格），整窗可拖动，位置自动记忆。
- 「全部」按钮列出所有匹配位置（行号、列号与上下文片段），点击即可跳转高亮。
- 支持区分大小写、全词匹配、正则表达式三种查找模式。
- 新增「另存为」：File 菜单和命令面板均可调用，快捷键 ⌘⇧S / Ctrl+Shift+S。

### English

- Find / Replace rewritten as a custom floating window (UE / Word style), draggable with remembered position.
- The 'All' button lists every match with line, column and context snippet; click a row to jump and highlight.
- Supports Match case, Whole word and Regex modes.
- Added 'Save As' from the File menu and command palette, shortcut ⌘⇧S / Ctrl+Shift+S.

## v0.1.33 · 2026-09-29

### 中文

- AI 会话保存输入草稿、模型、模式、引用文件及修改提案，兼容旧聊天记录，恢复后应用仍校验磁盘修订。
- AI 修改可在编辑区审查，显示行号和增删高亮，左右同步滚动。
- 回复支持 Markdown、代码高亮与复制；宿主不支持 AI 或模型不可用时显示原因并禁用发送。

### English

- Persist AI drafts, model, mode, file references and proposals with legacy history compatibility and revision checks on restored edits.
- Review AI proposals in the editor with line numbers, added/deleted lines and synchronized scrolling.
- Render Markdown and highlighted copyable code; explain unavailable host/model capabilities and disable sending.

## v0.1.32 · 2026-09-29

### 中文

- AI 对话按项目自动保存到本机，可从顶部历史入口继续会话、重命名或删除。
- 保留完整聊天文本，恢复时重新读取文件，不会重放旧的文件修改；保存失败提供重试入口。

### English

- Save AI conversations locally per project, with a history picker to resume, rename, or delete sessions.
- Preserve full chat text and reread files when continuing; never replay historical edits, and offer retry on save failure.

## v0.1.31 · 2026-09-29

### 中文

- 重排 AI 面板：对话居中、输入区固定底部，模型和模式集中在输入区。
- 开发任务按需展开，只有产生修改时显示审查操作，文件读取过程可折叠。

### English

- Reorganize AI around a scrollable conversation and anchored composer with model and mode controls.
- Show review actions only for changes; collapse file-reading steps and reveal development tasks on demand.

## v0.1.30 · 2026-09-29

### 中文

- 新增右侧 AI 编程面板：复用 DBX 模型，附加已保存文件，按需求生成小型项目或文件修改方案。
- AI 文件修改需逐个审查应用，支持拒绝和撤销；校验目录边界、符号链接与磁盘修订，保护未保存草稿。
- 支持 Ask / Agent 连续对话，自动读取当前文件、按需检索项目文件及 @路径 上下文。
- 新增开发任务运行、停止、输出反馈和本地预览入口；执行前确认项目脚本。

### English

- Add an AI coding sidebar using DBX models, saved-file context, and reviewable project/file generation.
- Review and apply each file, reject or undo changes, with path, symlink, disk revision and unsaved-draft checks.
- Add Ask/Agent conversations with current-file context, bounded project file retrieval and @path references.
- Run and stop project scripts with confirmation, inspect task output, send errors to AI, and open local previews.

## v0.1.29 · 2026-09-29

### 中文

- 修复 Windows 发布测试中不适用的 POSIX 可执行权限断言，保留 Git 与 AI 提交说明功能。

### English

- Fix the Windows release check for POSIX executable permission bits while retaining Git and AI commit message features.

## v0.1.28 · 2026-09-29

### 中文

- 再次点击 AI 按钮即可折叠模型选择面板，保留已保存的供应商和模型。

### English

- Click the AI button again to collapse the model picker, preserving saved provider and model preferences.

## v0.1.27 · 2026-09-29

### 中文

- 记住 Git AI 上次选择的供应商和各供应商的模型，重开插件后自动恢复。

### English

- Remember the last Git AI provider and each provider’s model across plugin restarts.

## v0.1.26 · 2026-09-29

### 中文

- 支持在插件内选择 AI 供应商并动态获取模型列表，也可直接输入模型 ID，无需修改 DBX 默认模型。

### English

- Select an AI provider and fetch models inside the plugin, or enter a model ID without changing the DBX default.

## v0.1.25 · 2026-09-29

### 中文

- 支持在配套新版 DBX 中选择宿主已配置的 API 模型，生成并回填提交说明，无需重复配置密钥。
- 旧版宿主继续使用 AI 对话；生成期间编辑的提交草稿不会被覆盖。

### English

- Select configured host API models and fill generated commit messages with the companion DBX update, without duplicating credentials.
- Older hosts retain AI chat; edits made while generation runs are preserved.

## v0.1.24 · 2026-09-29

### 中文

- 提交按钮旁显示不可提交的原因，未暂存时提供全部暂存入口，保留提交说明。
- 左右差异支持横向和纵向同步滚动，两侧统一滚动宽度。

### English

- Explain disabled commits inline and offer Stage all when nothing is staged, preserving the commit message.
- Synchronize horizontal and vertical diff scrolling with equal content widths.

## v0.1.23 · 2026-09-29

### 中文

- 图标按钮增加插件内悬停和键盘聚焦提示，解释 Git 与 AI 操作、前置条件及影响。
- 支持从当前提交新建并切换本地分支，校验分支名、重名和未提交更改。

### English

- Add in-plugin hover and keyboard-focus tooltips explaining Git and AI actions, prerequisites, and effects.
- Create and switch to a local branch at the current commit, with name, duplicate, and uncommitted-change validation.

## v0.1.22 · 2026-09-29

### 中文

- 修复宿主 body 文字颜色覆盖插件暗色主题，导致差异普通行、活动标签和提交历史显示黑字的问题。
- AI 提交说明优先使用已暂存更改，没有暂存内容时使用工作区磁盘更改，并显示准备状态。

### English

- Isolate the editor foreground from the host body color to fix dark-mode diff context, active tabs, and history text.
- AI commit drafts use staged changes when available and otherwise changes on disk, with visible preparation feedback.

## v0.1.21 · 2026-09-29

### 中文

- 修复 macOS 翻译执行环境与 ARM 命令行工具不兼容导致的 Git 失败：直接调用开发工具中的 Git，绕过 xcrun 启动器。

### English

- Fix Git failures with translated macOS processes and ARM-only developer tools by invoking developer Git directly instead of the xcrun shim.

## v0.1.20 · 2026-09-29

### 中文

- 提升暗色模式文本选区对比度，并统一 WebKit 原生控件的文字颜色。
- Git 错误区分进程启动失败、退出错误和输出超限，展示脱敏后的具体原因。

### English

- Improve dark-mode selection contrast and WebKit native control foreground colors.
- Distinguish Git startup failures, exit errors, and output limits, with sanitized process diagnostics.

## v0.1.19 · 2026-09-29

### 中文

- Git 状态读取失败时显示实际错误，便于诊断安装版与开发预览之间的差异。

### English

- Show the actual Git status error to diagnose differences between installed and development environments.

## v0.1.18 · 2026-09-29

### 中文

- 新增获取、仅快进拉取、推送、同步、提交并推送，以及本地分支切换和最近提交历史；远程操作使用已配置的上游和 Git 凭据。
- AI 提交说明复用 DBX 宿主 AI 对话和模型配置，发送前可检查暂存差异；当前宿主不支持自动回填，开发预览不调用模型。
- 空白编辑区精简为一句 slogan 和新建文件、打开文件、命令面板三个快捷入口。
- 统一源代码管理与编辑器的标题、图标、按钮、菜单、输入框和文件行样式，支持菜单键盘导航。
- 源代码管理新增文件暂存/取消暂存、全部暂存/取消暂存、提交说明与本地提交，支持快捷键提交；保留 Git hooks 和签名配置，外部暂存区变更时要求刷新。
- Git 差异改为左右双列：左侧修改前、右侧修改后，保留行号、增删高亮和同步垂直滚动，仅显示修改段落及附近上下文。
- 新增左侧竖向活动栏，通过文件和源代码管理图标切换面板，Git 图标显示更改数量。
- Git 更改移入左侧源代码管理面板，差异以主编辑区的只读标签页打开，可与普通文件切换；再次点击修改文件可刷新差异。
- 新增 Git 查看：打开仓库根目录后显示当前分支、修改数量及文件状态；区分已暂存与未暂存更改，支持差异预览、手动刷新和每 10 秒自动刷新。
- Git 查看需要本机安装 Git；首版支持普通仓库根目录，暂不支持链接 worktree、嵌套仓库扫描。

### English

- Added fetch, fast-forward pull, push, sync, commit and push, local branch switching, and recent history using the configured upstream and Git credentials.
- Draft commit messages through the DBX host AI and existing model configuration, with staged changes reviewed before sending. Automatic result insertion is unavailable; dev preview does not run a model.
- Simplified the empty editor to a slogan and shortcuts for a new file, opening a file, and the command palette.
- Aligned Source Control headings, icons, buttons, menus, inputs, and file rows with the editor, including keyboard menu navigation.
- Added stage/unstage, batch index actions, commit messages, and local commits with a keyboard shortcut. Git hooks and signing are respected; stale index state requires a refresh.
- Git diffs now show before and after side by side, with aligned line numbers, change highlights, and synchronized vertical scrolling for changed hunks and surrounding context.
- Added a vertical activity bar with Files and Source Control icons and a Git change-count badge.
- Moved Git changes into the Source Control sidebar. Diffs open as read-only editor tabs alongside files; click a changed file again to refresh its diff.
- Added Git inspection with branch and change counts, file status badges, staged and working-tree lists, diff previews, manual refresh, and automatic refresh every 10 seconds.
- Requires local Git. This preview supports ordinary repository roots; linked worktrees, nested repository discovery are not supported.

## v0.1.17 · 2026-09-28

### 中文

- 新增 Word 导入：将 .docx 转为可恢复的临时 Markdown 草稿，支持标题、列表、表格、链接和图片预览；保存时一并导出图片资源。
- 修复暗色模式下全选文字时选区过亮、语法高亮不清晰的问题。
- 补齐常用 VS Code 快捷键，包括移动或复制行、注释、多光标、代码折叠、查找替换和跳转。
- 新增版本更新说明：升级后首次打开会显示，也可以从帮助菜单或命令面板再次查看。
- 修复 Windows 构建时更新日志换行符导致的校验失败，统一跨平台发布检查。

### English

- Import .docx documents as recoverable Markdown drafts with headings, lists, tables, links, and image previews. Export images alongside the saved Markdown file.
- Improved selection contrast and syntax readability in dark mode.
- Added familiar VS Code shortcuts for line editing, comments, multiple cursors, folding, find and replace, and navigation.
- Added versioned What's New notes shown once after an update and available from the Help menu or command palette.
- Fixed release-note validation for Windows line endings across platform builds.

## v0.1.16 · 2026-09-28

### 中文

- 新增 Word 导入：将 .docx 转为可恢复的临时 Markdown 草稿，支持标题、列表、表格、链接和图片预览；保存时一并导出图片资源。
- 修复暗色模式下全选文字时选区过亮、语法高亮不清晰的问题。
- 补齐常用 VS Code 快捷键，包括移动或复制行、注释、多光标、代码折叠、查找替换和跳转。
- 新增版本更新说明：升级后首次打开会显示，也可以从帮助菜单或命令面板再次查看。

### English

- Import .docx documents as recoverable Markdown drafts with headings, lists, tables, links, and image previews. Export images alongside the saved Markdown file.
- Improved selection contrast and syntax readability in dark mode.
- Added familiar VS Code shortcuts for line editing, comments, multiple cursors, folding, find and replace, and navigation.
- Added versioned What's New notes shown once after an update and available from the Help menu or command palette.

## v0.1.15 · 2026-09-23

### 中文

- 首次上架：支持本地项目文件树、多标签、临时草稿、项目搜索、语法模式、文本编码和 Markdown 预览。
- 提供 macOS、Windows 和 Linux 桌面安装包。

### English

- Initial release with a local project explorer, tabs, temporary drafts, project search, syntax modes, text encodings, and Markdown preview.
- Added desktop packages for macOS, Windows, and Linux.
