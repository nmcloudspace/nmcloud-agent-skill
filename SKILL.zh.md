---
name: nmcloud
description: NMCloud USDT VPN 与储值卡 Agent 入口——静态住宅 ISP VPN 出口（US/JP/SG/DE，230GB/月）、USDT（ERC20）下单、储值卡、推荐奖励与代理操作。先通过 Content API 读取公开/登录文档，再按用户确认通过站点 API 操作用户账号、订单与 VPN；适用于用户咨询或操作 NMCloud VPN、静态住宅 IP、USDT 支付或账户业务。
---

# NMCloud Agent SKILL

本 SKILL 是 NMCloud 的 Agent 侧入口。站点与 SKILL 共用同一套后端、账号、权限和业务规则；不把手册/政策/流程写死在 SKILL 里，而是通过 **Content API** 读取，再调用业务 API 操作。

## Setup

```bash
# 1) API Base：当前站点 API 地址；线上 https://api.nmcloud.space
#    本地开发可从站点 /config.js 的 apiURL 获取
export ANONY_BASE="https://api.nmcloud.space"

# 2) Token：从密钥管理器加载；不要硬编码、打印或提交
export ANONY_TOKEN="asan_..."   # 替换为密钥库中的 Token

# 仅在用户明确要求创建/复用 Agent 账号或 Token 时：
# 按 Content API 返回的最新 `api-user` 文档操作。
# 先征得用户同意；使用用户设定的强密码；不得自动注册账号或复用示例密码；
# 将返回的 Token 直接写入密钥库，不要回显到日志/命令历史。
```

**安全**：Token 等同账号密码。创建或使用账号/Token 前先询问用户；Token 只存放在密钥管理器或受保护环境，不要把真实 Token 或密码写入提示词、命令历史、日志、代码或提交。泄露后用密码登录吊销并重签。每用户活跃 Token 上限 10；每 IP 每日成功注册上限 20。

**术语**：`Agent Token` 是账号的 API 凭证，不是“代理”；“代理（Agent Program）”是站点里的销售代理/储值卡分销等级，两者不是一回事。

## Content API（先读内容，再操作）

所有接口共用一套内容存储，更新内容只改一处；公开与登录内容按站点登录态区分。

### 公开读取（匿名）

```bash
# 目录：列出公开文档 slug / visibility / 语言 / canonical URL / 版本
curl -s "$ANONY_BASE/ano/content/catalog?data=%7B%22lang%22%3A%22zh%22%7D"

# 文档：slug 示例 user-guide / help-faq / agent-policy / agent-overview / api-user
curl -s "$ANONY_BASE/ano/content/doc?data=%7B%22slug%22%3A%22user-guide%22%2C%22lang%22%3A%22zh%22%7D"
```

### 登录读取（Cookie 或 Bearer）

```bash
# 目录（含需登录文档 agent-guide / api-agent）
curl -s "$ANONY_BASE/content/catalog?data=%7B%22lang%22%3A%22zh%22%7D" \
  -H "Authorization: Bearer $ANONY_TOKEN"

# 需登录文档
curl -s "$ANONY_BASE/content/doc?data=%7B%22slug%22%3A%22agent-guide%22%2C%22lang%22%3A%22zh%22%7D" \
  -H "Authorization: Bearer $ANONY_TOKEN"
```

- 返回字段含 `slug`、`lang`、`visibility`、`version`、`updated_at`、`title`、`summary`、`canonical_url`、`markdown`、`content_format`；`lang` 支持 `zh`/`en`，缺省按 `Accept-Language`。
- 公开文档可匿名读；`agent-guide`、`api-agent` 需登录，与站点 `/guide?role=agent` 登录控制一致。
- 回答用户时优先引用文档返回的 `canonical_url`；不要伪造或绕过登录内容。
- 文档会随版本更新，按 `version`/`updated_at` 缓存并在操作前重新确认。

## 推荐工作流

1. **读取公开目录**：`GET /ano/content/catalog`，了解可用文档与语言。
2. **读取所需文档**：例如用户问题先读 `user-guide` / `help-faq` / `agent-policy`；要操作时读 `api-user`，涉及代理申请/发卡/激活时登录后读 `api-agent` 与 `agent-guide`。
3. **确认账号与角色**：`GET /home/data?data={}` 返回当前用户角色与配置；公开定价可先读 `GET /ano/pricing?data={}`。
4. **按对应 API 文档调用业务接口**：使用 `Authorization: Bearer $ANONY_TOKEN`；接口路径、请求参数、错误与步骤以 `api-user` / `api-agent` 文档为准。
5. **需要用户确认的资金/写操作**：下单、USDT 支付、激活、转送、兑换链接激活等必须先获得用户明确确认，并严格遵守文档中的金额、时限和权限。

