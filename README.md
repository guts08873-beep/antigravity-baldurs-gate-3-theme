<p align="center">
  <img src="assets/logo.svg" width="84" alt="Baldur's Gate 3 Theme Logo" />
</p>

<h1 align="center">Baldur's Gate 3 Theme for Antigravity</h1>

<p align="center">
  A dual-mode Sword Coast UI theme plugin for <strong>Google Antigravity</strong> — pairing an animated candlelit oak study desk &amp; floating hand-torn parchment (<strong>Light</strong>) with forged obsidian &amp; antique brass D20 styling (<strong>Dark</strong>).
</p>

<p align="center">
  <a href="#features">English</a> · <a href="#中文说明">中文说明</a> · <a href="#installation">Install</a>
</p>

---

## Previews

### Light Mode — Candlelit Oak Study Desk & Floating Parchment
<p align="center">
  <img src="previews/light-home.jpg" width="49%" alt="Light Home" />
  <img src="previews/light-chat.jpg" width="49%" alt="Light Chat" />
</p>

### Dark Mode — Forged Obsidian & Antique Brass D20
<p align="center">
  <img src="previews/dark-home.jpg" width="70%" alt="Dark Home Wallpaper" />
</p>

---

## Features

- **Paired Dark & Light Modes** under a single `Baldur's Gate 3` preset:
  - **Light Mode**: Animated Home desk (`home-light.webp`) with a centered horizontal scroll cradling the greeting pill; HD tucked workspace desk (`chat-desk-light.svg`) with zero prop-paper overlap and subtle 60fps CSS `@keyframes` ambient glows (candle breath, Necromancy of Thay twin eyes & violet motes, Githyanki disc cyan shimmer, Astral Prism glow, brass D20 glint) flanking a 4-edge organically hand-torn parchment column (`chat-column-parchment-light.svg`).
  - **Dark Mode**: Deep obsidian surfaces (`#12100F`), antique brass D20 wallpaper, crimson bookmark accents (`#8F1F24`), and crisp burnished-gold borders.
- **High-Contrast Item-Rarity Syntax Highlighting** tuned for WCAG AA readability in both modes.
- **Reduced-Motion Friendly**: All SVG ambient animations respect `prefers-reduced-motion: reduce`.
- **Self-Contained**: Zero external URLs, zero JavaScript — pure Antigravity theme plugin manifest + JSON themes + validated local SVG/WebP/JPG assets.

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
2. Go to **Settings → Appearance** and select **Baldur's Gate 3** (switches automatically with Light / Dark mode).

---

## Manual Install (No Git)

1. Click **Code → Download ZIP** on GitHub and extract it.
2. Rename the extracted folder to `baldurs-gate-3`.
3. Move it into `~/.gemini/config/plugins/baldurs-gate-3` (Windows: `%USERPROFILE%\.gemini\config\plugins\baldurs-gate-3`).
4. Enable **Baldur's Gate 3** in Antigravity's Plugins panel and apply the theme.

---

## 中文说明

适用于 **Google Antigravity** 的《博德之门 3》双模式主题插件（共享 `Baldur's Gate 3` 预设名，随深色 / 浅色模式自动切换）：

- **浅色模式（书桌羊皮纸）**：
  - **首页**：动态烛光橡木书桌（死灵书紫雾、烛火摇曳、星界棱镜微光、吉斯洋基石盘与 D20），居中展开的水平卷轴刚好托住原生欢迎语。
  - **对话工作区**：高清零遮挡书桌两侧道具 + 轻量 60fps 原生 SVG 光效（尊重系统减少动画偏好），中间悬浮四边手撕羊皮纸阅读区与精致古铜金细边框。
- **深色模式（黑曜石与古铜 D20）**：
  - 黑曜石深底、绯红书签主色、古铜金锻造细边框，以及基于装备稀有度配色的语法高亮。

### 快速安装

```powershell
# Windows PowerShell
git clone https://github.com/guts08873-beep/antigravity-baldurs-gate-3-theme.git "$env:USERPROFILE\.gemini\config\plugins\baldurs-gate-3"
```

```bash
# macOS / Linux
git clone https://github.com/guts08873-beep/antigravity-baldurs-gate-3-theme.git "$HOME/.gemini/config/plugins/baldurs-gate-3"
```

在 Antigravity 的 **Plugins** 中启用 **Baldur's Gate 3**，再前往 **Settings → Appearance** 选择 **Baldur's Gate 3** 即可生效。

---

## Disclaimer

This is an unofficial fan-made UI theme inspired by *Baldur's Gate 3* (Larian Studios / Wizards of the Coast). Not affiliated with or endorsed by Larian Studios or Wizards of the Coast.

## License

Code & theme configuration released under the [MIT License](LICENSE).
