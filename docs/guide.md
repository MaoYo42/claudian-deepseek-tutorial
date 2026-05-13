# Claudian + DeepSeek V4 完整配置教程

---

## 一、安装 Claude Code CLI

```bash
# 推荐：原生安装
curl -fsSL https://claude.ai/install.sh | bash

# 或通过 npm
npm install -g @anthropic-ai/claude-code

# 验证
claude --version
```

> **注意**: 记下 `which claude` 的路径，后面配置 Claudian 时可能需要手动填入。

---

## 二、安装 Claudian 插件

### BRAT 安装（推荐）

1. 在 Obsidian 社区插件商店搜索 **BRAT** → 安装并启用
2. 打开 BRAT 设置 → 点击 **"Add Beta plugin"**
3. 填入仓库地址：`YishenTu/claudian`
4. BRAT 自动下载最新 Release 并安装
5. 设置 → 第三方插件 → 启用 **Claudian**（插件 ID：`realclaudian`）

### 手动安装

从 [Latest Release](https://github.com/YishenTu/claudian/releases/latest) 下载 `main.js`、`manifest.json`、`styles.css`，放入：

```
your-vault/.obsidian/plugins/claudian/
```

然后启用插件。

---

## 三、获取 DeepSeek API Key

1. 访问 [platform.deepseek.com](https://platform.deepseek.com)
2. 注册或登录
3. 左侧 API Keys → 创建新 Key
4. 复制 Key（格式如 `sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`）

> 首次注册送 $5 体验金。

---

## 四、配置环境变量

### ⚠️ 关键陷阱

Claudian UI 的输入框可能会**截断长的 API Key**（存储时丢失后半段字符）。**推荐直接编辑配置文件**。

### 方法 A：编辑 JSON（推荐）

打开 vault 目录下的 `.claudian/claudian-settings.json`，在 `sharedEnvironmentVariables` 字段填入：

```json
"sharedEnvironmentVariables": "ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic\nANTHROPIC_API_KEY=sk-your-deepseek-api-key\nANTHROPIC_MODEL=deepseek-v4-pro[1m]\nANTHROPIC_DEFAULT_OPUS_MODEL=deepseek-v4-pro[1m]\nANTHROPIC_DEFAULT_SONNET_MODEL=deepseek-v4-pro[1m]\nANTHROPIC_DEFAULT_HAIKU_MODEL=deepseek-v4-flash\nCLAUDE_CODE_SUBAGENT_MODEL=deepseek-v4-flash\nCLAUDE_CODE_EFFORT_LEVEL=max"
```

### 方法 B：通过 UI 设置

1. Obsidian 设置 → Claudian → **Environment** 标签页
2. 在 **Shared Environment Variables** 框中逐行填入：

```
ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic
ANTHROPIC_API_KEY=sk-your-deepseek-api-key
ANTHROPIC_MODEL=deepseek-v4-pro[1m]
ANTHROPIC_DEFAULT_OPUS_MODEL=deepseek-v4-pro[1m]
ANTHROPIC_DEFAULT_SONNET_MODEL=deepseek-v4-pro[1m]
ANTHROPIC_DEFAULT_HAIKU_MODEL=deepseek-v4-flash
CLAUDE_CODE_SUBAGENT_MODEL=deepseek-v4-flash
CLAUDE_CODE_EFFORT_LEVEL=max
```

3. 保存后，在第三方插件列表中将 Claudian **关闭再开启**（重载插件）

### 环境变量详解

| 变量 | 值 | 说明 |
|------|-----|------|
| `ANTHROPIC_BASE_URL` | `https://api.deepseek.com/anthropic` | DeepSeek 的 Anthropic 兼容端点 |
| `ANTHROPIC_API_KEY` | `sk-xxx` | 你的 DeepSeek API Key |
| `ANTHROPIC_MODEL` | `deepseek-v4-pro[1m]` | 主模型，`[1m]` 解锁百万上下文 |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | `deepseek-v4-pro[1m]` | Opus 层级映射 |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | `deepseek-v4-pro[1m]` | Sonnet 层级映射 |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | `deepseek-v4-flash` | Haiku 层级用 Flash（省费用） |
| `CLAUDE_CODE_SUBAGENT_MODEL` | `deepseek-v4-flash` | 子代理模型（省费用） |
| `CLAUDE_CODE_EFFORT_LEVEL` | `max` | 推理努力程度 |

### 无 `[1m]` 后缀版本

如果遇到兼容性问题，可以回退到 200K 上下文：

```
ANTHROPIC_MODEL=deepseek-v4-pro
ANTHROPIC_DEFAULT_OPUS_MODEL=deepseek-v4-pro
ANTHROPIC_DEFAULT_SONNET_MODEL=deepseek-v4-pro
```

---

## 五、Claudian 其他设置

| 选项 | 推荐值 | 说明 |
|------|--------|------|
| Model | `sonnet` | 会被 DeepSeek API 自动映射到 V4-Pro |
| Thinking Budget | `off` | DeepSeek 不支持 Anthropic extended thinking |
| Effort Level | `max` | 充分发挥 V4 推理能力 |
| Permission Mode | `acceptEdits` | 安全模式，可调 |
| CLI Path | `which claude` 的结果 | 如果自动检测失败，手动填入 |
| Settings Provider | `claude` | 使用 Claude Code CLI 运行时 |

> **注意**: UI 中的 **Model** 字段优先级高于环境变量 `ANTHROPIC_MODEL`。选 `sonnet` 即可触发 DeepSeek 自动映射，不要试图用环境变量覆盖它。

---

## 六、验证

1. 点击 Obsidian 左侧边栏的机器人图标（Claudian）
2. 发送 `hi`
3. 如果能正常回复，配置成功

### 快速诊断

如果卡住无响应：

```bash
# 检查是否有僵死 claude 进程
ps aux | grep claude

# 杀掉所有 claude 进程
pkill -f "claude --model"

# 重启 Obsidian 重试
```

---

## 七、工作原理

```
Obsidian ──→ Claudian 插件 ──→ Claude Code CLI
                                      │
                          读取 ANTHROPIC_* 环境变量
                                      │
                          请求发送到 api.deepseek.com/anthropic
                                      │
                          DeepSeek 返回 Anthropic 兼容格式响应
                                      │
                          主模型: V4-Pro  → 推理/编写/编辑
                          子模型: V4-Flash → 文件读取/搜索/摘要
```

DeepSeek 的 `/anthropic` 端点完全兼容 Anthropic SDK 的请求/响应格式，Claude Code 不需要任何代码修改。

---

## 八、费用参考

| 场景 | 模型 | 费用 |
|------|------|------|
| 高强度编程 (1h) | V4-Pro | ~$1.00 |
| 整天安全分析 (412次工具调用) | V4-Pro | ~$6.84 |
| Android AOSP 代码分析 | V4-Pro | ~$5.00 |
| 同样的工作量在 Opus 上 | Claude Opus 4.6 | ~$25-50 |

数据来自 [findskill.ai 的实测报告](https://findskill.ai/blog/deepseek-v4-claude-code-tutorial/)。
