<p align="center">
  <img src="assets/logo.svg" width="84" alt="Baldur's Gate 3 Theme Logo" />
</p>

<h1 align="center">Baldur's Gate 3 Theme for Antigravity</h1>

<p align="center">
  A Sword Coast <strong>Light</strong> UI theme plugin for <strong>Google Antigravity</strong> — featuring an animated candlelit oak study desk on Home and floating hand-torn parchment flanked by glowing Faerûn relics in Chat.
</p>

<p align="center">
  <a href="#features">English</a> · <a href="#中文说明">中文说明</a> · <a href="#installation">Install</a>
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

Clone directly into your Antigravity plugins directory:

### Windows (PowerShell)
```powershell
git clone https://github.com/guts08873-beep/antigravity-baldurs-gate-3-theme.git "$env:USERPROFILE\.gemini\config\plugins\baldurs-gate-3"
```

### macOS / Linux
```bash
git clone https://github.com/guts08873-beep/antigravity-baldurs-gate-3-theme.git "$HOME/.gemini/config/plugins/baldurs-gate-3"
```

Then:
1. Open **Plugins** in Antigravity and enable **Baldur's Gate 3**.
2. Go to **Settings → Appearance**, switch to **Light** mode, and select **Baldur's Gate 3**.

---

## Manual Install (No Git)

1. Click **Code → Download ZIP** on GitHub and extract it.
2. Rename the extracted folder to `baldurs-gate-3`.
3. Move it into `~/.gemini/config/plugins/baldurs-gate-3` (Windows: `%USERPROFILE%\.gemini\config\plugins\baldurs-gate-3`).
4. Enable **Baldur's Gate 3** in Antigravity's Plugins panel, switch to **Light** mode, and apply the theme.

---

## 中文说明

适用于 **Google Antigravity** 的《博德之门 3》浅色书桌羊皮纸主题插件（**仅 Light 模式**）：

- **首页（Home）**：动态烛光橡木书桌（死灵书紫雾、烛火摇曳、星界棱镜微光、吉斯洋基石盘与 D20），居中展开的水平卷轴刚好托住原生欢迎语。
- **对话工作区（Chat）**：高清零遮挡书桌两侧道具 + 轻量 60fps 原生 SVG 光效（尊重系统「减少动画」偏好），中间悬浮四边手撕羊皮纸阅读区与精致古铜金细边框。
- **配色与可读性**：浅米羊皮纸底色 `#EDE1C6` + 深铁胆墨水正文 `#231B13`（对比度 `13.08:1`）+ 绯红书签主色 `#8C2124` + 装备稀有度语法高亮。

### 快速安装

```powershell
# Windows PowerShell
git clone https://github.com/guts08873-beep/antigravity-baldurs-gate-3-theme.git "$env:USERPROFILE\.gemini\config\plugins\baldurs-gate-3"
```

```bash
# macOS / Linux
git clone https://github.com/guts08873-beep/antigravity-baldurs-gate-3-theme.git "$HOME/.gemini/config/plugins/baldurs-gate-3"
```

在 Antigravity 的 **Plugins** 中启用 **Baldur's Gate 3**，然后前往 **Settings → Appearance** 切换为 **Light** 模式并选择 **Baldur's Gate 3** 即可生效。

---

## Disclaimer

This is an unofficial fan-made UI theme inspired by *Baldur's Gate 3* (Larian Studios / Wizards of the Coast). Not affiliated with or endorsed by Larian Studios or Wizards of the Coast.

## License

Theme configuration & code released under the [MIT License](LICENSE).
