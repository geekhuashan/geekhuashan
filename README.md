<p align="center">
  <img src="./assets/banner.png" alt="烧瓶、笔记本与电脑：在生活、科学和软件之间持续探索" width="100%" />
</p>

<h1 align="center">你好，我是花衫 👋</h1>

<p align="center">
  <strong>配方化学出身，用 AI 和软件解决实验室和生活里反复出现的问题。</strong><br />
  <sub><a href="./docs/ai-for-project.md">AI for Project</a> · <a href="./docs/ai-for-development.md">AI for Development</a> · <a href="./docs/ai-for-life.md">AI for Life</a></sub>
</p>

<p align="center">
  <a href="https://www.geekhuashan.com">博客 · 原子比特之间</a>
  &nbsp; / &nbsp;
  <a href="#正在做的项目">项目</a>
  &nbsp; / &nbsp;
  <a href="#写过的文章">文章</a>
  &nbsp; / &nbsp;
  <a href="#english">English</a>
</p>

---

- 🧪 **本行是配方研发。** 应用化学硕士，多年在高通量实验室做配方：表面活性剂、乳液与消泡剂、稳定性研究和 DOE，也参与过实验室自动化设备的需求、供应商协作与验证。工作项目和数据不公开，方法写在博客里：[混料设计与 DOE](https://www.geekhuashan.com/blog/doe-mixture-design) · [实验室自动化的三层楼](https://www.geekhuashan.com/blog/lab-automation-ai-layer)。
- 🛠️ **也在做软件。** 从自己真实遇到的问题出发，和 AI 编程助手协作：我定需求、做设计取舍、测试和发布，做成每天在用的 App、插件和命令行工具。
- 🔭 **最关心的交叉点：** 化学 × 实验室自动化 × AI × 软件；正在补机器学习与 AI4Science 的基础。

### 正在做的项目

<table>
<tr>
<td colspan="2" valign="top">
<p><strong>📰 <a href="https://github.com/geekhuashan/reedflow">ReedFlow</a> · Android RSS 阅读器</strong></p>
<p>在 Android 上一直没找到读起来舒服的 RSS 阅读器，就自己做了一款：受 Reeder 启发的安静排版，内置 Readwise Reader，星标的文章顺手存进稍后读，没网时先排队、联网后补发。</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/geekhuashan/reedflow/main/docs/screenshots/01-timeline.png" width="150" alt="ReedFlow 文章列表" />
  <img src="https://raw.githubusercontent.com/geekhuashan/reedflow/main/docs/screenshots/02-reader.png" width="150" alt="ReedFlow 中文正文" />
  <img src="https://raw.githubusercontent.com/geekhuashan/reedflow/main/docs/screenshots/03-reader-dark.png" width="150" alt="ReedFlow 深色正文" />
</p>
<p><sub>Kotlin · Jetpack Compose · Miniflux / Feedbin / Inoreader / Readwise · Beta</sub></p>
<p><a href="https://github.com/geekhuashan/reedflow/releases/latest">下载 APK →</a></p>
</td>
</tr>
<tr>
<td colspan="2" valign="top">
<p><strong>⚫ <a href="https://github.com/geekhuashan/go-coach">一手一懂 · Go Coach</a> · 给初学者的中文围棋练习室</strong></p>
<p>白棋救了左边，黑棋下一手下在哪儿？点图打开试玩，选第 4 关「双打吃」，试着在 D9 落子。白棋会自己应手，你来找出右边白子最后一口气。</p>
<p align="center">
  <a href="https://geekhuashan.github.io/go-coach/"><img src="https://raw.githubusercontent.com/geekhuashan/go-coach/main/docs/double-atari.png" width="640" alt="一手一懂第 4 关，白棋应在 B9，轮到黑棋。Open the no-login demo to try a double atari." /></a>
</p>
<p>从数气到征吃，35 道原创题可以直接试玩。登录后可跨设备接着练，或在 9 路和 19 路棋盘上试试六档真人风格陪练。KataGo 陪练和深度分析用自己的设备计算。</p>
<p><strong><a href="https://go.huashan.app/">在线练习 · go.huashan.app</a></strong> · <a href="https://geekhuashan.github.io/go-coach/">免登录试玩</a> · <a href="https://github.com/geekhuashan/go-coach/blob/main/README.en.md">English guide</a></p>
</td>
</tr>
<tr>
<td colspan="2" valign="top">
<p><strong>🧠 <a href="https://github.com/geekhuashan/sovereign-ai-memory">Sovereign AI Memory</a></strong></p>
<p>在 Codex、Claude Code、Grok 之间换着用，讨论过的决定散在各处。它在本机检索这些对话，导出带出处的上下文，交给下一次工作。</p>
<p><sub>Python CLI · SQLite 全文检索 · 本地优先 · v0.1.0 Alpha</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<p><strong>📓 <a href="https://github.com/geekhuashan/get-to-obsidian">Get 笔记 → Obsidian</a></strong></p>
<p>随手记在 Get 笔记里的内容，想放回 Obsidian 继续链接和检索。插件负责增量同步、识别修改过的笔记、导入附件。</p>
<p><sub>Obsidian 插件 · TypeScript · 增量同步</sub></p>
<p><a href="https://www.geekhuashan.com/blog/get-to-obsidian-importer">开发记录 →</a></p>
</td>
<td width="50%" valign="top">
<p><strong>🎙️ <a href="https://github.com/geekhuashan/voice-bridge">随声输入 · Voice Bridge</a></strong></p>
<p>在远程桌面里打长句很累。用手机输入法听写，文字直接粘贴到 Mac 当前光标；服务只依赖 Python 标准库，润色可选。</p>
<p><sub>Python · 手机网页 / PWA · 自托管</sub></p>
<p><a href="https://www.geekhuashan.com/blog/remote-text-injector">开发记录 →</a></p>
</td>
</tr>
</table>

也在维护 [Bob 上下文词卡](https://github.com/geekhuashan/bob-context-anki)（从英文原句里选词做 Anki 卡，派生自 [robbinhan/bob-anki](https://github.com/robbinhan/bob-anki)）和 [Folder2Podcast](https://github.com/geekhuashan/folder2podcast)（把本地音频变成播客订阅，社区 Fork，来自 [yaotutu/folder2podcast](https://github.com/yaotutu/folder2podcast)）。

### 写过的文章

| 主题 | 文章 |
| --- | --- |
| 🧪 配方实验 | [DOE 到底在设计什么？从 64 个洗衣液配方条件讲混料设计](https://www.geekhuashan.com/blog/doe-mixture-design) · [实验室自动化的三层楼：硬件、数据、决策](https://www.geekhuashan.com/blog/lab-automation-ai-layer) · [读《事实》：配方实验室里的 4 个修正](https://www.geekhuashan.com/blog/fact-book-reading-notes) |
| 🤖 AI Agent | [从零搭一个最小 Agent](https://www.geekhuashan.com/blog/minimal-agent-tool-use) · [用 OpenClaw 搭一套个人 AI 自动化系统](https://www.geekhuashan.com/blog/openclaw-personal-ai-automation) |
| 🏠 自托管 | [只用浏览器回到我的 Mac：RustDesk 自建](https://www.geekhuashan.com/blog/rustdesk-web-client-mac) · [Surge / FlClash 内置 Tailscale 三端实战](https://www.geekhuashan.com/blog/tailnet-integration-runbook) |

更多在 [原子比特之间](https://www.geekhuashan.com)，大部分文章有中英两版。

### 常用工具

- **数据与脚本**：Python（pandas、NumPy、Jupyter、OpenCV）
- **应用与服务**：TypeScript / React / Next.js · Kotlin / Jetpack Compose · FastAPI
- **工程与协作**：Git · Docker · 命令行 · Codex、Claude Code 等 AI 编程助手

<p align="center">
  <a href="https://www.geekhuashan.com"><strong>在原子与比特之间，保持好奇。</strong></a>
</p>

---

### English

Formulation chemist by training (MSc, Applied Chemistry). I work in a high-throughput lab on surfactants, emulsions, defoamers, stability studies and DOE, and have taken part in lab automation projects (user requirements, vendor collaboration and validation). My focus is where **chemistry, lab automation, AI and software** meet. I also build software with AI coding assistants: I define the problem, make the design calls, test, and ship.

- **[ReedFlow](https://github.com/geekhuashan/reedflow)**: a calm, Reeder-inspired RSS reader for Android with Readwise Reader built in.
- **[Go Coach](https://github.com/geekhuashan/go-coach/blob/main/README.en.md)** helps beginners learn Go one move at a time. [Try 35 puzzles in Chinese](https://geekhuashan.github.io/go-coach/) without an account or [sign in on the web](https://go.huashan.app/) to sync progress and practice with KataGo on your device.
- **[Sovereign AI Memory](https://github.com/geekhuashan/sovereign-ai-memory)**: local search with cited context across Codex, Claude Code and Grok conversations.
- **[Get → Obsidian](https://github.com/geekhuashan/get-to-obsidian)** imports notes, and **[Voice Bridge](https://github.com/geekhuashan/voice-bridge)** brings phone dictation to a Mac.

Work projects and data stay private. I write about [DOE mixture design](https://www.geekhuashan.com/blog/doe-mixture-design), [lab automation](https://www.geekhuashan.com/blog/lab-automation-ai-layer) and AI tools at [geekhuashan.com](https://www.geekhuashan.com), mostly in both Chinese and English.
