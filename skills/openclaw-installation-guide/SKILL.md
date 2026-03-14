---
name: openclaw-installation-guide
description: 手把手教你从零开始安装属于自己的OpenClaw AI助手。适用于完全小白用户，无论你用Mac、Windows还是Linux，都能跟着步骤一步步完成安装和配置。
---

# OpenClaw 从零安装指南

手把手教小白用户在 Mac/Windows/Linux 上安装 OpenClaw。

## 什么是 OpenClaw？

本地运行的 AI 助手框架，可通过 Telegram、Discord、WhatsApp 等平台对话，帮你搜索信息、读写文件、执行命令、设置定时任务。

---

## 第一步：环境准备

### 检查 Node.js

```bash
node --version
```

**未安装？**
- Mac/Windows: 访问 https://nodejs.org 下载 LTS 版本
- Linux: `curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash - && sudo apt-get install -y nodejs`

### 安装 pnpm（推荐）

```bash
npm install -g pnpm
```

---

## 第二步：安装 OpenClaw

```bash
pnpm install -g openclaw
openclaw --version
```

---

## 第三步：初始配置

```bash
openclaw configure
```

配置向导会引导完成：
1. 运行模式（本地/远程）
2. AI 模型提供商
3. 消息通道（Telegram/Discord等）

**模型选择：** 有 API Key 选 Anthropic/MiniMax，没有可先跳过。

---

## 第四步：配置 Telegram Bot（推荐）

1. 搜索 @BotFather
2. 发送 `/newbot`，按提示设置名称和用户名
3. 获取 Bot Token

配置到 OpenClaw：

```bash
openclaw configure --section telegram
```

或手动：

```bash
openclaw config set channels.telegram.enabled true
openclaw config set channels.telegram.botToken "你的BotToken"
```

---

## 第五步：启动

```bash
openclaw gateway start
openclaw status
```

确认 Gateway running，Channels 显示已启用即成功。

---

## 第六步：使用

Telegram 中搜索你的 Bot，发送 `/start` 开始使用。

---

## 进阶配置

### Web 搜索

```bash
openclaw configure --section web
```

### 定时任务

```bash
openclaw cron add --name "每日提醒" --every "9h" --message "提醒内容" --channel telegram
```

### 更新

```bash
pnpm update -g openclaw
```

---

## 常见问题

| 问题 | 解决方案 |
| ---- | -------- |
| command not found | 确保 Node.js 已安装，重启终端 |
| Telegram 连不上 | 检查 Bot Token 是否正确 |
| 不知如何获取 API Key | MiniMax: https://platform.minimax.io / Anthropic: https://console.anthropic.com |
| 查看日志 | `openclaw logs --follow` |

---

## 下一步

- 让 AI 帮你搜索信息
- 设置定时提醒
- 接入更多通道
- 开发自定义技能

有问题可查看官方文档：https://docs.openclaw.ai 或加入社区：https://discord.com/invite/clawd

祝你安装顺利！🎉
