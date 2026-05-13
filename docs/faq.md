# FAQ 深度问答

## 架构相关

### Claudian 和 Claude Code 是什么关系？

```
Claudian = Obsidian 插件（UI 层、会话管理、文件上下文）
Claude Code = CLI 运行时（推理、工具调用、代码操作）
```

Claudian 在 Obsidian 中启动一个 Claude Code 子进程，将你的笔记作为工作目录传入。Claude Code 负责理解和生成代码/文本，Claudian 负责将结果渲染为 Obsidian 可读的格式。

### DeepSeek 的 Anthropic 兼容接口什么原理？

DeepSeek 在 `/anthropic` 端点上实现了与 Anthropic SDK 完全相同的 REST API 规范：

- 相同的请求体格式（`model`、`messages`、`system`、`tools`、`max_tokens` 等）
- 相同的响应格式（`content`、`stop_reason`、`usage` 等）
- 相同的认证方式（`x-api-key` header）
- 相同的流式传输（SSE）

因此 Claude Code 在发送请求时**完全不感知目标服务器**。

---

## 配置相关

### 为什么 UI 的 Model 字段优先级比环境变量高？

Claudian 源码中，模型选择顺序是：

```typescript
options = {
    model,      // ← 来自 UI 设置，硬编码
    env: {
        ...process.env,          // 系统环境变量
        ...ctx.customEnv         // Claudian 环境变量设置
    }
};
```

`model` 字段直接传给 Anthropic SDK 的 `model` 参数，而环境变量只是注入到子进程的 `env` 中。Claude CLI 确实会读取 `ANTHROPIC_MODEL` 环境变量，但如果 Claudian 在 SDK 参数中指定了 model，SDK 参数优先。

### `[1m]` 后缀是 DeepSeek 官方支持的还是 hack？

是官方支持的。参考 [findskill.ai 的实测报告](https://findskill.ai/blog/deepseek-v4-claude-code-tutorial/)，DeepSeek 的 Anthropic 兼容接口解析模型名中的 `[1m]` 后缀并切换到 1M token 上下文窗口。不加后缀默认 200K。

### 8 个环境变量都要填吗？

核心必填：
- `ANTHROPIC_BASE_URL` ✓
- `ANTHROPIC_API_KEY` ✓
- `ANTHROPIC_DEFAULT_HAIKU_MODEL` ✓（否则子模型走 Pro 浪费钱）

```diff
- 只有 2 个变量也能工作（但费用高、无百万上下文）
+ 全部 8 个可以获得最佳体验和最低费用
```

---

## 费用相关

### 大概多少钱？

实际报告：

| 用户 | 工作量 | 模型 | 费用 |
|------|--------|------|------|
| antirez | 高强度编程 1h | V4-Pro | ~$1 |
| Tur24Tur | 全天安全分析 (412次调用) | V4-Pro | $6.84 |
| koffuxu | Android AOSP 分析 | V4-Pro | ~$5 (正价) |
| 对比: Opus 4.6 | 同等量 | Claude | $25-50 |

数据来源：[findskill.ai 实测](https://findskill.ai/blog/deepseek-v4-claude-code-tutorial/)

### 比直接用 DeepSeek 的 API 贵还是便宜？

通过 Claude Code 使用 DeepSeek 和直接调用 DeepSeek API 的价格**完全相同**。Claude Code 只是个编排层，不额外收费。额外开销只有 OpenAI/Anthropic SDK 多出来的少量 token 消耗（可忽略）。

---

## 替代方案

### 有没有图形化切换工具？

**cc Switch** — 社区开发的 Claude Code 提供商切换器，带 UI 预设：

1. 安装 cc Switch
2. 选择 DeepSeek 预设
3. 填入 API Key
4. 一键切换

适合不想编辑环境变量的用户。

### 可以不通过 Obsidian 只使用终端吗？

可以。上面的 8 个环境变量在任何终端设置后，直接运行 `claude` 就会使用 DeepSeek：

```bash
export ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic
export ANTHROPIC_API_KEY=sk-your-key
claude
```

### 还有其他兼容 DeepSeek 的 Obsidian AI 插件吗？

目前 Obsidian 社区中：
- **Claudian** — 功能最完整，活跃更新，推荐
- **Copilot** — 另一个 AI 插件，但使用自己的运行时而非 Claude Code，配置方式不同
- **Text Generator** — 主要是补全/生成功能，非代理模式

---

## 安全

### API Key 安全吗？

- Key 存储在本地 vault 的 `.claudian/claudian-settings.json` 中
- 不经过任何第三方服务器（除了 DeepSeek API 本身）
- 如果你的 vault 是 git 仓库，确保 `.claudian/` 在 `.gitignore` 中

### DeepSeek 会看到我的笔记内容吗？

所有请求直接发送到 `api.deepseek.com`，Claudian 和 Claude Code 中间不代理。使用 DeepSeek API 意味着你的内容会发送到 DeepSeek 的服务器进行处理。如果你的笔记包含高度敏感信息，建议使用本地模型或自部署方案。

---

## 参考

- [Claudian GitHub](https://github.com/YishenTu/claudian)
- [DeepSeek API Docs - Coding Agents](https://api-docs.deepseek.com/guides/coding_agents)
- [findskill.ai 完整教程](https://findskill.ai/blog/deepseek-v4-claude-code-tutorial/)
- [cc Switch 工具](https://findskill.ai/blog/deepseek-v4-claude-code-tutorial/#the-no-terminal-path-cc-switch)
- [MG-Cafe/claudecode-deepseek-stack](https://github.com/MG-Cafe/claudecode-deepseek-stack)