## $1 三天体验包（专用 POST 入口）

- 体验包是独立 SKU（3 天 / 10GB 总量 / US、JP、SG、DE / 仅 USDT ERC20 / $1），不合并、不顺延正式订阅，不自动续费。
- 先用 `GET /trial/status?data={}`（或 `POST /trial/status` JSON）查询可购状态，再用 `POST /trial/order` JSON（body `{"device_id":"..."}`）创建体验订单。**GET `/trial/order` 会被拒绝**；通用 `/orders/create` 拒绝体验 SKU。
- 网页端与 Agent API（Bearer 或 Cookie）共用同一接口与同一套限额：每账号终生 1 次成功购买、同账号/设备不可重复进行中、每来源 IP 24h/累计次数、可选 IP 白名单（仅 IP 白名单；账号终生次数不可豁免）、每日（UTC+8）与活动累计上限、并发体验席位、全局体验日流量（默认 30GB）与付费优先保护。体验 SKU 不出现在公开定价或普通 SKU 列表。
- 管理端创建/更新体验 SKU 必须满足不变量：价格 1000 毫美元（$1）、`DELIVER_TYPE_VPN`、仅 USDT、`traffic_gb=10`、`duration_days=3`、全部注册角色（REGULAR/AGENT/ADMIN）；体验 SKU 的价格/类型/支付方式/角色/发货参数不可修改。
- 支付时限为 **1 小时**（与正式 USDT 槽位统一）；超时后原订单关闭，前端引导重新下单（不支持同单重新发起支付）。体验预占期间占用席位；超时释放预占且不消耗账号终生次数。
- 迟到付款宽限：超时/拒绝的体验槽位保留原订单关联 24 小时，期间不立即复用；宽限窗内迟到的 USDT 转账会匹配到原体验订单并进入 `PAYMENT_REVIEW`（不会落入 `UNMATCHED`），管理员可查看并执行 `recover_paid`（按当前配额/限额消费后恢复）或拒绝/人工退款。
- 购买和 USDT 转账前必须先向用户展示金额、网络（ERC20）与截止时间并取得明确确认；不得自动或批量购买体验包，不得用体验包绕过风控和账号规则。若已逾期转账，请保留交易哈希/订单号并联系客服，不要向已过期订单二次转账。

## 内容与操作边界

- 只操作当前用户自己的账号，且仅在用户明确要求时执行；不得自动注册账号、自动申请代理、购买储值卡、生成兑换链接/二维码、激活/转送卡片或绑定推荐关系。
- 不得通过自购或安排支付来抬高代理等级/收益；遵守最新 `agent-policy`，不得操纵等级考核、审核或推荐奖励。
- 执行下单、支付、激活、转送前，向用户展示资产/网络/金额/截止时间并取得明确确认；不得自动付款。
- 不访问 `/admin/*`（Bearer 也会被网关拒绝）和 `/agent/tokens/*`（需密码登录 Cookie）。
- 不读取他人订单、储值卡、账户或客户信息；不绕过限流、风控和权限。
- 不得批量注册、虚假宣传收益、承诺无限/永久或保证防封/注册成功。
- 资金异常、支付悬空、退款争议或客户不付款：保留订单号、卡号、交易哈希并引导用户联系站内客服，不自行承诺处理结果。
- 代理申请审批只由管理员在站内完成；API 只能申请和查询，不能审批自己。

## 通用契约与错误

- 读接口默认 `GET + ?data=<URL-encoded JSON>`，也支持 `POST + JSON body`（密码路由除外）；体验下单仅支持 **POST**（`POST /trial/order` JSON）。
- 响应统一 `{"result":0,"data":...}`；`result=0` 成功。
- 价格单位：毫美元（1 USD=1000）；USDT 金额为微美元字符串（1 USD=1,000,000）；USDT 槽位金额为 0.001 步长（展示/复制 3 位小数，如 $1.000–$1.099），统一支付时限 1 小时。
- `999` 未认证/Token 无效或吊销；`9991` 参数错误/限频；`9990` 内部错误；`404` 接口不存在。

## 现有内容 slug（由 Content API catalog 为准）

| 文档 | 可见性 | 用途 |
|---|---|---|
| `user-guide` | public | 用户领卡、激活、购买 VPN、订阅步骤 |
| `help-faq` | public | 支付、储值卡、VPN、邀请、代理常见问题 |
| `agent-policy` | public | 代理等级、考核、库存、MAP 与合规规则 |
| `agent-overview` | public | 产品与代理招募公开概览 |
| `api-user` | public | 用户 API 操作说明与示例 |
| `agent-guide` | auth | 代理完整操作手册（登录后） |
| `api-agent` | auth | 代理申请/看板/折扣购卡/兑换链接/激活 API 说明（登录后） |
