# mall 商城项目

企业级 / 接近上线的商城项目：单体 Spring Boot 3 后端 + Vue 3 前后端分离前端，覆盖买家前台与卖家后台两端，实现完整电商闭环（商品 → 购物车 → 下单 → 支付 → 售后 → 优惠券 → 秒杀）。

**核心诉求：架构可复制，代码不炫技** —— 分层清晰、命名直白、一眼能看懂。

## 技术栈

- **后端**：Spring Boot 3.2.5（单体）+ MyBatis-Plus 3.5.6 + MySQL 8.4 + Redis 7.2 + RabbitMQ 3.13 + Spring Security + JWT（jjwt 0.12.5）+ Knife4j 4.5.0
- **前端**：Vue 3 + Element Plus（buyer 前台 + seller 后台两个应用）
- **中间件**：部署在虚拟机 Docker（IP 192.168.112.128）

## 目录结构

```
mall/
├── backend/          # Spring Boot 3 单体后端
├── frontend/         # Vue 3 前端
│   ├── buyer/        # 买家前台
│   └── seller/       # 卖家后台
├── sql/              # 建表脚本 mall.sql（14 张表）
└── docs/             # 设计文档与需求文档
```

## 交付节奏（7 阶段）

① 骨架 + 建表 + 登录鉴权 → ② 商品 → ③ 购物车订单 → ④ 支付售后 → ⑤ 优惠券 → ⑥ 秒杀 → ⑦ 前端

## 开发与测试

- Knife4j 文档：`http://localhost:8080/doc.html`
- 测试账号：`buyer1` / `seller1`（密码 123456）
- 测试目标：功能测试 + 接口测试，重点覆盖业务规则合法/非法路径

## 相关文档

- `docs/design.md`：技术设计
- `docs/PRD.md`：产品需求文档（含订单状态机与业务规则）

> 任务追踪见私有仓库 [agent-specs](https://github.com/Kenny-paul03/agent-specs)，本项目的子任务从 `#2` 开始。
