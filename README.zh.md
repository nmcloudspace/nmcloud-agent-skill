# NMCloud Agent SKILL

NMCloud 面向 AI Agent 的官方 SKILL 与公开接入资料。

NMCloud 提供美国/日本/新加坡/德国静态住宅 ISP VPN 出口，每月 230GB 流量，对外仅支持 USDT（ERC20）支付；另提供独立 `$1 三天体验包`（3 天 / 10GB 总量 / US、JP、SG、DE / 仅 USDT ERC20），仅通过 `POST /trial/order` 下单。本仓库为 Agent 提供统一入口：通过 Content API 读取站点手册与政策，并在登录后通过站点 API 操作用户账号、订单、USDT 支付、储值卡、VPN 订阅与推荐奖励。

> 站点：<https://nmcloud.space/>  
> API Base：<https://api.nmcloud.space>  
> 产品规则与政策以站点 Content API 目录和站点页面为准；本仓库仅作公开镜像与接入示例，操作前请先读取最新文档。

## 文件说明

| 文件 | 用途 |
|---|---|
| [`SKILL.md`](./SKILL.md) | 英文 Agent SKILL（YAML frontmatter + 指令） |
| [`SKILL.zh.md`](./SKILL.zh.md) | 中文 Agent SKILL |
| [`llms.txt`](./llms.txt) | 面向 LLM/Agent 的公开文档索引 |
| [`llms-full.txt`](./llms-full.txt) | 合并的公开文档（用户手册、FAQ、政策、用户 API） |
| [`examples/quickstart.md`](./examples/quickstart.md) | Content API、注册、下单与支付 curl 示例 |
| [`COMPLIANCE.md`](./COMPLIANCE.md) | 安全边界、支付规则与合规说明 |
| [`assets/`](./assets/) | NMCloud v4 品牌标识与横向 Logo |
| [`README.md`](./README.md) | 英文总览 |

## 快速开始

```bash
export ANONY_BASE="https://api.nmcloud.space"

# 1. 读取公开内容目录（匿名）
curl -sS "$ANONY_BASE/ano/content/catalog?data=%7B%22lang%22%3A%22zh%22%7D"

# 2. 读取公开文档（匿名）
curl -sS "$ANONY_BASE/ano/content/doc?data=%7B%22slug%22%3A%22user-guide%22%2C%22lang%22%3A%22zh%22%7D"

# 3. 仅在需要登录后操作时注册 Agent Token（匿名）
curl -sS -XPOST "$ANONY_BASE/ano/agent/register" \
  -H "Content-Type: application/json" \
  -d '{"name":"mybot1","password":"<strong-password>","token_name":"agent"}'

# 4. 使用返回的 Token 调用业务 API
export ANONY_TOKEN="asan_..."
curl -sS "$ANONY_BASE/skus/list?data=%7B%7D" \
  -H "Authorization: Bearer $ANONY_TOKEN"
```

响应统一为 `{"result":0,"data":...}`，`result=0` 表示成功。读接口支持 `GET ?data=<URL-encoded JSON>` 与 `POST` JSON body；密码路由使用 `POST` JSON，体验包下单仅使用 `POST /trial/order` JSON（先用 `GET /trial/status` 查询可购状态）。价格单位为毫美元（1 USD = 1000）；USDT 支付金额为微美元字符串（1 USD = 1,000,000）；槽位金额为 0.001 步长，统一支付时限 1 小时。

## 在 Agent 中使用

将 `SKILL.md` 或 `SKILL.zh.md` 放入 Agent 的 skills 目录（例如 `.claude/skills/nmcloud/SKILL.md` 或 `~/.claude/skills/nmcloud/SKILL.md`），或直接提供原始文件链接：

- <https://raw.githubusercontent.com/nmcloudspace/nmcloud-agent-skill/main/SKILL.md>
- <https://raw.githubusercontent.com/nmcloudspace/nmcloud-agent-skill/main/SKILL.zh.md>
- <https://raw.githubusercontent.com/nmcloudspace/nmcloud-agent-skill/main/llms.txt>

使用 skills CLI 安装：

```bash
npx skills add nmcloudspace/nmcloud-agent-skill --skill nmcloud
```

SKILL 不把会变化的手册/政策写死，而是要求 Agent 先通过 Content API 读取最新内容，再调用业务 API。涉及下单、USDT 支付、激活、转送、兑换链接/领卡等写操作或资金操作前，必须先获得用户明确确认。

## 安全与合规

详见 [`COMPLIANCE.md`](./COMPLIANCE.md)。核心要求：

- Token 等同账号密码，只放环境变量，不写入日志/代码/提交。
- 不访问 `/admin/*`，不读取他人数据，不绕过限流、风控与权限。
- 对外支付仅 USDT（ERC20）；其他网络不会入账；必须按支付槽精确金额在截止时间前转账。
- 不承诺无限/永久服务、保证防封/注册成功或收益回报。
- 不用于批量注册、垃圾信息或规避平台规则。

## 品牌素材

`assets/` 包含已确认的 NMCloud v4 图形标识（`nmcloud-mark-v4.svg`、`nmcloud-mark-v4-1024.png`）与横向 Logo（`nmcloud-logo-v4.svg`）。NMCloud 名称及品牌素材归 NMCloud 所有。

## 链接

- 官网：<https://nmcloud.space/>
- VPN 关键词别名 Skill：<https://github.com/nmcloudspace/nmcloud-vpn-skill>
- 只读 MCP Server：<https://github.com/nmcloudspace/nmcloud-mcp>
- 代理/产品概览：<https://nmcloud.space/agent-overview/>
- 代理政策：<https://nmcloud.space/help#agent-policy>
- LLM 公开文档索引：<https://nmcloud.space/llms.txt>
- 完整公开文档：<https://nmcloud.space/llms-full.txt>

## 许可

SKILL 与文档采用 MIT 许可；NMCloud 名称及 `assets/` 下品牌素材为 NMCloud 商标，不包含在 MIT 授权内。详见 [`LICENSE`](./LICENSE)。
