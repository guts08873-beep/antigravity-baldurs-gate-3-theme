<p align="center">
  <img src="assets/logo.svg" width="84" alt="Baldur's Gate 3 Theme Logo" />
</p>

<h1 align="center">Baldur's Gate 3 Theme for Antigravity</h1>

<p align="center">
  A Sword Coast <strong>Light</strong> UI theme plugin for <strong>Google Antigravity</strong> — featuring an animated candlelit oak study desk on Home and floating hand-torn parchment flanked by glowing Faerûn relics in Chat.
</p>

<p align="center">
  <a href="#previews">Previews</a> · <a href="#installation">Install (EN)</a> · <a href="#中文安装指南">中文安装指南</a> · <a href="https://github.com/guts08873-beep/antigravity-baldurs-gate-3-theme/releases/latest">Download ZIP</a>
</p>

---

## Previews

### Home — Animated Candlelit Oak Study Desk
<p align="center">
  <img src="previews/light-home.jpg" width="96%" alt="Baldur's Gate 3 Theme - Home" />
</p>

### Chat — Floating Hand-Torn Parchment & Glowing Relics
<p align="center">
  <img src="previews/light-chat.jpg" width="96%" alt="Baldur's Gate 3 Theme - Chat" />
</p>

---

## Features

- **Animated Home Desk** (`home-light.webp`): Candlelit weathered oak desk with flickering candle flame, purple mist from the Necromancy of Thay, glowing Astral Prism, Githyanki slate disc, and a centered horizontal scroll cradling the greeting pill.
- **HD Workspace Desk with 60fps Ambient Glows** (`chat-desk-light.svg`): Carefully tucked left/right Faerûn relics leave wide wood margins so zero props are covered by the chat sheet, layered with subtle native CSS `@keyframes` light effects (respecting `prefers-reduced-motion: reduce`).
- **Floating 4-Edge Hand-Torn Parchment** (`chat-column-parchment-light.svg`): Organically deckled blank BG3 letter paper resting cleanly over the oak table.
- **Crisp Burnished-Gold Borders & Readable Typography**: High-contrast dark ink (`#231B13`) on warm cream parchment (`#EDE1C6`, `13.08:1` contrast) with crimson bookmark primary accents (`#8C2124`) and item-rarity syntax highlighting.
- **Self-Contained**: Zero external URLs, zero JavaScript — pure Antigravity theme plugin manifest + JSON theme + validated local SVG/WebP assets.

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
2. Go to **Settings → Appearance**, set mode to **Light**, and choose **Baldur's Gate 3**.

---

## 中文安装指南

适用于 **Google Antigravity** 的《博德之门 3》浅色书桌羊皮纸主题插件（**Light 模式**）：

- **首页（Home）**：动态烛光橡木书桌（死灵书紫雾、烛火摇曳、星界棱镜微光、吉斯洋基石盘与 D20），居中展开的水平卷轴刚好托住原生欢迎语。
- **对话工作区（Chat）**：高清零遮挡书桌两侧道具 + 轻量 60fps 原生 SVG 光效（尊重系统「减少动画」偏好），中间悬浮四边手撕羊皮纸阅读区与精致古铜金细边框。
- **配色与可读性**：浅米羊皮纸底色 `#EDE1C6` + 深铁胆墨水正文 `#231B13`（对比度 `13.08:1`）+ 绯红书签主色 `#8C2124` + 装备稀有度语法高亮。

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
2. 前往 **Settings → Appearance**，将外观模式切为 **Light（浅色）**，再选择 **Baldur's Gate 3** 即可生效！

---

## Disclaimer

This is an unofficial fan-made UI theme inspired by *Baldur's Gate 3* (Larian Studios / Wizards of the Coast). Not affiliated with or endorsed by Larian Studios or Wizards of the Coast.

## License

Theme configuration & code released under the [MIT License](LICENSE).
