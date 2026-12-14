# Game-Utopia · 绿洲"云上线"纪念日

《头号玩家》(Ready Player One) 粉丝致敬项目 —— 一个**纯前端、零后端、单文件**的纪念体验门户，用现实世界的网页提前庆祝电影里 2045 年上线的虚拟世界「绿洲」(OASIS)。

> "Not really... Emm... but... maybe The Future."

**在线体验**：https://sakura-aurora.github.io/Game-Utopia/

---

## 这是什么

一个粉丝出于热爱创作的非官方、非商业性二次创作 / 戏仿页面，属于文化评论与讨论范畴的**转换性使用**。页面不收集任何数据，不设置 Cookie，不加载追踪器，全部逻辑在浏览器本地运行。

**它不是什么**：不是游戏本体，不是官方宣发，不是 VR 应用，不提供任何真实「绿洲」客户端下载。页面刻意用"云版本""想象力即通行证"这类自嘲说法点明这一点。

进入页面会先看到法律免责声明，需点击「我理解并同意」后才会显示正文。

## 核心功能

| 模块 | 说明 |
|---|---|
| 双倒计时 | 预告发布日期写定为 2025-12-08；主倒计时指向电影设定的 **2045-12-08**（绿洲正式上线日） |
| 全球彩蛋等待游戏 | 拖动滑块在 2025-12-08 ~ 2045-12-08 之间猜一个发布日期，点击「锁定我的选择」提交，状态保存在本地 |
| 全球粉丝心声 | 6 条跨 6 个国家的虚构感言卡片，点击卡片可调用浏览器语音合成朗读 |
| 今日为何特别 | 科普绿洲设定与现实时间线的关系 |
| 绿洲"云功能"清单 | 现实增强模式、社交能量站、每日任务系统、虚拟成就墙、彩蛋探索协议等玩笑式功能说明 |
| 100% 安全保证 | 无数据收集 / 无追踪器 / 纯静态 / 无 Cookie / 开源可验证 / HTTPS |
| 探索指南 | 彩蛋狩猎、现实任务、社交分享、时间旅行、全球游戏五条参与路径 |
| 每日任务系统 | 随机派发一条"现实任务"，可完成或跳过，进度写入 localStorage |
| 访问密钥生成 | 本地生成一张「现实玩家卡片」式访问密钥，无网络请求 |
| 分享体系 | 微信 / 微博 / Twitter / 复制链接；另提供一张已内嵌二维码的静态分享图，可下载后发朋友圈 |
| 隐藏彩蛋 | 页面藏有未公开的触发点，命中后播放粒子特效、庆祝动画与音效 |
| 无障碍 | 42 处 `aria-label`、键盘可操作的卡片、`prefers-reduced-motion` 降级 |

### 本地存储键位

所有玩家状态只存在浏览器本地，不经过任何服务器：

```
disclaimerAccepted    免责声明是否已同意
playerHasGuessed      是否已锁定猜测
playerGuessDate       玩家猜测的发布日期
globalGuesses         累计猜测次数（本地计数）
oasisDailyTasks       每日任务进度
```

清空站点数据即可重置全部状态。

## 技术实现

- **纯静态单页**：全部结构、样式、脚本内联在 `index.html` 中，无构建流程、无依赖安装，双击即可打开
- **Canvas 视觉层**：星空背景 + 代码雨（Matrix rain），配合 `requestAnimationFrame` 驱动
- **霓虹赛博风格**：CSS 自定义变量统一配色，字体 Orbitron + Exo 2
- **Web Speech API**：`speechSynthesis` 朗读粉丝心声，自动优先选择中文语音，浏览器不支持时静默降级
- **Web Audio API**：锁定猜测、彩蛋触发时的合成音效，无音频文件依赖
- **性能自适应**：`detectPerformance()` 检测设备能力，低性能设备自动降低粒子与动画密度
- **外部依赖仅两处 CDN**：Google Fonts（Orbitron / Exo 2）与 Font Awesome 6.4.0。二者均只影响字体与图标，断网时页面功能不受影响

## 项目结构

```
Game-Utopia/
├── index.html          # 全部页面内容（HTML + CSS + JS 内联，约 187 KB）
├── README.md           # 本项目说明
├── 头号玩家.jpg         # 电影海报素材
└── 绿洲分享图.jpg       # 内嵌二维码的分享长图
```

## 本地运行

无需安装任何环境，两种方式任选：

```bash
# 方式一：直接打开
open index.html          # macOS
start index.html         # Windows

# 方式二：起一个本地静态服务（推荐，避免个别浏览器对本地文件的限制）
python3 -m http.server 8000
# 然后访问 http://localhost:8000
```

## 已知待修复

1. 页脚「查看项目仓库」链接仍是占位符 `https://github.com/yourusername/oasis-tribute`，未指向本仓库。
2. `og:url` 与 `og:image` 仍为 `example.com` 占位值，导致分享到社交平台时没有预览图。
3. 页面上的「全球参与者 1,247,891 人」为展示型固定文案，并非真实统计；本项目没有任何后端，也不打算收集这类数据。

欢迎提交 Issue 或 PR 一起修掉。

## 版权与免责声明

- 本项目为**非官方、非商业性**粉丝致敬 / 戏仿作品，与电影官方宣发方无任何从属、代言或误导关系，绝无侵权意图。
- 影片名称、角色、情节、虚拟世界「绿洲」(OASIS) 及相关知识产权（含版权、商标）均归原作者 Ernest Cline、Warner Bros. Entertainment Inc. 及其他合法权利人所有。
- 页面的设计、代码、创意及原创内容归本项目作者所有。**未声明开源许可证，保留所有权利**；未经作者明确书面许可，不得复制、转载、篡改或用于任何商业用途。
- 若权利人认为本页面内容构成侵权，请通过下方邮箱联系，将第一时间下架处理。

关于二次创作与合理使用的法律讨论，可参考[国家知识产权局《二创别人的作品属于侵权吗？》](https://www.cnipa.gov.cn/art/2023/4/26/art_66_186455.html)。

## 联系

- 邮箱：2587676840@qq.com
- 仓库：https://github.com/Sakura-Aurora/Game-Utopia
- 在线页面：https://sakura-aurora.github.io/Game-Utopia/

---

## English Summary

**Game-Utopia** is an unofficial, non-commercial fan tribute to *Ready Player One*, built as a single self-contained `index.html` with no backend, no cookies, and no tracking. It counts down to the in-universe OASIS launch date (2045-12-08), hosts a "global easter-egg waiting game" where visitors guess a release date, reads fan messages aloud via the Web Speech API, and hides a secret easter egg triggered by particle and sound effects.

All five referenced film titles, characters, plots, the virtual world "OASIS", and related intellectual property belong to their respective owners — Ernest Cline, Warner Bros. Entertainment Inc., and other rightful holders. This project is a transformative, non-commercial fan work for cultural commentary, with no affiliation or endorsement by the official rights holders.

**No open-source license is declared — all rights reserved.** The code is public for viewing and discussion only; copying, redistribution, modification, or commercial use requires explicit written permission from the author.

Live demo: https://sakura-aurora.github.io/Game-Utopia/
Contact: 2587676840@qq.com
