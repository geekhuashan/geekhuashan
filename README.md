<p align="center">
  <img src="./assets/banner.png" alt="烧瓶、笔记本与电脑：在生活、科学和软件之间持续探索" width="100%" />
</p>

<h1 align="center">你好，我是花衫 👋</h1>

<p align="center">
  <strong>把 AI 用进生活、专业项目与软件开发。</strong><br />
  <sub>AI for Life · AI for Project · AI for Development</sub>
</p>

<p align="center">
  <a href="https://www.geekhuashan.com">博客 · 原子比特之间</a>
  &nbsp; / &nbsp;
  <a href="#我的三条主线">实践方向</a>
  &nbsp; / &nbsp;
  <a href="#能力与公开实践">能力与案例</a>
  &nbsp; / &nbsp;
  <a href="#公开的软件项目">软件项目</a>
</p>

---

**有配方与实验室背景，能够借助 AI 和软件，把实验数据与工作流程做成可重复使用工具的人。**

我习惯从真实需求出发，和 AI 一起拆解问题、连接工具、开发应用，再把使用中的反馈带回下一次改进。这里记录系统设计、数据处理、软件开发、部署维护和持续学习。

### 我的三条主线

| 方向与详细介绍 | 我在实践什么 |
| --- | --- |
| **🌿 AI for Life**<br>[生活与学习系统 →](./docs/ai-for-life.md) | 日常自动化、个人 AI 助手、知识管理、内容整理与英语学习。把分散的工具接进自己的生活流程。 |
| **🔬 AI for Project**<br>[科研与工程方法 →](./docs/ai-for-project.md) | 科研数据处理、图像分析、可视化与工程流程数字化。用专业知识定义问题，用代码辅助分析和表达。 |
| **🛠️ AI for Development**<br>[软件与工具开发 →](./docs/ai-for-development.md) | 插件、Web 应用、API 与命令行工具。从需求、实现到发布维护，做成可以反复使用的软件。 |

这三条线经常相互连接：生活和专业场景提出问题，开发把方法做成工具，使用与学习再推动下一轮改进。

### 能力与公开实践

