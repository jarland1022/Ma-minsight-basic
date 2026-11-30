# 信任安装（Community）

面向社区版自托管部署。口径与产品真实行为对齐；**不要**照抄专业版 Preview/HMAC 试用文案冒充本仓库行为。

---

## 1. 口令

| 事实 | 说明 |
|------|------|
| 默认用户名 | 空库通常创建 **admin** |
| `.env.example` 中的 `ADMIN_INITIAL_PASSWORD=changeme` | **仅本地示例**，便于首次起栈；**不是**可对外共用的出厂口令 |
| 共享 / 生产 / 演示给外人 | 必须改成强随机口令，并同步改 `POSTGRES_PASSWORD`、`API_KEY`、`JWT_SECRET`（见 `deploy/security/security-group.md`、`deploy/env/production.env.example`） |

正确表述：「示例环境可用 changeme；任何对外暴露的部署都不应保留示例口令。」  
不要说：「镜像里永远没有管理员账号。」

---

## 2. Demo ≠ LIVE

- Mock / 演示数据 ≠ 已接通客户现场 Wazuh Indexer  
- 改数据源**显示名** ≠ 字段映射与正式接入完成  
- 社区版主路径：入库 → 规则初筛 → 聚合 → 控制台（见 README）

---

## 3. 社区版 vs 专业版（勿混文档）

| | 本仓库 Community | 专业版能力 |
|--|------------------|------------|
| License | 无自动 Pro 宽限；厂商签发 `license.lic`（RSA 公钥在仓）后重启解锁 | AI Agent、企微协查、防御资产、评测等 |
| 试用 HMAC `pro-trial.lic` / Preview **18180** | **不适用**本社区仓默认路径 | 属专业交付/旁路文档，勿当社区必做步骤 |

对照：[`docs/community-vs-pro.zh-CN.md`](../community-vs-pro.zh-CN.md)

---

## 4. 端口

- Compose 默认经 nginx 暴露，端口以 `.env` 的 `HTTP_PORT` 为准（常见 80 或 8080）  
- **不要**把其它产品线的 Preview 默认 **18180** 当成社区版必开端口  

---

## 5. 建议 ≠ 设备已执行

控制台中的处置/下一步（含升级 Pro 后的建议）应理解为**建议与流程**；静默下发防火墙/WAF 策略**不是**本产品承诺（README「明确不做」）。

---

## 6. 起栈备忘

```bash
cp .env.example .env
# 至少修改：POSTGRES_PASSWORD、API_KEY、JWT_SECRET、ADMIN_INITIAL_PASSWORD（对外部署）
docker compose up -d --build
```

改 `.env` 后若环境变量未生效，使用：

```bash
docker compose up -d --force-recreate app
```
（`restart` 通常**不会**重载 env。）
