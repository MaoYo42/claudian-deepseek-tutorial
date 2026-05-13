# Troubleshooting

## 插件相关

### Q: Claudian 插件未显示

- 确认插件已启用：设置 → 第三方插件 → 检查 Claudian 是否打开
- 检查是否安装了正确的版本：通过 BRAT 添加 `YishenTu/claudian`（不是 `claudian-cn`）
- 查看 Obsidian 开发者工具：`Ctrl+Shift+I` → Console，排查报错

### Q: `spawn claude ENOENT` / CLI not found

报这个错说明 Obsidian 找不到 `claude` 命令。

**原因**: Obsidian 是桌面应用，从启动器打开时不继承 shell 的 PATH 环境变量。

**解决**:

```bash
# 1. 找到 claude 路径
which claude
# 输出示例: /home/yourname/.local/bin/claude

# 2. 在 Claudian 设置中填入
# Settings → Claudian → Advanced → Claude CLI path → 粘贴路径
```

> **macOS 提示**: 如果使用 `nvm`/`fnm` 管理 Node 版本，claude 可能在 `/Users/yourname/.volta/bin/claude` 或类似位置。

---

## API 连接问题

### Q: `authentication_failed` / Not logged in

**最常见原因**: API Key 在 Claudian UI 中被截断。

**验证方法**: 打开 `.claudian/claudian-settings.json`，检查 `ANTHROPIC_API_KEY` 的值是否完整：

```bash
# 在 vault 目录下
grep ANTHROPIC_API_KEY .claudian/claudian-settings.json
# 如果显示 ... 则说明被截断了
```

**修复**: 直接编辑 JSON 文件，填入完整的 key。

**其他检查**:

- 确认 `ANTHROPIC_BASE_URL` 和 `ANTHROPIC_API_KEY` 都已填写
- 确认 API Key 在 DeepSeek 平台还有余额
- 保存设置后**重载插件**（禁用再启用）

### Q: 卡住 / 无响应 / 喝咖啡看了几分钟

**原因**: claude 进程因 API 错误僵死。

**解决**:

```bash
# 杀掉所有卡住的 claude 进程
pkill -f "claude --model"

# 重启 Obsidian
```

### Q: `invalid_request` 模型不存在

**原因**: 发送了 DeepSeek 不支持的模型名。

**方法 A**: UI 设置中 Model 选 `sonnet`，让 DeepSeek API 自动映射。

**方法 B**: 环境变量中指定正确模型名：

```
ANTHROPIC_MODEL=deepseek-v4-pro
```

可选模型名：
- `deepseek-v4-pro` — 高性能模型
- `deepseek-v4-flash` — 轻量模型
- `deepseek-v4-pro[1m]` — 百万上下文

---

## 环境变量问题

### Q: 环境变量不生效

检查优先级：Claudian UI 的 **Model 字段 > 环境变量**。如果你在 UI 选了某个模型，环境变量中的 `ANTHROPIC_MODEL` 不会生效。

**解决**: UI 中 Model 选 `sonnet`，所有模型映射交给环境变量。

### Q: `[1m]` 后缀不工作

`[1m]` 是 DeepSeek Anthropic 兼容端点的**特殊参数语法**，用于请求百万 token 上下文。如果 API 报错，去掉后缀回退到 200K：

```
ANTHROPIC_MODEL=deepseek-v4-pro
```

---

## 性能问题

### Q: 响应速度慢

- 确认使用 `deepseek-v4-flash` 作为子模型（`ANTHROPIC_DEFAULT_HAIKU_MODEL`）
- 检查网络延迟：DeepSeek 服务器在海外
- 降低 `CLAUDE_CODE_EFFORT_LEVEL` 为 `medium`

### Q: 费用太高

子模型分层是省钱关键。确保设置了：

```
ANTHROPIC_DEFAULT_HAIKU_MODEL=deepseek-v4-flash
CLAUDE_CODE_SUBAGENT_MODEL=deepseek-v4-flash
```

这会自动将文件读取、搜索、摘要等低开销调用路由到 V4-Flash（约 1/12 的价格）。

---

## 其他

### Q: 如何切回 Anthropic 官方

清空 Shared Environment Variables，重载插件即可。

### Q: 如何在终端单独测试

```bash
export ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic
export ANTHROPIC_API_KEY=sk-your-key
export ANTHROPIC_MODEL=deepseek-v4-pro[1m]
export ANTHROPIC_DEFAULT_HAIKU_MODEL=deepseek-v4-flash
export CLAUDE_CODE_SUBAGENT_MODEL=deepseek-v4-flash
export CLAUDE_CODE_EFFORT_LEVEL=max

# 测试
claude -p "hello"
```
