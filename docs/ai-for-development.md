# AI for Development · 软件与工具开发

[返回主页](../README.md) · [生活与学习](./ai-for-life.md) · [科研与工程](./ai-for-project.md)

把需求做成可以反复使用的软件，是我连接另外两条主线的方式。我和 AI 编程助手一起写代码：我负责弄清需求、做设计取舍、验证结果和发布维护，也关注接口、数据边界和出错时的处理。

## 公开的软件项目

| 项目 | 解决的问题与开发工作 |
| --- | --- |
| [ReedFlow](https://github.com/geekhuashan/reedflow) | 在 Android 上安静地读 RSS，并把想留的文章存进 Readwise Reader。Kotlin 与 Jetpack Compose 原生开发，接入 Miniflux、Feedbin、Inoreader 和 Readwise；离线排队补发、长文章后台解析、本机崩溃记录；签名发布并支持应用内更新，当前为 Beta。 |
| [Sovereign AI Memory](https://github.com/geekhuashan/sovereign-ai-memory) | 跨 Codex、Claude Code 与 Grok CLI 检索本地会话，导出带引用的 Markdown 上下文。Python CLI、SQLite FTS5，当前为 v0.1.0 Alpha；提供合成演示和安装包。 |
| [一手一懂 · 围棋练习室](https://github.com/geekhuashan/go-coach) | 初学者做题与 9 / 19 路对弈，每步给出对错、原因和棋盘标记，支持可选 KataGo 和中文 AI 讲解。规则判断与模型讲解分开。 |
| [Get → Obsidian](https://github.com/geekhuashan/get-to-obsidian) | 让笔记与附件在不同工具之间迁移。包括 Obsidian 插件、增量同步、修改检测、附件处理、设置与发布。 |
| [随声输入 · Voice Bridge](https://github.com/geekhuashan/voice-bridge) | 用手机输入法听写，把文字粘贴到 Mac 当前光标，适合远程桌面和长句输入。服务只依赖 Python 标准库，限制长度与频率、对重复消息去重，AI 润色默认关闭。 |
| [Bob 上下文词卡](https://github.com/geekhuashan/bob-context-anki) | 为词汇保留原句与使用场景。包括 Bob 插件、词汇选择、上下文处理和 AnkiConnect 集成。 |
| [Folder2Podcast](https://github.com/geekhuashan/folder2podcast) | 为本地音频提供统一的订阅与收听入口。探索社区 Fork，理解文件目录到播客 RSS 的组织方式。 |

Bob 词卡由 [robbinhan/bob-anki](https://github.com/robbinhan/bob-anki) 派生，Folder2Podcast 来自 [yaotutu/folder2podcast](https://github.com/yaotutu/folder2podcast)。具体来源与许可见各仓库。

## 其他应用与工具实践

| 方向 | 已有实践与公开入口 |
| --- | --- |
| Web 应用 | 持续维护基于 Next.js / React 的[个人站点](https://www.geekhuashan.com)，并开发自用的学习应用。 |
| AI Agent | [从零搭一个最小 Agent](https://www.geekhuashan.com/blog/minimal-agent-tool-use)，理解模型、工具 Schema 和上下文怎样组成执行过程。 |
| 自托管与远程访问 | [RustDesk 自建与网页端输入调优](https://www.geekhuashan.com/blog/rustdesk-web-client-mac)、[代理工具内置 Tailscale 的三端配置](https://www.geekhuashan.com/blog/tailnet-integration-runbook)、[把 NAS 改造成云游戏主机](https://www.geekhuashan.com/blog/fnos-nas-steam-cloud-gaming)。 |
| 知识工具 | 开发笔记插件，并公开本地 AI 会话检索的通用核心；个人资料、运行配置和自用集成保持私有。 |

## 我关注完整的开发过程

1. **明确需求**：描述真实使用中的障碍，确定工具应该完成的事情。
2. **先找已有做法**：先看开源社区里的类似实现，在它们基础上按自己的需求改，不重复造轮子。
3. **和 AI 一起实现**：把需求和边界讲清楚，让 AI 编程助手写代码，我负责设计取舍和读懂关键改动。
4. **检查边界**：处理文件、配置、权限、失败情况和外部依赖，用测试和真实设备验证。
5. **交付与维护**：补充说明、构建发布，并根据实际反馈继续改进。

常用工具包括 Python、TypeScript / JavaScript、React、Next.js、FastAPI、Kotlin 与 Jetpack Compose（Android）、Git、Docker 和命令行。具体技术栈以各项目的代码和说明为准。

## 早期实践存档

- [定制 Hugo 主题](https://github.com/geekhuashan/geekhuashan-hugo-theme)：个人站点的样式与内容呈现探索，已归档。
- [Hugo GA4 Pageviews](https://github.com/geekhuashan/hugo-ga4-pageviews)：基于 Cloudflare Workers 的页面访问量接口，已归档。

这些存档保留了不同阶段的尝试；正在展示和维护的方向以主页为准。
