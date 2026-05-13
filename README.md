# Claudian + DeepSeek V4 配置指南

> 将 Claude Code 嵌入 Obsidian，通过 DeepSeek V4 API 驱动，无需 Anthropic 订阅。
> 成本约 **$1/小时** 高强度使用，支持 **百万 token 上下文**。

[![GitHub](https://img.shields.io/badge/Claudian-v2.0.14-blue)](https://github.com/YishenTu/claudian)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](./LICENSE)

## 背景

2026年4月，DeepSeek 发布 V4 模型，在 SWE-bench 上达到 80.6% 的准确率（仅比 Claude Opus 4.6 低 0.2 个百分点），而成本仅为 **1/7**。同月，DeepSeek 提供了 **Anthropic API 兼容接口**，这意味着：

- Claude Code CLI 无需修改即可直连 DeepSeek
- Obsidian 上的 Claudian 插件可通过 8 个环境变量无缝切换
- 子自动分层（Pro 主模型 + Flash 子模型）可节省 60-80% 费用

## 快速开始

```bash
# 1. 安装 Claude Code CLI
npm install -g @anthropic-ai/claude-code

# 2. 安装 Obsidian 插件
# 通过 BRAT 添加：https://github.com/YishenTu/claudian

# 3. 配置环境变量（见配置教程）
```

[📖 完整配置教程 →](./docs/guide.md)

## 特性

- **Obsidian 原生集成** — 在笔记中直接与 AI 对话，无需切换窗口
- **百万上下文** — `[1m]` 后缀解锁 DeepSeek V4 的 1M token 上下文窗口
- **智能费用分层** — 主模型用 Pro，文件读取/搜索等低开销调用自动路由到 Flash
- **完全离线配置** — 环境变量本地存储，不依赖第三方中间件
- **低成本** — 高强度编程约 $1/小时 vs Opus $3-5/小时

## 文件结构

```
├── README.md              # 本文件
├── docs/
│   ├── guide.md           # 完整配置教程
│   ├── troubleshooting.md # 常见问题与排错
│   └── faq.md             # 深度问答
└── LICENSE
```

## 前提条件

| 组件 | 版本要求 |
|------|---------|
| Obsidian | >= v1.7.2（桌面端） |
| Claude Code CLI | >= 2.x |
| DeepSeek API Key | [platform.deepseek.com](https://platform.deepseek.com) 获取 |

## 相关资源

- [Claudian 插件](https://github.com/YishenTu/claudian) — Obsidian 上嵌入 AI 代理
- [DeepSeek API 文档](https://api-docs.deepseek.com/guides/coding_agents) — 官方 Anthropic 兼容接口说明
- [cc Switch](https://findskill.ai/blog/deepseek-v4-claude-code-tutorial/) — 带 UI 的 Claude Code 提供商切换器

## License

MIT
