# Winter Bubble Pop · 金冬天夏日泡泡枪（Antigravity 原生动态主题）

基于金冬天（aespa Winter）夏日泡泡枪写真定制的 **Google Antigravity App（v2.42.0+）** 原生浅色/深色双模式动态主题。

## 效果预览

| 浅色模式 · 晴夏泡泡枪 | 深色模式 · 星夜泡泡枪 |
| --- | --- |
| ![Light Mode Preview](docs/preview-light.png) | ![Dark Mode Preview](docs/preview-dark.png) |

## 核心特点

- **右置高清晰 16:9 构图**：照片已逆时针扶正、去除水印，将金冬天面部移至画面右侧安全区，左侧延展为清透晴空树影虚化背景，聊天文字不挡脸。
- **右侧面部 0% 雾面遮挡**：大幅提升背景清晰度，仅在左侧文字区叠加柔和半透明护眼衬底，右侧人物面部 100% 通透清晰。
- **泡泡枪口发射动态肥皂泡**：纯 CSS `@keyframes` 彩虹光泽肥皂泡从粉色泡泡枪口源源不断飘出、摇曳上升并轻盈消散（无脚本，支持 `prefers-reduced-motion`）。

## 一键安装（本地桌面版 Antigravity App v2.42.0+）

### 方式一：直接克隆到全局插件目录（推荐）

- **macOS / Linux**：
  ```bash
  mkdir -p ~/.gemini/config/plugins && git clone https://github.com/zhouzhou686/winter-bubble-pop-theme.git ~/.gemini/config/plugins/winter-bubble-pop-theme
  ```
- **Windows (PowerShell)**：
  ```powershell
  New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\plugins" ; git clone https://github.com/zhouzhou686/winter-bubble-pop-theme.git "$env:USERPROFILE\.gemini\config\plugins\winter-bubble-pop-theme"
  ```

### 方式二：通过 Antigravity CLI 安装

```bash
agy plugin install https://github.com/zhouzhou686/winter-bubble-pop-theme
```

## 启用方式

打开本地桌面版 Antigravity App → **Plugins → Installed** 找到 **金冬天 · 夏日泡泡枪** 点击 **Apply**（或在 **Settings → Appearance → Preset** 中切换浅色/深色模式）即可生效。
