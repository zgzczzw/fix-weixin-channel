# fix-weixin-channel

OpenClaw skill：诊断和修复微信（weixin）channel 常见问题。

## 常见场景

- `openclaw channels status` 看不到 weixin 账号在运行
- 微信给 bot 发消息不回复
- 插件加载报错 `Cannot find module 'openclaw/plugin-sdk/...'`
- Gateway 启动了但 weixin 账号没启动

## 最常见原因

OpenClaw 的 `hasMeaningfulChannelConfig()` 认为只有 `"enabled": true` 的 channel 是"未配置"的，会以 setup-runtime 模式加载插件，导致 gateway 不启动账号。

**修复：** 给 weixin channel 配置加一个额外的 key：

```bash
openclaw config set channels.openclaw-weixin.groupPolicy open
```

然后重启 gateway。

## 使用方式

把 `SKILL.md` 放到 `~/.agents/skills/fix-weixin-channel/` 目录下：

```bash
mkdir -p ~/.agents/skills/fix-weixin-channel
curl -o ~/.agents/skills/fix-weixin-channel/SKILL.md \
  https://raw.githubusercontent.com/zgzczzw/fix-weixin-channel/main/SKILL.md
```

验证：

```bash
openclaw skills list
```

应该能看到 `fix-weixin-channel` 显示为 `✓ ready`。

## 详细步骤

见 [SKILL.md](SKILL.md)。
