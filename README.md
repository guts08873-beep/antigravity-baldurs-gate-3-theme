<p align="center">
  <img src="assets/logo.svg" width="84" alt="Baldur's Gate 3 Theme Logo" />
</p>

<h1 align="center">Baldur's Gate 3 Theme for Antigravity</h1>

<p align="center">
  A Sword Coast <strong>Light &amp; Dark</strong> paired UI theme plugin for <strong>Google Antigravity</strong> — featuring an animated candlelit oak study desk on Home, unified baked-on-desk hand-torn parchment (Light), a chiseled <strong>Moonlit Stone Tablet</strong> inspired by <em>Grove Annals</em> (default Dark), and an optional <strong>Candlelit Obsidian</strong> dark preset flanked by glowing Faerûn relics.
</p>

<p align="center">
  <a href="#previews">Previews</a> · <a href="#installation">Install (EN)</a> · <a href="#中文安装指南">中文安装指南</a> · <a href="https://github.com/guts08873-beep/antigravity-baldurs-gate-3-theme/releases/latest">Download ZIP</a>
</p>

<p align="center">
  <a href="https://github.com/guts08873-beep/antigravity-baldurs-gate-3-theme/releases/latest"><img src="https://img.shields.io/github/v/release/guts08873-beep/antigravity-baldurs-gate-3-theme?style=flat-square&amp;color=8C2124" alt="Latest Release" /></a>
  <a href="https://github.com/guts08873-beep/antigravity-baldurs-gate-3-theme/releases"><img src="https://img.shields.io/github/downloads/guts08873-beep/antigravity-baldurs-gate-3-theme/total?style=flat-square&amp;color=9E7834" alt="Total Downloads" /></a>
</p>

---

## Previews

### Home (Light) — Animated Candlelit Oak Study Desk
<p align="center">
  <img src="previews/light-home.jpg" width="96%" alt="Baldur's Gate 3 Theme - Home (Light)" />
</p>

### Chat (Light) — Hand-Torn Parchment & Glowing Relics
<p align="center">
  <img src="previews/light-chat.jpg" width="96%" alt="Baldur's Gate 3 Theme - Chat (Light)" />
</p>

### Home (Dark) — Animated Midnight Candlelit Desk & Obsidian Scroll
<p align="center">
  <img src="previews/dark-home.jpg" width="96%" alt="Baldur's Gate 3 Theme - Home (Dark)" />
</p>

### Chat (Dark, Default) — Moonlit Chiseled Stone Tablet (*Grove Annals*)
<p align="center">
  <img src="previews/dark-chat.jpg" width="96%" alt="Baldur's Gate 3 Theme - Chat (Dark - Moonlit Stone Tablet)" />
</p>

### Chat (Dark, Optional) — `Baldur's Gate 3 (Obsidian)` by [@Praying1213](https://github.com/Praying1213)
<p align="center">
  <img src="previews/dark-chat-obsidian.jpg" width="96%" alt="Baldur's Gate 3 Theme - Chat (Dark - Obsidian)" />
</p>

---

## Features

