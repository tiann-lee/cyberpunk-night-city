# Cyberpunk // Night City

**把你的 Antigravity 接入夜之城神经链路。**  
*A crisp, ultra-clean cyberpunk dark UI theme plugin for Google Antigravity.*

专注 **纯净零干扰的对话阅读体验** 与 **极具张力的新建对话页故障闪烁 Logo**：对话页采用零壁纸曜石黑 `#080B10` 底色搭配深空蓝 `#0B2034` 卡片/输入框（`0` 图片与显存开销）；新建对话页保留纯净版 **Cyberpunk Edgerunners 2077** Logo 故障闪烁动效（已移除扫描波与雨丝，并内置 `@media (prefers-reduced-motion: reduce)` 静止降级）。

---

## 实机预览 / Screenshots

### 1. 新建对话页（常态）
> 顶部悬浮原版 **Cyberpunk Edgerunners 2077** 透明底 Logo，搭配柔和暗底衬晕与细腻 CRT 横纹，无多余边框、扫描或雨丝干扰。

![New Chat Resting Preview](docs/preview-home.webp)

### 2. 新建对话页（故障闪烁爆发帧）
> 每 6.8 秒触发 4 次故障爆发：**8 层横向切片撕裂** + **全息青/警示红双色 RGB 鬼影分离** + 斜切抖动、电压闪烁与同步背景撕裂条。

![New Chat Glitch Burst Preview](docs/preview-home-glitch.webp)

### 3. 对话页（纯净无壁纸 · 零额外开销）
> - **零壁纸 / 零显存开销**：曜石黑 **`#080B10`** 纯净底色搭配去灰提纯的深空蓝卡片/输入框 **`#0B2034`**，滚动、输入与代码高亮完全原生流畅。
> - **双色强调分工**：链接 **全息青 `#37E8F5`**（对卡片 `11.0:1`），行内代码与主按钮 **电光黄 `#E9FD38`**（对卡片 `14.6:1`），关键字与报错 **警示红 `#FF427D`**。

![Conversation View Preview](docs/preview-chat.webp)

---

## 配色方案 / Color Palette

| 角色 | 名称 | 色值 | 对 `#080B10` 对比度 | 对 `#0B2034` 对比度 |
| :--- | :--- | :--- | :---: | :---: |
| 主背景 | 曜石黑 | `#080B10` | — | — |
| 卡片 / 输入框 | 纯净深空蓝 | `#0B2034` | — | — |
| 侧边栏 | 深邃午夜蓝 | `#06111C` | — | — |
| 主按钮 / 行内代码 / 函数 | 电光黄 | `#E9FD38` | `17.43:1` | `14.62:1` |
| 链接 / 边框 / 字符串 | 全息青 | `#37E8F5` | `13.16:1` | `11.04:1` |
| 错误 / 关键字 / 警示 | 警示红 | `#FF427D` | `5.94:1` | `4.98:1` |
| 正文 | 冰雾白 | `#E4F2F7` | `17.21:1` | `14.44:1` |

---

## 资源规格 / Asset Budget

| 文件 | 体积 | 说明 |
| :--- | :---: | :--- |
| `assets/home-night-city.svg` | `433.6 KiB` | `1760×990` 预烘焙 WebP + 预烘焙鬼影/光晕 + 纯 `steps()` 故障闪烁（`0` 滤镜 / `0` 连续动画） |
| `assets/logo.png` | `9.1 KiB` | 插件图标 (`256×256`) |
| `themes/cyberpunk-night-city.json` | `1.3 KiB` | 主题配色、代码高亮与壁纸配置（无对话页壁纸） |

---

### 性能实测（Chrome Metal GPU，`1440×860` 稳态 5 秒）

| 页面 / 版本 | 平均总 CPU | GPU 进程 | 渲染进程 | 峰值 CPU | 内存 RSS |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 纯色底（等同无主题） | `0.1%` | `0.0%` | `0.0%` | `0.4%` | `600.6 MiB` |
| 优化前首页（`v6.0.0`） | `17.8%` | `11.2%` | `6.4%` | `18.9%` | `653.6 MiB` |
| **优化后首页（`v6.1.0`）** | **`3.1%`（↓ 83%）** | **`1.0%`（↓ 91%）** | **`2.0%`（↓ 69%）** | **`7.7%`（↓ 59%）** | **`639.8 MiB`** |

---

## 安装与启用 / Installation

### 方式一：克隆到 Antigravity 插件目录

```bash
git clone https://github.com/tiann-lee/cyberpunk-night-city.git ~/.gemini/config/plugins/cyberpunk-night-city
```

### 方式二：手动复制

下载仓库并放入 `~/.gemini/config/plugins/cyberpunk-night-city/`，确保目录包含 `plugin.json`、`themes/` 与 `assets/`。

### 应用主题

1. 在 Antigravity 插件管理 / 自定义页面打开 **Cyberpunk // Night City**，点击 **Themes** 卡片上的 **Apply**。
2. 新建对话即可看到故障闪烁 Logo，对话页为纯净无壁纸高对比暗色界面。
3. 随时可在 **Settings > Appearance > Preset** 切换或恢复 `Default`。

---

## 致谢与版权说明 / Notice

本仓库中的主题配置、SVG 动效编排、图标与预览截图均由本项目制作。原壁纸底图与参考 Logo 版权归各自原作者/权利方所有；本仓库仅作为个人桌面主题分享使用。
