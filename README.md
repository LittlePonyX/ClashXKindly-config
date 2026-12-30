# ClashXKindly-config (CXK config)

🌟 一套简单、友好又易用的代理分流配置。

> ⚠️ **重要说明**：鉴于原版 Clash Premium 内核已停止维护，本仓库主推配置已全面迁移至 **Mihomo（原 Clash.Meta）内核**。旧版 `ClashXKindly.yaml` 与 `ClashXKindly-Mini.yaml` **已停止维护**，仅作归档保留。

---

## CXK-GEOSITE.yaml（当前主力维护 · 推荐）

> **仅支持 [Mihomo (Clash.Meta) 内核](https://github.com/MetaCubeX/mihomo)**（如 Clash Verge Rev、Clash Party / Mihomo Party、FlClash、Shadowrocket/Stash 需按需适配，**不支持旧版 ClashX Pro / Clash Premium 内核**）。

一套面向 Mihomo 内核重新设计的**极简 GeoSite 规则分流配置**，兼顾日常浏览、流媒体与海外 AI 使用体验：

- **极简 GeoSite / GeoIP 分流**：基于 `MetaCubeX/meta-rules-dat` 自动更新，抛弃冗长的第三方规则集，规则精简、加载快、内存占用低（`memconservative`）。
- **精细化 DNS 分流**：采用 `fake-ip` + `nameserver-policy` 按 GeoSite 分流解析，海外走代理 DoH（1.1.1.1 / 8.8.8.8），国内直连走本地/国内 DoH，兼容旁路由与透明代理网络环境。
- **AI 与流媒体隔离**：内置 `🤖 人工智能` 策略组（统一接管海外 AI、Google 账号/API 及 TikTok），并将 `YouTube` 单独分流至主力代理，避免视频大流量干扰 AI 线路。
- **连接体验优化**：仅针对海外流量屏蔽 UDP 443（QUIC），提升代理稳定性，同时保留国内直连的 QUIC 高速体验；默认屏蔽常见广告域名（`category-ads-all`）。
- **开箱即用的扩展模板**：
  - 支持多机场订阅聚合（`proxy-providers` 锚点复用 + 自动过滤无效节点）；
  - 预置 **VLESS Reality**（支持 `x25519mlkem768`）与 **Hysteria2**（支持端口跳跃与 Salamander 混淆）自建节点示例；
  - 集成 **Zashboard** Web 管理面板配置。

### 快速使用
1. 下载 `CXK-GEOSITE.yaml`；
2. 将 `proxy-providers` 中的订阅链接替换为你的实际订阅地址（无需自建节点时可删除 `proxies` 中的示例节点，保留 `🎯 全球直连` 即可）；
3. 建议修改 `secret` 为自定义面板密钥后导入客户端使用。

---

## ClashXKindly.yaml（已停止维护）

> ⛔ **不再维护**：仅适用于旧版 **Clash Premium 内核**（如 ClashX Pro），不再更新规则与新特性。

分组和规则比较全，注释详细，适合高强度上网冲浪用户或自定义要求高的用户。

## ClashXKindly-Mini.yaml（已停止维护）

> ⛔ **不再维护**：仅适用于旧版 **Clash Premium 内核**（如 ClashX Pro），不再更新规则与新特性。

简洁明了，适合普通用户或移动设备使用。

---

## 致谢
* Mihomo (Clash.Meta): https://github.com/MetaCubeX/mihomo
* MetaCubeX GeoData: https://github.com/MetaCubeX/meta-rules-dat
* Zashboard: https://github.com/Zephyruso/zashboard
* Clash (Archived): https://github.com/Dreamacro/clash
* CloudFlare: https://www.cloudflare.com/
* CloudFlare Warp(+): https://1.1.1.1/
