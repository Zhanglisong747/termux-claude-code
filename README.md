#  Termux 部署 Claude Code 

> 在 Android 手机上跑 Claude Code，用 DeepSeek 模型驱动，完整避坑指南。
>
> **摘要**：三步在 Android 手机上用 Termux 部署 Claude Code，以 DeepSeek v4-pro 为推理内核。解决原生二进制报错、Anthropic 协议适配两大痛点，含 Node 24 LTS 安装、npm 镜像配置、环境变量映射全流程。

整个过程核心解决了两个痛点：**手机端原生二进制环境报错** 以及 **如何让 Anthropic 客户端连上 DeepSeek 协议**。

---

## 第一步：准备 Node.js 24 (LTS) 环境

Termux 默认安装的 Node 版本过高，需切换为稳定的 LTS 24 版本：

```bash
# 卸载默认的最新版 Node
apt remove nodejs -y

# 安装官方专门针对 Termux 编译的 Node 24 LTS
apt install nodejs-lts -y
```

---

## 第二步：配置全局权限与锁版本安装

为防止 npm 全局安装时触发 Android 系统的权限报错，并锁死在无需原生 `arm64-android` 二进制补丁的纯 JS 兼容版本（**v2.1.112**）：

```bash
# 修改 npm 全局安装路径到用户目录下
mkdir -p ~/.npm-global
npm config set prefix '~/.npm-global'

# 切换为国内淘宝镜像源，彻底解决 npm 进度条一直刷新、卡死的问题
npm config set registry https://registry.npmmirror.com

# 锁版本安装 Claude Code
npm install -g @anthropic-ai/claude-code@2.1.112
```

> **为什么锁 v2.1.112？**  
> 该版本是纯 JavaScript 实现，无需原生 `arm64-android` 二进制补丁，在 Termux 环境下兼容性最好。

---

## 第三步：永久配置 DeepSeek 环境变量

这是最核心的步骤。通过编辑 `~/.bashrc`，将所有 Claude 的请求拦截、映射并转发给 DeepSeek 官方的 Anthropic 兼容端点。

```bash
nano ~/.bashrc
```

在文件末尾粘贴以下配置：

```bash
# ========== Claude Code → DeepSeek 转发配置 ==========

# 1. 指向 DeepSeek 的 Anthropic 兼容端点
export ANTHROPIC_BASE_URL="https://api.deepseek.com/anthropic"

# 2. 鉴权令牌（替换为你的 sk- 密钥）
export ANTHROPIC_AUTH_TOKEN="sk-xxxxxxxxxx"

# 3. 强制覆盖主推理模型与三种档位映射
export ANTHROPIC_MODEL="deepseek-v4-pro[1m]"
export ANTHROPIC_DEFAULT_OPUS_MODEL="deepseek-v4-pro[1m]"
export ANTHROPIC_DEFAULT_SONNET_MODEL="deepseek-v4-pro[1m]"
export ANTHROPIC_DEFAULT_HAIKU_MODEL="deepseek-v4-flash"

# 4. 子代理轻量模型与最大代码生成力度
export CLAUDE_CODE_SUBAGENT_MODEL="deepseek-v4-flash"
export CLAUDE_CODE_EFFORT_LEVEL="max"

# 5. 将 npm 全局路径追加到系统 PATH
export PATH=$PATH:$HOME/.npm-global/bin
```

保存退出后，执行以下命令使配置立即生效：

```bash
source ~/.bashrc
```

### 环境变量说明

| 变量 | 作用 |
|------|------|
| `ANTHROPIC_BASE_URL` | 将 API 请求重定向到 DeepSeek 的兼容端点 |
| `ANTHROPIC_AUTH_TOKEN` | DeepSeek API 密钥（`sk-` 开头） |
| `ANTHROPIC_MODEL` | 默认推理模型，推荐 `deepseek-v4-pro[1m]` |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | Opus 档位映射 |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | Sonnet 档位映射 |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | Haiku 档位映射（可用 flash 轻量模型） |
| `CLAUDE_CODE_SUBAGENT_MODEL` | 子代理使用的模型 |
| `CLAUDE_CODE_EFFORT_LEVEL` | 代码生成力度，设为 `max` |

---

## 🚀 日常使用

以后在 Termux 里想用它写代码，只需要：

```bash
cd 你的项目文件夹
claude
```

直接进入交互式编程助手。

---

## ⚠️ 避坑铁律

> 运行过程中如果看到终端提示有新版本 Claude Code 可以更新，**千万不要更新**！  
> 一旦更新，就会破坏目前好不容易配置好的兼容环境，导致原生二进制兼容性问题复发。

---

## 总结

| 步骤 | 做了什么 | 关键点 |
|------|----------|--------|
| 第一步 | 安装 Node 24 LTS | 避免默认高版本兼容问题 |
| 第二步 | 全局 npm 配置 + 锁版本安装 | 淘宝镜像 + v2.1.112 纯 JS 版 |
| 第三步 | 配置 DeepSeek 环境变量 | `ANTHROPIC_BASE_URL` 是关键 |
| 日常 | `cd` 到项目 → `claude` | 永远不要升级 |

三步搞定，在手机上跑 Claude Code，享受 DeepSeek 的代码推理能力。
