# agy-selection-translate

为 **Antigravity Desktop** 聊天界面打造的轻量划词翻译浮窗扩展——**选中文本后先弹出 `翻译` 按钮，点击才发起翻译**，告别误触弹窗，支持最长 `12,000` 字符长文本分段翻译与浅色/深色双主题（`v2.0.2` 独立插件版，零依赖汉化补丁，同时兼容 `chuanban-antigravity-theme-patch` `v6.5.2` 及以下版本的 `user/` 挂载与自动互让）。懒得手动折腾的话，也可以直接把本仓库链接丢给你的 AI Agent 一键代装。

## 功能特性

- **按需点击翻译，绝不乱弹**：在聊天正文选中英文（2～12,000 字符）后，选区旁弹出紧凑的「翻译」按钮，点击后才发起翻译请求；自动忽略输入框、代码块编辑器和终端区域
- **长文本分段、缓存与双通道容错**：默认使用 Google 翻译接口分段请求（每段 3,500 字符），内置 80 条内存缓存；若网络请求失败，可由用户手动确认后改走 MyMemory 备选通道（请勿提交敏感文本）
- **便捷交互 & 双主题适配**：支持一键复制译文、`Esc` 或点击空白关闭，自动跟随 Antigravity 深色/浅色主题切换浮窗配色
- **热重载安全 & 独立免汉化（v2.0.2）**：内置 `__ag_translate_cleanup` 自清理钩子，热重载不残留僵尸监听器；自带零第三方依赖的 CDP 自动注入 MCP 守护进程，不再强依赖 `theme-patch`，可单独安装，也可与 `agy-compact-button`、`agy-paste-card`、`agy-search-jump` 同时启用完全隔离无冲突

---

## 🤖 懒人一键安装（给 AI Agent 看）

如果你懒得手动折腾，直接把本仓库链接发给你的 AI 助手（Antigravity / Claude Code / Codex 等），说一句：

> **帮我按这个仓库的 README 安装 `agy-selection-translate` 插件**

### AI Agent 执行指引

当用户要求你安装本插件时，请严格按以下步骤操作：

1. **检查环境**：确认本机已安装 `Node.js >= 22.0.0`（本插件仅使用内置 API，无需执行 `npm install`）
2. **确定安装目录**：
   - Windows：`%USERPROFILE%\.gemini\config\plugins\agy-selection-translate\`
   - macOS / Linux：`~/.gemini/config/plugins/agy-selection-translate/`
3. **备份已有目录（如有）**：若目标目录已存在且有文件，先完整备份到同级或 `backups\` 目录，严禁无备份覆盖用户自定义修改
4. **下载并落盘**：从本仓库最新 Release 下载 `AGY划词翻译-v2.0.2.zip`（或拉取仓库文件），解压到上述目标目录，确保目录根下直接包含 `plugin.json`、`mcp_config.json`、`agy-plugin.json`、`assets/`、`server/`、`src/`；若存在 `SHA256.json`，逐项核对文件哈希
5. **避免重复挂载**：
   - 本插件自带 `theme-patch` 检测与互让机制，若用户已通过 `theme-patch/user/` 挂载同一插件，请勿重复写入两份
   - 可与 `agy-compact-button`、`agy-paste-card`、`agy-search-jump` 共存，无需卸载它们
6. **安全边界**：**严禁**强杀或重启正在运行的 Antigravity 宿主进程，**严禁**修改 `app.asar`；文件落盘并校验完成后，提示用户在 Antigravity 的插件管理中启用 `agy-selection-translate`（或方便时自行重启 Antigravity）即可生效

---

## 手动安装方式

### 方式一：独立 Antigravity 插件安装（推荐，零依赖汉化补丁）

1. 确保本机已安装 `Node.js 22+`，且 Antigravity 启动已开启调试端口（如 `--remote-debugging-port=9222` 或已生成 `DevToolsActivePort`）
2. 下载本仓库根目录或 Release 中的 `AGY划词翻译-v2.0.2.zip`，完整解压至：
   - `%USERPROFILE%\.gemini\config\plugins\agy-selection-translate\`
3. 在 Antigravity 插件管理中启用 `agy-selection-translate`（或重启 Antigravity），MCP 守护进程会自动每 2 秒检查并注入脚本与样式

### 方式二：已有 `theme-patch` 用户挂载

若本机已安装 [chuanban-antigravity-theme-patch](https://github.com/Anarcadia/chuanban-antigravity-theme-patch)，也可将 `src/translate-inject.js` 与 `src/translate.css` 合并追加至 `theme-patch/user/custom.js` 与 `custom.css`，按 `Ctrl+R` 热重载生效

---

## 同系列插件（可独立安装，也可四件套共存）

- 一键压缩：[WYGHS6/agy-compact-button](https://github.com/WYGHS6/agy-compact-button)
- 长文本折叠：[WYGHS6/agy-paste-card](https://github.com/WYGHS6/agy-paste-card)
- 搜索定位：[WYGHS6/agy-search-jump](https://github.com/WYGHS6/agy-search-jump)
- 划词翻译（本仓库）：[WYGHS6/agy-selection-translate](https://github.com/WYGHS6/agy-selection-translate)

## 说明

- **适用版本**：Antigravity `2.36 ~ 2.43+`（已在 `2.43.1` 与 `theme-patch v6.5.2` 实测兼容）
- 翻译请求直连 `translate.googleapis.com`（失败时需手动确认才启用 MyMemory），请确保本机网络环境（或代理）可正常访问
- 本插件仅作前端选区交互增强，不修改 Antigravity 核心二进制文件

## License

MIT
