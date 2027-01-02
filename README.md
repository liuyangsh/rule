# 多端通用分流与去广告配置（Quantumult X / Loon / Surge / Shadowrocket / Egern / Stash）

一套经过长期实测调优的轻量级 iOS / macOS 代理客户端配置方案，开箱即用。已移除所有个人隐私、机场订阅链接、自建节点组及特定家庭 Wi-Fi 信息，**替换你自己的机场订阅链接即可直接使用**。

---

## 目录结构

| 客户端 | 配置文件 | 格式 |
| --- | --- | --- |
| **Quantumult X** | [`QuantumultX/QuantumultX.conf`](./QuantumultX/QuantumultX.conf) | INI |
| **Loon** | [`Loon/Loon.conf`](./Loon/Loon.conf) | INI |
| **Surge** | [`Surge/Surge.conf`](./Surge/Surge.conf) | INI |
| **Shadowrocket（小火箭）** | [`Shadowrocket/Shadowrocket.conf`](./Shadowrocket/Shadowrocket.conf) | INI |
| **Egern** | [`Egern/Egern.yaml`](./Egern/Egern.yaml) | YAML |
| **Stash** | [`Stash/Stash.yaml`](./Stash/Stash.yaml) | YAML |

---

## 核心设计亮点

1. **精简实用的 8 大策略组**
   - **`AI故转`**：OpenAI、Claude / Anthropic、Gemini、Copilot、Google Voice 专用故障转移组（优先 `美国自动` → `美国手动` → `国外最快`），保障 AI 服务不断连。
   - **`美国故转`**：Google、Meta 系（Facebook / Instagram / WhatsApp / Threads）、Apple Intelligence / Apple News、Telegram、GitHub、Spotify、Reddit、Tailscale 控制面通用美国故障转移组。
   - **`YouTube` / `TikTok` / `Twitter`**：高频流媒体与社交应用独立手选组（支持在 `美国自动`、`美国手动`、`国外最快` 间快速切换）。
   - **`美国自动`**：按延迟自动优选美国节点（`url-test`，容差 `20ms`）。
   - **`美国手动`**：手动指定美国节点。
   - **`国外最快`**：全节点池（自动过滤剩余流量/到期等提示节点）测速兜底。
2. **微信防断流 / 防图片发不出红点优化**
   - 将微信核心域名（`weixin.qq.com`、`wx.qq.com`、`qpic.cn`、`qlogo.cn`）加入跳过假 IP / 真实 IP 列表，并将腾讯微信媒体 CDN IP 段（`203.205.128.0/17`、`129.226.0.0/16`、`43.132.0.0/14`、`101.32.0.0/16`）强制直连，解决部分网络下微信图片/视频发送卡死的问题。
3. **YouTube QUIC 屏蔽（TCP 强制）**
   - 在 Surge、Shadowrocket、Stash、Egern 中内置屏蔽 YouTube UDP 443（QUIC），强制走 HTTP/2 TCP，避免海外节点 UDP 限速导致视频缓冲卡顿。
4. **轻量去广告 & 扫描全能王（CamScanner）去广告**
   - 默认集成 **秋风广告规则（AWAvenue Ads Rule / AdvertisingLite）**，轻量不误杀。
   - 全端内置 **扫描全能王（CamScanner）** MitM + 脚本去广告配置。

---

## 快速上手

1. 下载对应客户端的配置文件。
2. 将配置文件中的订阅占位符 `https://your-subscription-url.example.com/sub` 替换为你自己的机场订阅链接：
   - **Quantumult X**：修改 `[server_remote]` 中的链接
   - **Loon**：修改 `[Remote Proxy]` 中的 `机场订阅 = ...`
   - **Surge / Shadowrocket**：修改 `[Proxy Group]` 中 `美国自动`、`美国手动`、`国外最快` 的 `policy-path=...`
   - **Egern**：修改 `policy_groups` → `Subscription` → `urls`
   - **Stash**：修改 `proxy-providers` → `机场订阅` → `url`
3. 导入对应客户端即可使用。

### 开启扫描全能王（CamScanner）去广告
1. 在客户端中打开 **MitM（HTTPS 解密）** 并生成/安装 CA 证书。
2. 前往 iOS **设置 → 通用 → 关于本机 → 证书信任设置**，开启该证书的完全信任。

---

## 进阶：搭配家里软路由防双重代理（可选）

如果你家里已经部署了透明代理软路由（如 OpenWrt + Mihomo / OpenClash / glash），希望手机连家里 Wi-Fi 时**不经过双重代理**，同时又想保留客户端的去广告与 MitM 脚本：

- **Quantumult X**：在 `[general]` 取消注释并配置 `running_mode_trigger = filter, filter, 你的Wi-Fi名称:all_direct`。
- **Loon / Surge / Egern**：将入口策略组外层包一层 `ssid`（Loon / Surge）或 `conditional`（Egern）策略组，设置 `你的Wi-Fi名称 = DIRECT`。
- **Stash**：在 `proxy-groups` 或系统设置中配合 SSID 触发规则切换为直连。
