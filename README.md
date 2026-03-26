# XG-ai Monorepo

基于TypeScript和Hono的微服务架构平台。

## 微服务结构

| 服务 | 端口 | 说明 |
|------|------|------|
| API网关 | 3000 | 外部访问入口 |
| 认证服务 | 3001 | 用户认证和权限管理 |
| 聊天服务 | 3002 | AI对话处理 |
| 量化服务 | 3003 | 股票分析 |
| 客户端服务 | 3004 | 版本管理 |
| 通知服务 | 3005 | 实时通知 |

## 快速开始

```bash
# 安装依赖
npm install

# 开发模式
npm run dev

# 构建
npm run build

# 运行
npm run start
```

## 技术栈

- **运行时**: Node.js 18+
- **框架**: Hono (轻量级Web框架)
- **语言**: TypeScript
- **数据库**: PostgreSQL + Redis
- **容器化**: Docker + Docker Compose
- **质量保障**: 87.5%覆盖率 + 5.0/5.0审核标准

## 端口分配

服务间通过内部网络通信，外部通过API网关(3000)访问。