- **Animated Home Desk** (`home-light.webp` & `home-dark.webp`): 72-frame candlelit weathered oak desk with flickering candle flame, purple mist from the Necromancy of Thay, glowing Astral Prism, Githyanki slate disc, and a centered horizontal scroll cradling the greeting pill.
- **Unified Baked-on-Desk Chat Wallpapers with 60fps Ambient Glows** (`chat-desk-light.svg`, `chat-desk-dark.svg`, `chat-desk-obsidian.svg`): Each reading carrier is composited directly onto the 1920×1080 unblurred oak desk at a generous width (`1364px`, `~1348–1351px` solid writing surface) flanked by glowing Faerûn relics and native CSS `@keyframes` ambient glows (`prefers-reduced-motion` respected). Wide multi-column Markdown tables stay cleanly framed inside the parchment or stone across both **Default** and **Wide** conversation widths, and narrow sidebars crop outer wood first via `object-cover`.
- **Authentic Light & Dark Reading Carriers**:
  - **Light (`Baldur's Gate 3`)**: Hand-torn warm cream parchment (`#EDE1C6` / ink `#231B13`, `13.08:1` contrast) with softened antique-gold table borders (`#9E783462`).
  - **Dark Default (`Baldur's Gate 3`)**: Cleaned **Moonlit Stone Tablet** modeled after the in-game *Grove Annals* limestone tablet, preserving chiseled edges, candle rim light, and crisp readability (`#363531` / ivory `#EDE6D8`, `9.89:1` contrast).
  - **Dark Alt (`Baldur's Gate 3 (Obsidian)`)**: Preserves [@Praying1213](https://github.com/Praying1213)'s original near-black Candlelit Obsidian vellum (`#161311` / `#EAE3D5`, `14.49:1` contrast) for OLED / pure-dark fans.
- **Self-Contained**: Zero external URLs, zero JavaScript — pure Antigravity theme plugin manifest + JSON themes + validated local SVG/WebP assets.

---

## Installation

Pick whichever method is easiest for you:

### Option 1: Ask Antigravity to Install It (Easiest — No Terminal Needed)

Just paste this into Antigravity chat:

```text
Install this Antigravity theme plugin into ~/.gemini/config/plugins/baldurs-gate-3:
https://github.com/guts08873-beep/antigravity-baldurs-gate-3-theme
```

### Option 2: Direct ZIP Download (No Git / No Command Line)

1. Download **[baldurs-gate-3.zip](https://github.com/guts08873-beep/antigravity-baldurs-gate-3-theme/releases/latest/download/baldurs-gate-3.zip)** from the latest Release.
2. Extract it — you will get a ready-to-use `baldurs-gate-3` folder (no renaming needed).
3. Move the `baldurs-gate-3` folder into your Antigravity plugins directory:
   - **Windows**: `C:\Users\<YourUsername>\.gemini\config\plugins\` (press `Win + R`, paste `%USERPROFILE%\.gemini\config\plugins`, press Enter)
   - **macOS / Linux**: `~/.gemini/config/plugins/`

> You should end up with `...\plugins\baldurs-gate-3\plugin.json`.

### Option 3: Git Clone (Command Line)

**Windows (PowerShell):**
```powershell
git clone https://github.com/guts08873-beep/antigravity-baldurs-gate-3-theme.git "$env:USERPROFILE\.gemini\config\plugins\baldurs-gate-3"
```

**Windows (CMD):**
```cmd
git clone https://github.com/guts08873-beep/antigravity-baldurs-gate-3-theme.git "%USERPROFILE%\.gemini\config\plugins\baldurs-gate-3"
```

**macOS / Linux / Git Bash:**
```bash
git clone https://github.com/guts08873-beep/antigravity-baldurs-gate-3-theme.git "$HOME/.gemini/config/plugins/baldurs-gate-3"
```

### Final Step: Enable & Apply

1. Open **Plugins** in Antigravity and make sure **Baldur's Gate 3** is enabled.
2. Go to **Settings → Appearance**:
   - Choose **Light** or **Dark** and select **Baldur's Gate 3** (paired Light parchment ↔ Dark Moonlit Stone Tablet).
   - Prefer a deeper near-black look? In **Dark** mode, select **Baldur's Gate 3 (Obsidian)**.

### How to Update

- **Ask Antigravity**: Paste *"Update my `baldurs-gate-3` theme plugin in `~/.gemini/config/plugins/baldurs-gate-3` to the latest release from its `repository` URL."*
- **Git users**:
  ```bash
  git -C ~/.gemini/config/plugins/baldurs-gate-3 pull
  ```
  (Windows PowerShell: `git -C "$env:USERPROFILE\.gemini\config\plugins\baldurs-gate-3" pull`)
- **ZIP users**: Re-download the always-latest **[baldurs-gate-3.zip](https://github.com/guts08873-beep/antigravity-baldurs-gate-3-theme/releases/latest/download/baldurs-gate-3.zip)** and overwrite the existing `baldurs-gate-3` folder.

---

## 中文安装指南

适用于 **Google Antigravity** 的《博德之门 3》书桌双模式主题插件（**Light 浅色羊皮纸 + Dark 默认月光石板 + Dark 可选黑曜石版**）：

- **首页（Home）**：72 帧动态烛光橡木书桌（死灵书紫雾、烛火摇曳、星界棱镜微光、吉斯洋基石盘与 D20），居中卷轴刚好托住原生欢迎语。
- **对话工作区（Chat）**：采用**单层落桌高清底图**（`chat-desk-light.svg` / `chat-desk-dark.svg` / `chat-desk-obsidian.svg`），将羊皮纸/石板按宽松阅读宽度（`1364px`，实体面约 `1348–1351px`）直接合入 1920×1080 无模糊橡木书桌，两侧保留高清道具与轻量 60fps 原生 SVG 光效（尊重系统「减少动画」偏好）。无论在 **Default** 还是 **Wide** 宽度下，6 列宽表格等超宽元素都能稳稳落在纸面/石板上，不再压到深色木桌；窄窗/开侧栏时优先裁掉外侧木桌，保证正文阅读不受影响。
  - **Light 默认（`Baldur's Gate 3`）**：米白手撕羊皮纸 `#EDE1C6` + 铁胆墨水 `#231B13`（对比度 `13.08:1`），柔化古铜细墨线边框（`#9E783462`）。
  - **Dark 默认（`Baldur's Gate 3`）**：还原游戏内《林地编年史》等**凿刻石板**，经柔和清理阅读区花斑的**月光石板**（`#363531` + 象牙白字 `#EDE6D8`，对比度 `9.89:1`），保留四周凿刻石边与烛光/星盘受光细节。
  - **Dark 可选（`Baldur's Gate 3 (Obsidian)`）**：完整保留 [@Praying1213](https://github.com/Praying1213) 的**烛光黑曜石**原版暗色设计（`#161311` + `#EAE3D5`，对比度 `14.49:1`），适合喜欢纯黑 / OLED 风格的用户。

任选下面**任意一种**方式安装即可：

### 方式一：直接让 Antigravity 帮你装（最省事，不用敲命令）

打开 Antigravity 对话框，直接发送下面这句话：

```text
帮我把这个主题插件下载安装到 ~/.gemini/config/plugins/baldurs-gate-3：
https://github.com/guts08873-beep/antigravity-baldurs-gate-3-theme
```

### 方式二：网页直接下载 ZIP（无需 Git、无需终端）

1. 点击直接下载打包好的压缩包：**[baldurs-gate-3.zip](https://github.com/guts08873-beep/antigravity-baldurs-gate-3-theme/releases/latest/download/baldurs-gate-3.zip)**
2. 解压后直接得到 `baldurs-gate-3` 文件夹（无需改名）。
3. 把整个 `baldurs-gate-3` 文件夹放进 Antigravity 插件目录：
   - **Windows**：按 `Win + R`，输入 `%USERPROFILE%\.gemini\config\plugins` 回车打开文件夹，直接拖进去
   - **macOS / Linux**：放进 `~/.gemini/config/plugins/`

> 放好后的最终路径应为 `...\plugins\baldurs-gate-3\plugin.json`。

### 方式三：终端一键克隆（Git）

**Windows PowerShell：**
```powershell
git clone https://github.com/guts08873-beep/antigravity-baldurs-gate-3-theme.git "$env:USERPROFILE\.gemini\config\plugins\baldurs-gate-3"
```

**Windows 命令提示符（CMD）：**
```cmd
git clone https://github.com/guts08873-beep/antigravity-baldurs-gate-3-theme.git "%USERPROFILE%\.gemini\config\plugins\baldurs-gate-3"
```

**macOS / Linux / Git Bash：**
```bash
git clone https://github.com/guts08873-beep/antigravity-baldurs-gate-3-theme.git "$HOME/.gemini/config/plugins/baldurs-gate-3"
```

### 最后一步：启用并切换主题

1. 打开 Antigravity 左侧 **Plugins**，确认 **Baldur's Gate 3** 已开启（如未显示可重启一次 Antigravity）。
2. 前往 **Settings → Appearance**：
   - 选择 **Light（浅色）** 或 **Dark（暗色）**，再选 **Baldur's Gate 3**（浅色羊皮纸 ↔ 默认暗色月光石板无缝配对）。
   - 如果更喜欢纯黑风格，可在 **Dark（暗色）** 下切换为 **Baldur's Gate 3 (Obsidian)**。

### 如何更新

- **一句话更新（推荐）**：直接发给 Antigravity：「帮我把 `~/.gemini/config/plugins/baldurs-gate-3` 更新到最新版本」（已内置 `repository` 字段自动识别地址）。
- **Git 安装用户**：
  ```bash
  git -C ~/.gemini/config/plugins/baldurs-gate-3 pull
  ```
  （Windows PowerShell：`git -C "$env:USERPROFILE\.gemini\config\plugins\baldurs-gate-3" pull`）
- **ZIP 安装用户**：重新下载固定最新链接 **[baldurs-gate-3.zip](https://github.com/guts08873-beep/antigravity-baldurs-gate-3-theme/releases/latest/download/baldurs-gate-3.zip)** 覆盖解压即可。

---

## Credits

- Candlelit Obsidian dark mode preset & animated dark desk artwork contributed by [@Praying1213](https://github.com/Praying1213) ([#1](https://github.com/guts08873-beep/antigravity-baldurs-gate-3-theme/pull/1)).

## Disclaimer

This is an unofficial fan-made UI theme inspired by *Baldur's Gate 3* (Larian Studios / Wizards of the Coast). Not affiliated with or endorsed by Larian Studios or Wizards of the Coast.

## License

Theme configuration & code released under the [MIT License](LICENSE).
