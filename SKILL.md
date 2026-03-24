---
name: fix-weixin-channel
description: "Diagnose and fix OpenClaw WeChat (weixin) channel issues: channel not starting, messages not being received/sent, plugin load failures, gateway not calling startAccount. Use when: (1) weixin channel shows as not running in `openclaw channels status`, (2) WeChat messages are not getting replies, (3) openclaw-weixin plugin fails to load, (4) gateway starts but weixin accounts don't start. Triggers: fix weixin, weixin not working, wechat broken, 微信不回复, 微信挂了, weixin channel down."
metadata:
  {
    "openclaw":
      {
        "emoji": "💬",
        "requires": { "bins": ["openclaw"] },
        "os": ["linux", "darwin"],
      },
  }
---

# Fix WeChat (Weixin) Channel

Diagnose and repair OpenClaw's WeChat integration when it stops working.

## When to Use

- `openclaw channels status` does not show weixin accounts as "running"
- WeChat messages to the bot get no reply
- Gateway logs show `setWeixinRuntime called` but no `starting weixin provider`
- Plugin load errors like `Cannot find module 'openclaw/plugin-sdk/...'`

## Diagnostic Steps

Run these commands in order to identify the issue:

### Step 1: Check if gateway is running

```bash
openclaw channels status
```

If "Gateway not reachable", the gateway isn't running. Start it:

```bash
nohup openclaw gateway >/tmp/openclaw-gateway.log 2>&1 &
```

### Step 2: Check weixin channel status

Look for lines like:
```
- openclaw-weixin <accountId>: enabled, configured, running
```

If weixin accounts don't appear at all, proceed to Step 3.

### Step 3: Check plugin load errors

```bash
cat /tmp/openclaw/openclaw-$(date +%Y-%m-%d).log | grep -i "weixin" | grep -i "error\|fail" | tail -10
```

**Common errors and fixes:**

#### Error: `Cannot find module 'openclaw/plugin-sdk/...'`

The plugin needs an npm link to the openclaw package:

```bash
cd ~/.openclaw/extensions/openclaw-weixin
npm link openclaw
```

Then restart the gateway.

#### Error: `Config invalid ... plugin path not found`

Check `plugins.load.paths` in `~/.openclaw/openclaw.json` for stale paths. Remove any paths that don't exist:

```bash
openclaw config set plugins.load.paths '[]'
```

### Step 4: Fix "setup-runtime" mode issue (most common!)

**This is the #1 cause of weixin channel not starting.**

OpenClaw's `hasMeaningfulChannelConfig()` considers a channel "unconfigured" if its config section only has `"enabled": true"`. When this happens, the plugin loads in "setup-runtime" mode — it registers for config/schema purposes but the gateway **never starts its accounts**.

**Check your config:**

```bash
openclaw config get channels.openclaw-weixin
```

If it shows only `{ "enabled": true }`, you need to add at least one more config key:

```bash
openclaw config set channels.openclaw-weixin.groupPolicy open
```

Or manually edit `~/.openclaw/openclaw.json`:

```json
"channels": {
  "openclaw-weixin": {
    "enabled": true,
    "groupPolicy": "open"
  }
}
```

**Why this happens:** The gateway function `shouldLoadChannelPluginInSetupRuntime()` calls `isChannelConfigured()` → `isGenericChannelConfigured()` → `hasMeaningfulChannelConfig()`. This last function returns `false` if the only key is `enabled`, causing the channel to be loaded in setup-only mode. The channel goes into `registry.channelSetups` but NOT `registry.channels`, so `startChannels()` never sees it.

### Step 5: Restart gateway

After any config or plugin fix:

```bash
# Find and kill existing gateway
pkill -f "openclaw-gateway"
sleep 2

# Start fresh
nohup openclaw gateway >/tmp/openclaw-gateway.log 2>&1 &

# Wait and verify
sleep 15
openclaw channels status
```

### Step 6: Re-login if token expired

If accounts show as "not configured", the session token may have expired:

```bash
openclaw channels login --channel openclaw-weixin
```

This will show a QR code. Scan it with WeChat within 8 minutes.

## Quick Fix Script

For the most common issue (setup-runtime mode), run:

```bash
# Add meaningful config key
openclaw config set channels.openclaw-weixin.groupPolicy open

# Ensure npm link exists
cd ~/.openclaw/extensions/openclaw-weixin && npm link openclaw 2>/dev/null; cd -

# Restart gateway
pkill -f "openclaw-gateway"; sleep 3
nohup openclaw gateway >/tmp/openclaw-gateway.log 2>&1 &

# Verify after 15s
sleep 15 && openclaw channels status
```

## Verification

After fixing, you should see:

```
- openclaw-weixin <accountId>: enabled, configured, running
```

And in the gateway logs:

```
[openclaw-weixin] [<accountId>] starting weixin provider (https://ilinkai.weixin.qq.com)
```
