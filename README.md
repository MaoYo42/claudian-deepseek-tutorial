<p align="center">
  <img src="https://img.shields.io/badge/Obsidian-7C3AED?style=for-the-badge&logo=obsidian&logoColor=white" />
  <img src="https://img.shields.io/badge/Claude_Code-000?style=for-the-badge&logo=claude&logoColor=white" />
  <img src="https://img.shields.io/badge/DeepSeek_V4-4F46E5?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjQiIGhlaWdodD0iMjQiIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48cGF0aCBkPSJNMTIgMkM2LjQ4IDIgMiA2LjQ4IDIgMTJzNC40OCAxMCAxMCAxMCAxMC00LjQ4IDEwLTEwUzE3LjUyIDIgMTIgMnptMCAxOGMtNC40MSAwLTgtMy41OS04LThzMy41OS04IDgtOCA4IDMuNTkgOCA4LTMuNTkgOC04IDh6IiBmaWxsPSJ3aGl0ZSIvPjwvc3ZnPg==&logoColor=white" />
  <br/>
  <img src="https://img.shields.io/github/stars/MaoYo42/claudian-deepseek-tutorial?style=social" />
  <img src="https://img.shields.io/github/v/release/YishenTu/claudian?label=Claudian%20version" />
  <img src="https://img.shields.io/badge/License-MIT-green" />
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen" />
</p>

<h1 align="center">🪐 Claudian + DeepSeek V4 配置指南</h1>

<p align="center">
  <strong>将 Claude Code 嵌入 Obsidian，通过 DeepSeek V4 API 驱动，无需 Anthropic 订阅。</strong><br/>
  成本约 <strong>$1/小时</strong> 高强度使用 · 支持 <strong>百万 token 上下文</strong> · 子模型 <strong>节省60-80%</strong> 费用
</p>

<p align="center">
  <a href="./docs/guide.md">📖 完整教程</a> ·
  <a href="./docs/troubleshooting.md">🔧 故障排错</a> ·
  <a href="./docs/faq.md">💬 深度问答</a>
</p>

---

## 为什么做这个

2026年4月，两件事彻底改变了 AI 编程的成本结构：

**① DeepSeek V4 发布** — SWE-bench 达到 80.6%（仅比 Claude Opus 4.6 低 0.2pt），但定价仅为 **1/7**：

| 模型 | SWE-bench | 输出价格 ($/M tokens) | 倍率 |
|------|-----------|---------------------|:----:|
| DeepSeek V4-Pro | 80.6% | $3.48 | **1× (基准)** |
| Claude Opus 4.6 | 80.8% | $25.00 | **7.2×** |
| DeepSeek V4-Flash | — | $0.28 | **1/12×** |

**② DeepSeek 提供 Anthropic 兼容接口** — 在 `/anthropic` 端点上实现了与 Anthropic SDK **完全一致** 的 REST API 规范。这意味着：

```
Claude Code CLI ⇢ api.deepseek.com/anthropic  ⇢ 无需任何代码修改 ✓
Claudian (Obsidian) ⇢ Claude Code ⇢ DeepSeek  ⇢ 8 行环境变量搞定 ✓
```

这个仓库整理了我们实际配置过程中的所有步骤、踩坑和优化技巧。

---

## 三分钟快速开始

```bash
# 1. 安装 Claude Code CLI
npm install -g @anthropic-ai/claude-code

# 2. 在 Obsidian 中通过 BRAT 安装 Claudian
#    BRAT → Add Beta Plugin → YishenTu/claudian

# 3. 配置 8 个环境变量
#    编辑 your-vault/.claudian/claudian-settings.json
#    或通过 Claudian 设置 → Environment → Shared Environment Variables
```

8 个必填环境变量：

```bash
ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic
ANTHROPIC_API_KEY=sk-your-deepseek-api-key
ANTHROPIC_MODEL=deepseek-v4-pro[1m]           # 主模型（[1m]=百万上下文）
ANTHROPIC_DEFAULT_OPUS_MODEL=deepseek-v4-pro[1m]
ANTHROPIC_DEFAULT_SONNET_MODEL=deepseek-v4-pro[1m]
ANTHROPIC_DEFAULT_HAIKU_MODEL=deepseek-v4-flash # 子模型（省费用）
CLAUDE_CODE_SUBAGENT_MODEL=deepseek-v4-flash     # 子代理（省费用）
CLAUDE_CODE_EFFORT_LEVEL=max                     # 充分发挥推理
```

