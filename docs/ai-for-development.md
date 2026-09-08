# AI for Development · 软件与工具开发

[返回主页](../README.md) · [生活与学习](./ai-for-life.md) · [科研与工程](./ai-for-project.md)

把需求做成可以反复使用的软件，是我连接另外两条主线的方式。我使用 AI 辅助开发，也关注接口、数据边界、异常处理、发布和维护。

## 公开的软件项目

| 项目 | 解决的问题与开发工作 |
| --- | --- |
| [Sovereign AI Memory](https://github.com/geekhuashan/sovereign-ai-memory) | 跨 Codex、Claude Code 与 Grok CLI 检索本地会话，导出带引用的 Markdown 上下文。Python CLI、SQLite FTS5，当前为 v0.1.0 Alpha；提供合成演示和安装包。 |
| [一手一懂 · 围棋练习室](https://github.com/geekhuashan/go-coach) | 初学者做题与 9 / 19 路对弈，支持可选 KataGo 和中文 AI 讲解。规则反馈与模型解释分开。 |
| [Get → Obsidian](https://github.com/geekhuashan/get-to-obsidian) | 让笔记与附件在不同工具之间迁移。包括 Obsidian 插件、导入与同步、附件处理、设置与发布。 |
| [Bob 上下文词卡](https://github.com/geekhuashan/bob-context-anki) | 为词汇保留原句与使用场景。包括 Bob 插件、词汇选择、上下文处理和 AnkiConnect 集成。 |
| [Flomo → Obsidian](https://github.com/geekhuashan/flomo-to-obsidian) | 让随手记录进入长期知识库。在社区项目基础上改进同步、附件与使用体验。 |
| [Folder2Podcast](https://github.com/geekhuashan/folder2podcast) | 为本地音频提供统一的订阅与收听入口。探索社区 Fork，理解文件目录到播客 RSS 的组织方式。 |

Bob 词卡由 [robbinhan/bob-anki](https://github.com/robbinhan/bob-anki) 派生，Flomo 插件基于 [jia6y/flomo-to-obsidian](https://github.com/jia6y/flomo-to-obsidian)，Folder2Podcast 来自 [yaotutu/folder2podcast](https://github.com/yaotutu/folder2podcast)。具体来源与许可见各仓库。

## 其他应用与工具实践

| 方向 | 已有实践与公开入口 |
| --- | --- |
| Web 应用 | 持续维护基于 Next.js / React 的[个人站点](https://www.geekhuashan.com)，并开发自用的学习应用。 |
| AI Agent | [从零搭一个最小 Agent](https://www.geekhuashan.com/blog/minimal-agent-tool-use)，理解模型、工具 Schema 和上下文怎样组成执行过程。 |
| 跨设备工具 | [远程打字遥控器](https://www.geekhuashan.com/blog/remote-text-injector)，从交互需求走到服务、系统接口和运行维护。 |
| 知识工具 | 开发笔记插件，并公开本地 AI 会话检索的通用核心；个人资料、运行配置和自用集成保持私有。 |

## 我关注完整的开发过程

1. **明确需求**：描述真实使用中的障碍，确定工具应该完成的事情。
2. **实现功能**：选择合适的界面、接口和数据结构，用小范围实现验证思路。
3. **检查边界**：处理文件、配置、权限、失败情况和外部依赖。
4. **交付与维护**：补充说明、构建发布，并根据实际反馈继续改进。

常用工具包括 Python、TypeScript / JavaScript、React、Next.js、FastAPI、Git、Docker 和命令行。具体技术栈以各项目的代码和说明为准。

## 早期实践存档

- [定制 Hugo 主题](https://github.com/geekhuashan/geekhuashan-hugo-theme)：个人站点的样式与内容呈现探索，已归档。
- [Hugo GA4 Pageviews](https://github.com/geekhuashan/hugo-ga4-pageviews)：基于 Cloudflare Workers 的页面访问量接口，已归档。

这些存档保留了不同阶段的尝试；正在展示和维护的方向以主页为准。
