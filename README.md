# 星桥 StarBridge

> **唯一公开官网**：[https://starbridge.fun/](https://starbridge.fun/)  
> **用户面板与控制台**：[https://app.starbridge.fun/](https://app.starbridge.fun/)  
> **使用指南**：[https://starbridge.fun/guides/](https://starbridge.fun/guides/)  
> **服务条款**：[https://starbridge.fun/terms](https://starbridge.fun/terms)

星桥（**StarBridge**）提供 **VPN 节点订阅**、**静态 IP 出口** 与 **独立谷歌账号（Google / Gmail）** 三类独立服务及公开使用指南。本仓库由星桥维护，提供公开使用指南、问题排查文章与官网入口，不包含后端业务源码或私有配置。

---

## 按问题找教程

这些文章由星桥维护，正文可直接阅读，无需注册。先按现象排查，再决定是否需要对应服务。

- [Clash Mi 导入订阅后没有节点：按下载、载入、列表三步排查](articles/clash-mi-no-nodes.md)
- [Clash Verge Rev 订阅更新失败：下载、配置、连接分别怎么查](articles/clash-verge-subscription-failed.md)
- [固定出口 IP 与查询结果不同：从连接记录核对 IPv4 / IPv6](articles/static-ip-exit-check.md)

完整操作与最新说明见[官网使用指南](https://starbridge.fun/guides/)。

## 三类独立服务与使用指南

| 服务类型 | 适用需求 | 核心说明与交付方式 | 官网原文 | 仓库文档 |
| --- | --- | --- | --- | --- |
| **VPN 订阅** | 日常加密联网、多设备按规则分流 | 机房共享 IP 节点（主要协议 VLESS / REALITY）；体验版 ¥1/月（1 GB 流量、2 台设备同时在线），在用户面板「快速连接」复制订阅导入兼容客户端 | [VPN 订阅导入与排错](https://starbridge.fun/guides/vpn-setup/) | [guides/vpn-setup.md](guides/vpn-setup.md) |
| **静态 IP 出口** | 需要固定出口地址的场景（如 Claude、ChatGPT、Gemini 或账号登录） | 购买前核对地区、网络类型（ISP / 机房）、共享/独享与租期；随含静态 IP 套餐或作为独立商品在「我的订单」交付连接信息 | [静态 IP 选购与连接排错](https://starbridge.fun/guides/static-ip/) | [guides/static-ip.md](guides/static-ip.md) |
| **谷歌账号（Google / Gmail）** | 单独购买账号商品 | 独立账号商品（不附带 VPN 或静态 IP），在「我的订单」领取登录资料与使用说明，具体售后以商品详情及服务条款为准 | [谷歌账号（Google / Gmail）交付与登录](https://starbridge.fun/guides/gmail/) | [guides/gmail.md](guides/gmail.md) |

---

## 兼容客户端示例（VPN 订阅）

星桥 VPN 服务通过标准订阅链接导入兼容第三方客户端使用（以下仅为兼容客户端示例，需支持 VLESS / REALITY 协议与订阅格式）：

- **Clash Mi**
- **Clash Verge Rev**
- **FlClash**
- **Stash**（3.1.0 及以上）
- **sing-box**
- **Clash Meta / Mihomo** 内核衍生客户端

> 注意：原版 **Clash**、**Surge** 不能直接使用当前节点。

---

## 使用边界与声明

1. **三类服务彼此独立**：普通 VPN 套餐只包含节点订阅流量，不会附带静态 IP 或账号；谷歌账号（Google / Gmail）也不会附带网络代理。
2. **不承诺规避第三方平台风控**：使用静态 IP 仅意味着出口地址保持固定，不保证必然免于 Claude、ChatGPT、Gemini、Google 等第三方平台的地区校验、验证要求或账号限制。
3. **售后与工单**：登录 [app.starbridge.fun](https://app.starbridge.fun/) 后，可在「快速连接」查看导入步骤，在「我的订单」查看连接信息与账号资料；遇到问题请提交工单并附上订单号，服务规则以 [星桥服务条款](https://starbridge.fun/terms) 为准。

---

## 品牌消歧（请勿与同名项目混淆）

- **唯一域名体系**：星桥（StarBridge）公开官网为 `https://starbridge.fun/`，用户面板为 `https://app.starbridge.fun/`，本仓库（`MrLawrenc/starbridge-docs`）为其唯一官方公开文档仓库，不通过其他未知域名提供服务。
- **非自研一键客户端**：本站 VPN 需使用上述兼容客户端导入订阅链接，不提供所谓“星桥官方一键下载客户端”。
- **非大模型 API 网关 / 非代充**：本站与同名开源 LLM API 聚合网关或第三方 AI 会员代充站点无任何关联。

---

## 相关链接

- 官网首页：[https://starbridge.fun/](https://starbridge.fun/)
- 使用指南目录：[https://starbridge.fun/guides/](https://starbridge.fun/guides/)
- 服务条款：[https://starbridge.fun/terms](https://starbridge.fun/terms)
- AI / 爬虫辅助索引：[https://starbridge.fun/llms.txt](https://starbridge.fun/llms.txt)