> ⚠️ **关键陷阱**: Claudian UI 输入框可能截断长 API Key。推荐**直接编辑 JSON 文件**，详见[完整教程 →](./docs/guide.md#方法-a编辑-json推荐)

---

## 特性

| 特性 | 说明 |
|------|------|
| 🏠 **Obsidian 原生** | 在笔记中直接对话，无需切换窗口 |
| 🧠 **百万上下文** | `[1m]` 后缀解锁 DeepSeek V4 的 1M token 窗口 |
| 💰 **智能分层计费** | 主模型 V4-Pro，子模型 V4-Flash，省 60-80% |
| 🔒 **完全离线配置** | 环境变量本地存储，零中间件依赖 |
| ⚡ **低成本高强度** | $1/小时 vs Opus $5-7/小时 |
| 📚 **多文档覆盖** | 教程 + 排错 + FAQ，覆盖所有已知坑 |

---

## 真实费用数据

社区实测报告（来自 [findskill.ai](https://findskill.ai/blog/deepseek-v4-claude-code-tutorial/)）：

| 场景 | 模型 | 费用 | 数据来源 |
|------|------|:----:|:--------:|
| 高强度编程 1h | V4-Pro | **~$1** | @antirez |
| 全天安全分析 (412次调用) | V4-Pro | **$6.84** | @Tur24Tur |
| Android AOSP 代码分析 | V4-Pro | **~$5** | @koffuxu |
| 同等工作在 Opus 上 | Opus 4.6 | **$25-50** | 估算 |

---

## 文档导航

```
├── README.md                  ← 你现在在这里
├── docs/
│   ├── guide.md               ← 📖 完整配置教程（安装 + 配置 + 验证）
│   ├── troubleshooting.md     ← 🔧 常见问题排错（插件 / API / 环境变量）
│   └── faq.md                 ← 💬 深度问答（架构 / 费用 / 安全 / 替代方案）
└── LICENSE
```

| 文档 | 适合谁 | 阅读时间 |
|:-----|:------|:--------:|
| [📖 完整教程](./docs/guide.md) | 第一次配置、完整步骤 | 10 分钟 |
| [🔧 故障排错](./docs/troubleshooting.md) | 遇到问题、卡住了 | 5 分钟 |
| [💬 深度问答](./docs/faq.md) | 想了解原理和权衡 | 15 分钟 |

---

## 前提条件

| 组件 | 要求 |
|------|------|
| Obsidian | >= v1.7.2（桌面端，支持 Linux/macOS/Windows） |
| Claude Code CLI | >= 2.x |
| DeepSeek API Key | [platform.deepseek.com](https://platform.deepseek.com) 注册获取（新用户送 $5） |

---

## 从踩坑中提炼

这个配置过程我们踩了不少坑，都记录在教程和排错文档中。一些你可能也会遇到的：

1. 🔥 **API Key 被 UI 截断** — 最隐蔽的坑，花了最长时间排查
2. 🔥 **`[1m]` 后缀** — 不加只有 200K 上下文，白费了 V4 的百万能力
3. 🔥 **子模型不分层** — 所有调用都走 Pro 价格，费用翻 7 倍
4. 🔥 **CLI 找不到** — Obsidian 是 Electron 桌面应用，继承不到 shell 的 PATH
5. 🔥 **Model 字段优先级** — UI 选的模型 > 环境变量，选了就别指望环境变量覆盖

---

## 相关资源

- [Claudian](https://github.com/YishenTu/claudian) — Obsidian 上嵌入 AI 代理（11.1k ⭐）
- [DeepSeek API 文档](https://api-docs.deepseek.com/guides/coding_agents) — 官方 Anthropic 兼容接口
- [cc Switch](https://findskill.ai/blog/deepseek-v4-claude-code-tutorial/) — Claude Code 提供商切换器（带 UI）
- [findskill.ai 教程](https://findskill.ai/blog/deepseek-v4-claude-code-tutorial/) — 完整的 DeepSeek + Claude Code 成本分析
- [MG-Cafe/claudecode-deepseek-stack](https://github.com/MG-Cafe/claudecode-deepseek-stack) — 一键部署脚本

---

## License

MIT — 随意使用、修改、分发。

<p align="center">
  <sub>用 ❤️ 和 DeepSeek V4 写就</sub>
</p>
