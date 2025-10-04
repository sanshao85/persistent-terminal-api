# 持久终端 API

<div align="center">

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node.js Version](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen.svg)](https://nodejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-blue.svg)](https://www.typescriptlang.org/)

**专为 AI 助手设计的持久终端会话管理 REST API 服务**

*让 AI 助手（Claude、GPT 等）能够执行长时间运行的命令而不阻塞*

[English](./README.md) | 简体中文

[功能特性](#功能特性) • [快速开始](#快速开始) • [API 文档](#api-文档) • [Web 界面](#web-界面) • [贡献指南](#贡献指南)

</div>

---

## 🌟 功能特性

- 🖥️  **持久终端会话** - 终端在后台运行，即使客户端断开连接也不受影响
- 🔄 **自动执行命令** - 自动添加换行符执行命令
- 📦 **智能输出缓冲** - 循环缓冲区，可配置大小，智能截断
- 📊 **统计与监控** - 跟踪输出大小、行数和 token 估算
- ⏰ **自动清理** - 超时后自动删除不活跃的会话
- 🌐 **REST API** - 简单的 HTTP/JSON 接口
- 🔒 **优雅关闭** - 退出时正确终止所有终端
- 📂 **目录安全** - 必填的 `cwd` 参数防止路径混淆
- 👥 **多用户隔离** - 每个用户（AI 助手）只能访问自己的终端
- 🆕 **ANSI 序列清理** - 可选的 `clean=true` 参数移除控制序列，节省 30-90% token
- 🎨 **包含 Web 界面** - 基于 xterm.js 的精美 Web 界面，可视化管理

## 📋 目录

- [快速开始](#快速开始)
- [安装](#安装)
- [配置](#配置)
- [API 文档](#api-文档)
- [Web 界面](#web-界面)
- [使用示例](#使用示例)
- [架构设计](#架构设计)
- [性能](#性能)
- [安全考虑](#安全考虑)
- [故障排除](#故障排除)
- [贡献指南](#贡献指南)
- [开源协议](#开源协议)

## 🚀 快速开始

### 前置要求

- Node.js >= 18.0.0
- npm 或 yarn

### 安装

```bash
# 克隆仓库
git clone https://github.com/sanshao85/persistent-terminal-api.git
cd persistent-terminal-api

# 安装依赖
npm install

# 复制环境变量文件
cp .env.example .env
```

### 启动后端 API

```bash
# 开发模式（支持热重载）
npm run dev

# 生产模式
npm run build
npm start
```

API 将运行在：`http://localhost:2556/api`

### 启动前端 Web 界面

```bash
cd frontend
node server.js
```

Web 界面将运行在：`http://localhost:2555`

### 快速测试

```bash
# 创建终端
curl -X POST http://localhost:2556/api/terminals \
  -H "Content-Type: application/json" \
  -d '{"userId":"test-user","cwd":"/tmp"}'

# 从响应中获取终端 ID，然后发送命令
curl -X POST http://localhost:2556/api/terminals/{终端ID}/input \
  -H "Content-Type: application/json" \
  -d '{"userId":"test-user","input":"echo 你好世界"}'

# 读取输出
curl "http://localhost:2556/api/terminals/{终端ID}/output?userId=test-user&mode=tail&tailLines=10"
```

## ⚙️ 配置

`.env` 中的默认配置：

```env
# 后端 API
PORT=2556
HOST=0.0.0.0

# 前端 Web 界面
FRONTEND_PORT=2555

# 终端设置
MAX_BUFFER_SIZE=10000        # 最大输出缓冲区大小
SESSION_TIMEOUT=86400000     # 24 小时（毫秒）

# 安全
CORS_ORIGIN=*                # 生产环境请限制！

# 日志
LOG_LEVEL=info
```

## 📚 API 文档

### Base URL

```
http://localhost:2556/api
```

### 端点列表

| 方法 | 端点 | 说明 |
|------|------|------|
| POST | `/terminals` | 创建新的终端会话 |
| POST | `/terminals/:id/input` | 向终端发送输入 |
| GET | `/terminals/:id/output` | 读取终端输出 |
| GET | `/terminals/:id/stats` | 获取终端统计信息 |
| GET | `/terminals` | 列出所有终端 |
| DELETE | `/terminals/:id` | 终止终端 |
| GET | `/health` | 健康检查 |

### 1. 创建终端

**POST** `/terminals`

⚠️ **`userId` 和 `cwd` 参数都是必填的！**

**请求：**
```json
{
  "userId": "claude-assistant-1",
  "cwd": "/path/to/project",
  "shell": "/bin/bash",
  "env": { "NODE_ENV": "development" },
  "cols": 80,
  "rows": 24
}
```

**响应：**
```json
{
  "success": true,
  "data": {
    "terminalId": "abc-123",
    "userId": "claude-assistant-1",
    "pid": 12345,
    "shell": "/bin/bash",
    "cwd": "/path/to/project",
    "created": "2025-10-04T00:00:00.000Z",
    "status": "active"
  }
}
```

### 2. 发送输入

**POST** `/terminals/:terminalId/input`

如果输入不包含换行符，会自动添加 `\n`。

**请求：**
```json
{
  "userId": "claude-assistant-1",
  "input": "npm start"
}
```

### 3. 读取输出

**GET** `/terminals/:terminalId/output`

**查询参数：**
- `userId`（必填）- 用户标识
- `since` - 从指定行号开始读取
- `mode` - 输出模式：`full`、`head`、`tail`、`head-tail`
- `tailLines` - 从末尾开始的行数（默认：50）
- `headLines` - 从开头开始的行数（默认：50）
- `maxLines` - 完整模式下的最大行数（默认：1000）
- `clean` - 🆕 移除 ANSI 序列（`true`/`false`）

**示例：**
```bash
# 获取最后 30 行（推荐）
GET /terminals/abc-123/output?userId=user-1&mode=tail&tailLines=30

# 获取清理后的输出（无 ANSI，节省 token）
GET /terminals/abc-123/output?userId=user-1&mode=tail&tailLines=30&clean=true

# 增量读取
GET /terminals/abc-123/output?userId=user-1&since=100
```

**响应：**
```json
{
  "success": true,
  "data": {
    "output": "...",
    "totalLines": 150,
    "nextReadFrom": 150,
    "hasMore": false,
    "truncated": false,
    "stats": {
      "totalBytes": 5000,
      "estimatedTokens": 1250,
      "linesShown": 30,
      "linesOmitted": 120
    }
  }
}
```

### 4. 获取统计信息

**GET** `/terminals/:terminalId/stats?userId=user-1`

### 5. 列出终端

**GET** `/terminals?userId=user-1`

### 6. 终止终端

**DELETE** `/terminals/:terminalId`

```json
{
  "userId": "user-1",
  "signal": "SIGTERM"
}
```

### 7. 健康检查

**GET** `/health`

## 🎨 Web 界面

访问 Web 界面：`http://localhost:2555`

**功能：**
- 📊 查看所有终端会话
- 🎯 按用户 ID 筛选终端
- 🖥️ 基于 xterm.js 的交互式终端
- ⌨️ 命令输入框
- 🎨 深色/浅色主题切换
- 🛑 批量操作（停止所有）

**启动 Web 界面：**
```bash
cd frontend
node server.js
```

或在进程管理器中配置自动启动。

## 💡 使用示例

### 示例 1：启动开发服务器

```bash
USER_ID="claude-assistant-1"

# 1. 创建终端
TERMINAL_ID=$(curl -s -X POST http://localhost:2556/api/terminals \
  -H "Content-Type: application/json" \
  -d "{\"userId\":\"$USER_ID\",\"cwd\":\"/path/to/project\"}" \
  | jq -r '.data.terminalId')

# 2. 启动开发服务器
curl -X POST http://localhost:2556/api/terminals/$TERMINAL_ID/input \
  -H "Content-Type: application/json" \
  -d "{\"userId\":\"$USER_ID\",\"input\":\"npm run dev\"}"

# 3. 等待并检查输出
sleep 5
curl "http://localhost:2556/api/terminals/$TERMINAL_ID/output?userId=$USER_ID&mode=tail&tailLines=30&clean=true"
```

### 示例 2：监控长时间运行的进程

```bash
# 每 5 秒轮询新输出
LAST_LINE=0
while true; do
  OUTPUT=$(curl -s "http://localhost:2556/api/terminals/$TERMINAL_ID/output?userId=$USER_ID&since=$LAST_LINE&clean=true")
  echo "$OUTPUT" | jq -r '.data.output'
  LAST_LINE=$(echo "$OUTPUT" | jq -r '.data.nextReadFrom')
  sleep 5
done
```

### 示例 3：AI 助手集成（Python）

```python
import requests
import time

class TerminalClient:
    def __init__(self, base_url, user_id):
        self.base_url = base_url
        self.user_id = user_id
    
    def create_terminal(self, cwd):
        response = requests.post(f"{self.base_url}/terminals", json={
            "userId": self.user_id,
            "cwd": cwd
        })
        return response.json()['data']['terminalId']
    
    def execute_command(self, terminal_id, command):
        requests.post(f"{self.base_url}/terminals/{terminal_id}/input", json={
            "userId": self.user_id,
            "input": command
        })
    
    def get_output(self, terminal_id, clean=True):
        params = {
            "userId": self.user_id,
            "mode": "tail",
            "tailLines": 50,
            "clean": "true" if clean else "false"
        }
        response = requests.get(
            f"{self.base_url}/terminals/{terminal_id}/output",
            params=params
        )
        return response.json()['data']['output']

# 使用示例
client = TerminalClient("http://localhost:2556/api", "claude-assistant-1")
terminal_id = client.create_terminal("/path/to/project")
client.execute_command(terminal_id, "npm start")
time.sleep(5)
output = client.get_output(terminal_id, clean=True)
print(output)
```

## 🏗️ 架构设计

```
src/
├── index.ts                    # 入口文件和优雅关闭
├── server.ts                   # Express 服务器配置
├── routes/
│   └── terminals.ts            # API 路由
├── controllers/
│   └── terminalController.ts   # 请求处理器
├── services/
│   ├── terminalManager.ts      # 终端生命周期管理和 ANSI 清理
│   └── outputBuffer.ts         # 循环缓冲区和智能读取
├── middleware/
│   ├── errorHandler.ts         # 错误处理
│   └── logger.ts               # 请求日志
└── types/
    └── index.ts                # TypeScript 类型定义

frontend/
├── server.js                   # 静态文件服务器
├── index.html                  # Web 界面
└── app.js                      # 前端逻辑
```

### 关键设计决策

1. **自动执行命令** - 自动添加 `\n` 执行命令
2. **智能缓冲** - 循环缓冲区防止内存溢出
3. **ANSI 清理** - 为 AI 助手提供可选的 token 优化
4. **目录安全** - 必填的 `cwd` 防止意外操作
5. **多用户隔离** - 所有操作都进行权限检查

## 📊 性能

- **并发会话数**：50+ 个终端
- **API 响应时间**：< 100ms（不含命令执行）
- **内存使用**：< 500MB（50 个会话，每个 10K 缓冲区）
- **CPU 使用**：< 50%（正常负载）
- **Token 节省**：使用 `clean=true` 参数可节省 30-90%

## 🔒 安全考虑

⚠️ **重要**：此 API **默认不包含身份验证**！

**生产环境使用建议：**

1. ✅ 添加身份验证（API 密钥、JWT、OAuth）
2. ✅ 实现速率限制
3. ✅ 限制 CORS 来源（修改 `.env` 中的 `CORS_ORIGIN`）
4. ✅ 限制每个用户的最大终端数
5. ✅ 验证和清理所有输入
6. ✅ 生产环境使用 HTTPS
7. ✅ 在隔离的容器/沙箱中运行
8. ✅ 监控命令注入攻击

## 🐛 故障排除

### 端口已被占用

```bash
# 检查占用端口的进程
lsof -i :2556
lsof -i :2555

# 终止进程
lsof -ti :2556 | xargs kill -9
lsof -ti :2555 | xargs kill -9
```

### 终端无法执行命令

确保工作目录（`cwd`）存在且有适当的权限。

### 缓冲区溢出

增加 `.env` 中的 `MAX_BUFFER_SIZE` 或使用 `since` 参数进行增量读取。

### 会话超时

增加 `.env` 中的 `SESSION_TIMEOUT`（单位：毫秒）。

## 🤝 贡献指南

欢迎贡献！请查看 [CONTRIBUTING.md](CONTRIBUTING.md) 了解详情。

1. Fork 本仓库
2. 创建特性分支（`git checkout -b feature/amazing-feature`）
3. 提交更改（`git commit -m 'Add amazing feature'`）
4. 推送到分支（`git push origin feature/amazing-feature`）
5. 开启 Pull Request

## 📝 开源协议

本项目采用 MIT 协议 - 详见 [LICENSE](LICENSE) 文件。

## 🙏 致谢

- [node-pty](https://github.com/microsoft/node-pty) - Node.js 的 PTY 绑定
- [xterm.js](https://xtermjs.org/) - Web 终端模拟器
- [Express](https://expressjs.com/) - Web 框架

## 📧 支持

- 📖 [完整文档](./PROMPT.md) - AI 助手使用指南
- 🐛 [问题追踪](https://github.com/sanshao85/persistent-terminal-api/issues)
- 💬 [讨论区](https://github.com/sanshao85/persistent-terminal-api/discussions)

---

<div align="center">

**用 ❤️ 为 AI 助手打造**

[⬆ 返回顶部](#持久终端-api)

</div>