| 能力 | 可以查看的实践 |
| --- | --- |
| **跨 AI 对话检索与上下文** | 从本地会话找回讨论，把带出处的背景交给下一次工作：[Sovereign AI Memory](https://github.com/geekhuashan/sovereign-ai-memory)（Alpha） |
| **AI Agent 与工作流集成** | 把工具调用、任务调度与内容处理串起来：[个人 AI 自动化系统的阶段实践](https://www.geekhuashan.com/blog/openclaw-personal-ai-automation) |
| **理解并实现 Agent 的基本结构** | 从小例子理解模型、工具和上下文怎样配合：[从零搭一个最小 Agent](https://www.geekhuashan.com/blog/minimal-agent-tool-use) |
| **科学与工程问题的数字化** | 梳理硬件、数据和决策之间的关系：[实验室自动化的三层楼](https://www.geekhuashan.com/blog/lab-automation-ai-layer) |
| **原生 Android 应用** | 从界面、同步到签名发布和应用内更新，独立做完并持续维护一款自己每天在用的阅读器：[ReedFlow](https://github.com/geekhuashan/reedflow)（Beta） |
| **完整应用与跨设备工具** | 从使用障碍出发，设计交互、服务和运行方式：[远程打字遥控器](https://www.geekhuashan.com/blog/remote-text-injector) |
| **知识与内容系统** | 把笔记、文章和个人作品组织成持续更新的站点：[原子比特之间](https://www.geekhuashan.com) |
| **插件开发与社区协作** | 数据导入、上下文词卡、同步与 RSS：见下方项目与来源说明 |

科研方向公开展示通用方法与已发布文章；具体工作项目、原始数据和内部实现保持私有。

### 公开的软件项目

最近在做 Android 原生 RSS 阅读器 ReedFlow，同时打磨跨 AI 的本地记忆检索，并继续维护笔记迁移、英语词卡与围棋练习工具。

<table>
<tr>
<td colspan="2" valign="top">
<h3>📰 ReedFlow · Android RSS 阅读器</h3>
<p>在 Android 上一直没找到读起来舒服的 RSS 阅读器，就自己做了一款：受 Reeder 启发的安静排版，内置 Readwise Reader，星标文章顺手存进稍后读。</p>
<p>
  <img src="https://raw.githubusercontent.com/geekhuashan/reedflow/main/docs/screenshots/01-timeline.png" width="150" alt="ReedFlow 文章列表" />
  <img src="https://raw.githubusercontent.com/geekhuashan/reedflow/main/docs/screenshots/02-reader.png" width="150" alt="ReedFlow 中文正文" />
  <img src="https://raw.githubusercontent.com/geekhuashan/reedflow/main/docs/screenshots/03-reader-dark.png" width="150" alt="ReedFlow 深色正文" />
</p>
<p><sub>Kotlin · Jetpack Compose · Miniflux / Feedbin / Inoreader / Readwise · Beta</sub></p>
<p><a href="https://github.com/geekhuashan/reedflow">查看源码 →</a> · <a href="https://github.com/geekhuashan/reedflow/releases/latest">下载 APK</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>🧠 Sovereign AI Memory</h3>
<p>在 Codex、Claude Code 与 Grok CLI 的本地对话中找回讨论，生成带来源引用的 Markdown 上下文。</p>
<p><sub>Python CLI · SQLite 全文检索 · 本地优先 · v0.1.0 Alpha</sub></p>
<p><a href="https://github.com/geekhuashan/sovereign-ai-memory">查看源码 →</a> · <a href="https://github.com/geekhuashan/sovereign-ai-memory/releases/tag/v0.1.0">安装与版本</a></p>
</td>
<td width="50%" valign="top">
<h3>⚫ 一手一懂 · 围棋练习室</h3>
<p>面向初学者的中文围棋练习工具，把做题、对弈和可选的 AI 讲解放在同一个界面。</p>
<p><sub>围棋学习 · 9 / 19 路棋盘 · 可选 KataGo</sub></p>
<p><a href="https://github.com/geekhuashan/go-coach">查看源码 →</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>📓 Get 笔记 → Obsidian</h3>
<p>把 Get 笔记与附件导入 Obsidian，继续整理、检索和使用自己的知识。</p>
<p><sub>笔记迁移 · 增量同步 · 附件处理</sub></p>
<p><a href="https://github.com/geekhuashan/get-to-obsidian">查看源码 →</a> · <a href="https://www.geekhuashan.com/blog/get-to-obsidian-importer">开发记录</a></p>
</td>
<td width="50%" valign="top">
<h3>🗂️ Bob 上下文词卡</h3>
<p>从正在读的英文句子中选一个词，把原句、释义和发音一起留进 Anki。</p>
<p><sub>英语学习 · 插件开发 · AnkiConnect</sub></p>
<p><a href="https://github.com/geekhuashan/bob-context-anki">查看源码 →</a></p>
</td>
</tr>
</table>

另外也保留了 [Folder2Podcast](https://github.com/geekhuashan/folder2podcast) 的社区 Fork，用于探索本地音频到播客 RSS 的流程。

<sub>代码来源与致谢：Bob 词卡由 <a href="https://github.com/robbinhan/bob-anki">robbinhan/bob-anki</a> 派生；Folder2Podcast 来自 <a href="https://github.com/yaotutu/folder2podcast">yaotutu/folder2podcast</a>。各仓库保留具体说明。</sub>

### 实践中使用的工具

- **数据与分析**：Python、pandas、NumPy、Jupyter、OpenCV、交互可视化。
- **应用与接口**：TypeScript / JavaScript、React、Next.js、FastAPI，Android 原生用 Kotlin 与 Jetpack Compose。
- **交付与协作**：Git、Docker、命令行、自动化脚本与 AI 编程工具。
- **知识与学习**：Obsidian、Anki、RSS，以及持续整理的学习笔记。

### 继续学习，也继续做

继续打磨 ReedFlow 的阅读体验和本地 AI 记忆的来源追溯，改进已经在使用的笔记和学习工具；同时补充机器学习与 AI4Science 的基础，练习英语，把有用的经验写下来。

我希望这里慢慢成为一份能看见过程的实践记录：做了什么，为什么这样做，哪里还可以更好。

<p align="center">
  <a href="https://www.geekhuashan.com"><strong>在原子与比特之间，保持好奇。</strong></a>
</p>
