# Clash Mi 与 Clash Verge Rev：订阅导入与排错

> **官方原文**：[https://starbridge.fun/guides/vpn-setup/](https://starbridge.fun/guides/vpn-setup/)  
> **适用产品**：[星桥 StarBridge](https://starbridge.fun/) VPN 订阅服务（用户控制台：[https://app.starbridge.fun/](https://app.starbridge.fun/)）

最后更新：2026-12-11。本指南以星桥订阅和兼容客户端为例，其他服务商的格式与配置要求以其说明为准，菜单名称可能随版本变化。

## 按现象快速定位

- [Clash Mi 导入后没有节点](../articles/clash-mi-no-nodes.md)
- [Clash Verge Rev 更新订阅失败](../articles/clash-verge-subscription-failed.md)
- [有节点但连接超时：官网排查步骤](https://starbridge.fun/guides/vpn-setup/#node-timeout)
- [系统代理与 TUN 的区别](https://starbridge.fun/guides/vpn-setup/#system-proxy-and-tun)

## 先在哪里找到订阅？

套餐生效后，登录星桥并打开 [快速连接](https://app.starbridge.fun/#/connect)。选择设备和客户端格式，复制自己的订阅链接。订阅链接用于载入节点配置，请勿分享或放进工单截图。

## 在手机或电脑上怎样导入？

以下为使用 Mihomo（Meta）格式的客户端示例。使用 Stash 或 sing-box 时，在「快速连接」选择与客户端一致的格式。

- **iPhone 或 iPad · Clash Mi**：在「我的配置」新增远程配置，粘贴链接并保存。更新后，将「核心覆写」设为「内置－不覆写」，再重新加载配置。
- **Windows · Clash Verge Rev**：在「订阅」粘贴链接并导入。选中刚导入的配置，更新节点列表，然后开启系统代理。
- **Android、macOS 或 Linux · FlClash**：在「配置」新增远程配置，粘贴链接并保存。更新并选中该配置，然后启动连接。

## 支持哪些兼容客户端与协议？

当前节点主要使用 **VLESS / REALITY**，以下仅为常见兼容客户端示例，其他应用需确认支持对应协议与订阅格式：

| 客户端示例 | 常见平台 | 快速连接所选格式 | 使用注意 |
| --- | --- | --- | --- |
| **Clash Mi** | iPhone / iPad | Clash Meta / Mihomo | 导入后将「核心覆写」设为「内置－不覆写」并重新加载 |
| **Clash Verge Rev** | Windows / macOS / Linux | Clash Meta / Mihomo | 选中配置并更新后开启系统代理，或按需启用 TUN 模式 |
| **FlClash** | Android / macOS / Linux / Windows | Clash Meta / Mihomo | 添加远程配置后更新并选中，再启动连接 |
| **Stash** | iPhone / iPad / macOS | Stash | 需使用支持 VLESS / REALITY 的版本（3.1.0 及以上） |
| **sing-box** | iOS / Android / 桌面端 | sing-box | 在「快速连接」选择 sing-box 专用订阅格式导入 |
| **原版 Clash / Surge** | 不兼容当前节点 | — | 不支持当前 VLESS / REALITY 节点，请改用上述兼容客户端 |

## 体验版套餐与规则分流怎么工作？

星桥普通 VPN 套餐使用**机房共享 IP 出口**，其中 **VPN 体验版 ¥1/月** 含 1 GB 流量、支持 2 台设备同时在线，适合先在自己的设备上试用；其他流量套餐价格与有效期以 [套餐购买页](https://app.starbridge.fun/?offer=plans#/plan) 为准。

客户端保持**规则模式**时，局域网与国内常见地址直连，已列出的海外及 AI 相关域名走代理分组。普通套餐不包含独享静态 IP；如需固定出口，请查阅 [静态 IP 选购指南](https://starbridge.fun/guides/static-ip/)（[仓库镜像](static-ip.md)）。

## 常见问题排错

### 订阅更新失败，或导入后没有节点怎么办？

- **客户端提示下载失败**：先确认当前网络能打开星桥面板。从「快速连接」重新复制对应格式的链接，回到客户端更新远程配置。若重置过订阅地址，请在客户端替换旧链接。
- **下载成功但没有载入新配置**：确认当前选中的是刚导入或更新的那份配置，并重新加载。在 Clash Verge Rev 中，导入成功不代表已切换到该配置。
- **配置已载入但节点列表为空**：检查套餐有效期、剩余流量及所选订阅格式。使用星桥配置时，Clash Mi 的「核心覆写」应按本站说明设为「内置－不覆写」，随后重新加载；其他服务商不直接套用这一要求。节点出现后，再选择规则模式测试连接。

### 有节点，但测速超时或 REALITY 握手失败怎么办？

更新并重新加载订阅后，先换一个已授权节点测试。如果多个节点都超时，可换一个网络（例如手机热点）重新连接，判断问题是否跟当前网络有关。

如果看到 REALITY 握手失败，先确认客户端支持 REALITY，再检查设备的日期和时间是否准确。部分 REALITY 服务端配置会校验时钟偏差，可开启系统自动设置日期与时间，校准后重连。参考：[REALITY 官方文档](https://xtls.github.io/config/transports/reality)。

### 系统代理和 TUN 模式有什么区别？

桌面端的系统代理适用于遵循系统代理设置的应用，可先用浏览器测试；TUN 通过虚拟网卡和系统路由处理流量，可覆盖部分忽略系统代理的应用，两种方式都受客户端和分流规则影响。

iPhone 和 iPad 上的 Clash Mi 请按上面的导入步骤启动连接，首次连接时按系统提示授权 VPN。

---

## 排查后仍无法连接？

请登录面板 [提交工单](https://app.starbridge.fun/#/ticket)，附上设备系统、客户端名称与版本、出错时间以及脱敏后的报错文字。完整指南请见官网：[https://starbridge.fun/guides/vpn-setup/](https://starbridge.fun/guides/vpn-setup/)
