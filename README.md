# Cyberpunk // Night City

**把你的 Antigravity 接入夜之城神经链路。**  
*A high-craft cyberpunk dark UI theme plugin for Google Antigravity.*

基于 **60fps 纯 SVG + CSS 动效与高清 WebP 内嵌**打造的赛博朋克主题插件（严守单 SVG `<= 512 KiB` 与 `@media (prefers-reduced-motion: reduce)` 规范），兼顾浓烈赛博氛围与长对话护眼阅读体验。

---

## 实机预览 / Screenshots

### 1. 新建对话页（常态 + Kiroshi 六边形全息扫描）
> 顶部悬浮原版 **Cyberpunk Edgerunners 2077** 透明底 Logo，搭配双线激光前沿（全息青核心 + 电光黄虚线刻度）、沿线滑动光斑、六边形力场拖尾网格与景深斜向霓虹细雨。

![New Chat Kiroshi Scan Preview](docs/preview-home-scan.webp)

### 2. 新建对话页（故障闪烁爆发帧）
> 每 6.8 秒触发 4 次故障爆发：**8 层横向切片撕裂** + **全息青/警示红双色 RGB 鬼影分离** + 同步电压闪烁与背景横向撕裂色块。

![New Chat Glitch Burst Preview](docs/preview-home-glitch.webp)

### 3. 对话页（左亮流光 · 中暗护眼 · 右通透霓虹）
> - **左侧与右侧完全无遮罩**：左侧 `36px + 180px` 双层大小网格搭配错相流动的全息青/电光黄流光与呼吸节点；右侧天际线通透锐利。
> - **中央平滑阅读遮罩**：11 段缓入缓出曲线的深海蓝 **`#071320`** 遮罩，搭配去灰提纯的深空蓝卡片/输入框 **`#0B2034`**，无气泡正文对比度极佳、久看不累。
> - **双色强调分工**：链接 **全息青 `#37E8F5`**（对卡片 `11.0:1`），行内代码与主按钮 **电光黄 `#E9FD38`**（对卡片 `14.6:1`）。

![Conversation View Preview](docs/preview-chat.webp)

### 4. 右侧 3D 透视电视屏细节特写（2x）
> 放大逐角校准了 5 块屏幕的**真实 4 角透视梯形多边形**（右上竖屏、右下巨幕、中下斜屏、远景塔楼粉屏、底部青色入口屏），所有光晕、边框呼吸、刷新闪烁与斜向玻璃 OLED 光波全部严格裁剪贴合于各自屏幕倾角内；后方探照灯带雾化模糊柔边。

![Perspective-Locked TV Screens Close-up](docs/preview-tv-closeup.webp)

---

## 配色方案 / Color Palette

| 角色 | 名称 | 色值 | 对 `#080B10` 对比度 | 对 `#0B2034` 对比度 |
| :--- | :--- | :--- | :---: | :---: |
| 主背景 | 曜石黑 | `#080B10` | — | — |
| 卡片 / 输入框 | 纯净深空蓝 | `#0B2034` | — | — |
| 侧边栏 | 深邃午夜蓝 | `#06111C` | — | — |
| 阅读区柔光遮罩 | 深海蓝 | `#071320` | — | — |
| 主按钮 / 行内代码 / 函数 | 电光黄 | `#E9FD38` | `17.43:1` | `14.62:1` |
| 链接 / 边框 / 字符串 | 全息青 | `#37E8F5` | `13.16:1` | `11.04:1` |
| 错误 / 关键字 / 霓虹警示 | 警示红 | `#FF427D` | `5.94:1` | `4.98:1` |
| 正文 | 冰雾白 | `#E4F2F7` | `17.21:1` | `14.44:1` |

---

## 资源规格 / Asset Budget

| 文件 | 体积 | 说明 |
| :--- | :---: | :--- |
| `assets/home-night-city.svg` | `445.3 KiB` | `1760×990` WebP 底图 + PNG128 透明 Logo + Kiroshi 扫描 + 8 层切片故障 |
| `assets/chat-neon-skyline.svg` | `151.9 KiB` | 满分辨率 `1952×1216` WebP 底图 + 5 块 3D 透视电视屏 + 双层流光网格 + `#071320` 渐变遮罩 |
| `assets/logo.png` | `9.1 KiB` | 插件图标 (`256×256`) |
| `themes/cyberpunk-night-city.json` | `1.5 KiB` | 主题配色、代码高亮与壁纸配置 |

> 所有动画均为原生 CSS `@keyframes`（60fps），并内置 `@media (prefers-reduced-motion: reduce)` 自动静止降级。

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
2. 新建对话即可看到故障闪烁 Logo 与 Kiroshi 扫描，进入对话页即可看到霓虹天际线与流光网格。
3. 随时可在 **Settings > Appearance > Preset** 切换或恢复 `Default`；如需极致纯文字阅读，可开启 **Strong contrast** 自动叠加背景柔化层。

---

## 致谢与版权说明 / Notice

本仓库中的主题配置、SVG 动效编排、透视屏幕贴合、图标与预览截图均由本项目制作。原壁纸底图与参考 Logo 版权归各自原作者/权利方所有；本仓库仅作为个人桌面主题分享使用。
