# dsh-plugin-norm Wiki

> DSH 后端插件家族的**漂移屏蔽层**：家族中唯一允许面对官方接口的插件，官方版本迭代时的接口/包名漂移收敛进这一个包，家族其余插件只依赖它的稳定面。

> **定位声明**：社区项目，非 DeepSeek 官方出品，与官方无隶属、合作或背书关系。软件按「现状」提供，不含任何明示或默示的担保。完整免责声明见仓库 [README · 免责声明](https://github.com/iiiiiei/dsh-plugin-norm#10-免责声明)。

## 当前版本

**v1.1.1**（main = d98fc7d）：适配官方 0.1.5-rc.1 / rc.2，并经 0.1.6-alpha.1 → **0.1.7-rc.1** 全程实测零适配（探测 4/4）。

## 页面导航

- [[0.1.7-系适配说明]] — 0.1.6→0.1.7 全程适配矩阵、升级程序（含 schedule 钉版新步骤）、已知坑
- [[0.1.5-rc.2-适配说明]] — cordis 4 属性访问语义、ctx.get 优先模式、exact 免栅栏、dshVersion 锚点
- [[插槽稳定面-规划]] — norm 1.2 方向：官方 slots 系统的家族封装（47 插槽推演结论）
- 仓库 [README](https://github.com/iiiiiei/dsh-plugin-norm#readme) — 架构与稳定面清单、四问四答、caps 结构、部署指引、免责声明

## 稳定面速览

| 面 | 形态 | 消费方 |
|---|---|---|
| `GET /api/dsh-plugin-norm/caps` | 部署体检锚点（宿主形状探测 + dshVersion + degraded 清单） | dsh-launcher CheckupWindow |
| `POST /api/dsh-plugin-norm/focus` | 会话跳转广播（承接 mini-dialog /api/mini/focus 职能） | dsh-mini-dialog ≥0.2.1 |
| `WS /api/dsh-plugin-norm/ws` | 被动事件通道（hello 上报 caps、focus 推送与回执） | 预留 |
| cordis 服务 `dshPluginNorm` | 家族插件经 ctx.get 惰性解析 | dsh-mini-dialog |

## 使用红线

1. 家族插件**禁止直接接触官方接口**——一切经 norm 稳定面或自有 exact 路由。
2. exact 路由免认证机制在 0.1.5 仍成立（client-connection 栅栏不进 exact 表，已实测）。
3. 单插件服务面探针一律 core:false 信息项，不进 degraded 清单制造狼来了。
