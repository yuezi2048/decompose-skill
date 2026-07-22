# 示例：为 Express 应用添加 JWT 认证

这是一个 decompose skill 的实际输出示例，展示从 Findings 表到 plans 目录的完整工作流。

## Findings 表（§2 输出）

```
| # | 子任务 | 依赖 | 策略 | 代价 | 说明 |
|---|--------|------|------|------|------|
| 1 | 调研现有认证机制 | — | explore | S | 检查是不是已有 session/cookie 方案 |
| 2 | 添加 JWT 依赖和配置 | 1 | direct | S | `jsonwebtoken` + `JWT_SECRET` env |
| 3 | 实现 auth 中间件 | 1 | direct | M | verify token → 注入 req.user |
| 4 | 添加 login/register 路由 | 2,3 | parallel | M | 签发 token |
| 5 | 保护现有路由 | 3 | direct | S | 给 API 路由加 auth 中间件 |
| 6 | 补充测试 | 4,5 | parallel | S | 登录/保护路由/过期场景 |

拒绝记录：
  - OAuth2 集成：当前不需要社交登录，增加外部依赖 > 收益
```

## plans/ 目录结构

```
plans/
  README.md
  001-research-auth.md
  002-jwt-config.md
  003-auth-middleware.md
  004-login-route.md
  005-protect-routes.md
  006-tests.md
```

## 执行状态

```
| Plan | 标题 | 策略 | 代价 | 依赖 | 状态 |
|------|------|------|------|------|------|
| 001 | 调研现有认证机制 | explore | S | — | DONE |
| 002 | 添加 JWT 依赖和配置 | direct | S | 001 | DONE |
| 003 | 实现 auth 中间件 | direct | M | 001 | DONE |
| 004 | 添加 login/register 路由 | parallel | M | 002,003 | DONE |
| 005 | 保护现有路由 | direct | S | 003 | DONE |
| 006 | 补充测试 | parallel | S | 004,005 | DONE |
```

## Review 摘要

| Before | After | 说明 |
|--------|-------|------|
| 无认证 | `authMiddleware` + JWT 验证 | 所有 API 路由受保护 |
| 硬编码密码 | bcrypt 哈希 + JWT 签名 | 密码不存储明文 |

Verdict: ✅ APPROVE（全部 6 项）
