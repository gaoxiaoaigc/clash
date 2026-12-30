# Mihomo 与 Shadowrocket 多端分流配置

这里维护两套个人网络配置。**日常分流**按服务选择出口，家里和办公室的 OpenClash 也用这套规则。**异地回流**用于在外访问两地内网、Tailscale 设备，或借用某一地的网络出口。

仓库提供模板和规则。实际使用还需要自己的节点订阅。回流还需要在目标路由器上部署对应的接入服务。

## 选择配置

| 使用场景 | 仓库模板 | Sub-Store 文件 | 节点来源 |
| --- | --- | --- | --- |
| 两地 OpenClash | [Mihomo-MRS.yaml](./Mihomo-MRS.yaml) | `mihomo-mrs-ts` | 经 Tailscale 获取 `all-sub` |
| macOS / Android 日常使用 | [Mihomo-MRS.yaml](./Mihomo-MRS.yaml) | `mihomo-mrs` | `all-sub` |
| FlClash / Mihomo 异地回流 | [Mihomo-Local.yaml](./Mihomo-Local.yaml) | `mihomo-local` | 内嵌 `local-router` 节点 |
| iOS 日常使用 | [Shadowrocket.conf](./Shadowrocket.conf) | `shadowrocket-conf` | 首页另加 `all-sub` |
| iOS 异地回流 | [Shadowrocket-Local.conf](./Shadowrocket-Local.conf) | `shadowrocket-local` | 首页另加 `local-router` |

Sub-Store 从本仓库 `main` 分支读取四份模板。两份 Mihomo 日常配置共用同一模板，区别在于获取订阅的路径。两台路由器使用内网版，公网版作为停用的备用订阅。

- **Mihomo 客户端**可分别导入日常和回流配置，按需切换。直接使用仓库文件时，日常版要替换 `proxy-providers.all-nodes.url`，回流版要填入 `proxy-providers.all-nodes.payload`。节点名称须匹配对应组的筛选条件。
- **Shadowrocket** 在首页添加两份节点订阅，在「配置」页添加两份配置。外出时切换到回流配置，再到 `local-router` 选择地点。只切换首页节点不会改变分流规则。

## 日常分流

进入规则引擎的连接按顺序匹配，**第一条命中的规则决定策略组**。例如，Apple Intelligence 先于常规 Apple 服务匹配，测速域名先于自定义直连列表匹配。未被前面规则接管的私网和国内目标默认直连，其余流量交给「国外」组。

| 策略组 | 模板首选项 | 选择方式 |
| --- | --- | --- |
| AI-Proxy、AppleAI、Proxy-Safe、tiger-trade | `lyd-t3` | 按订阅顺序选择可用的 T3 路径 |
| Proxy-Quick、GitHub、YouTube、X、Roblox、SpeedTest、国外 | `lyd-sv` | 在美西直出节点中自动测速选择 |
| 海外游戏（含 Discord） | `lyd-sv-game` | 手选 REALITY 或 Hysteria2，避免对局中因测速切换线路 |
| Cursor | `lyd` | 在自建节点中自动测速选择 |
| TikTok（含部分 CapCut 国际域名） | `lyd-t3` | 默认沿用 T3 路径，也可手动切换 |
| Direct、国内 | `DIRECT` | 默认直连 |

表中列的是模板首选项。客户端可能保留上次的手动选择。AI-Proxy、AppleAI、Proxy-Safe 和 tiger-trade 没有提供 `DIRECT` 选项，但可以改选其他代理组或 `REJECT`。需要固定出口时，应核对当前选择和实际出口 IP。

### 节点与规则来源

`lyd-t3` 按名称筛选节点并排除 `worker`。建议在 Sub-Store 中按 `sv-reality-t3 → sv-hy2-t3 → t3-reality-direct → ali-* → us-east-*` 排序。`lyd-sv-t3` 只使用前两类中转线路。`lyd-sv` 和 `lyd-sv-game` 使用 `sv-reality-direct` 与 `sv-hy2-direct`。测速只检查测试地址的响应，游戏 UDP 连通性需单独验证。

日常订阅 `all-sub` 与回流订阅 `local-router` 分开维护。Shadowrocket 的「所有-自动」额外排除了 `home31-` 和 `work32-`，Mihomo 日常模板的同名组依赖订阅本身分离。

两端主要使用 [MetaCubeX 规则库](https://github.com/MetaCubeX/meta-rules-dat) 和 [blackmatrix7 游戏规则](https://github.com/blackmatrix7/ios_rule_script)。Mihomo 主要读取二进制 `.mrs`，Shadowrocket 使用文本列表，国内规则采用精简域名表和 `GEOIP,CN`。两端的匹配结果可能有差异。

| 本仓库维护的规则 | 命中策略组 | 典型用途 |
| --- | --- | --- |
| [G-Proxy-Safe.list](./G-Proxy-Safe.list) | Proxy-Safe | Claude 登录与风控、Cloudflare、Zed 等 |
| [G-Proxy-Quick.list](./G-Proxy-Quick.list) | Proxy-Quick | Homebrew、Vercel、Arc 等 |
| [G-Proxy-SpeedTest.list](./G-Proxy-SpeedTest.list) | SpeedTest | 单独指定测速站点的出口 |
| [G-Direct.list](./G-Direct.list) | Direct | Chatterfly、Tailcat、Jump Desktop、国服游戏、Google Play 下载节点等 |
| [tiger-trade.list](./tiger-trade.list) | tiger-trade | 老虎证券交易、区域门户和备用域名 |

### DNS 与域名识别

Mihomo 日常模板开启 Fake-IP 和 IPv6。阿里、腾讯的加密 DNS 服务域名优先直连，避免解析回环。`g-direct`、`apple` 和 `cn` 规则集指定使用这两家服务。其他域名使用默认解析配置，结合 `fallback-filter` 判断是否采用 Google 或 Cloudflare 的备用结果。

私网、国内域名以及部分 STUN、游戏主机和远程桌面域名排除在 Fake-IP 之外。HTTP、TLS 和 QUIC 嗅探会跳过部分米家、Apple 推送和 Jump Desktop 域名。**返回真实 IP 和选择直连是两件事**，流量出口仍取决于路由及分流规则。

## 异地回流

在 `local-router` 手选「Home31 自动」或「Work32 自动」，也可以指定单条线路。自动组只在所选地点内切换。**选的是接入地点，两处内网都能从该入口访问**，前提是两地子网互通且目标允许访问。

| 目标 | 回流配置的处理方式 |
| --- | --- |
| 回流入口域名、国内 DNS 上游 | 从当前网络直连，避免连接绕回自身 |
| 两地内网、`ts.net`、Tailscale IPv4 / IPv6 地址段 | 优先送到所选路由器，再由它访问目标 |
| Tailcat 公共中继与 STUN 探测 | 从当前网络直连，避免绕回所选路由器 |
| `tailscale.com`、其他私网和命中国内规则的目标 | 从当前网络直连 |
| 其余流量 | 送回所选路由器，沿用它的日常分流规则和当前出口选择 |

**普通业务域名只在日常规则中维护。** 回流模板只做基础分流，不逐个补充应用域名，也不引入整份 `G-Direct.list`。例如，手机访问 `hub-cq.chatterfly.com` 时，如果回流模板没有匹配到国内规则，就交给软路由，由软路由按 `G-Direct.list` 选择直连。此时手机显示 `local-router` 是正常的。

例如，出差时选「Home31 自动」，访问办公室设备会先到家里的路由器，再通过两地子网路由到办公室。访问命中国内规则的网站仍走出差地网络。手机无需同时开启 Tailscale VPN。

每地有 REALITY 和 Hysteria2 两种协议，各有 IPv6、IPv4 两条路径，节点名如 `home31-reality-v6`。Shadowrocket 写明了回退顺序 `reality-v6 → hy2-v6 → reality-v4 → hy2-v4`。Mihomo 按订阅顺序回退，建议保持相同排序。只有 Mihomo 回流模板设置了 `empty-fallback: REJECT`，用于处理筛选后没有候选节点的情况。

## 路由器本地配置

两台 iStoreOS 路由器上的 OpenClash 都运行 Mihomo，使用 Fake-IP TUN，启用 IPv6、IPv6 DNS 和 IPv6 UDP 代理。以下设置由各台路由器单独维护，复制仓库模板无法复现完整部署。

- **大陆地址绕过**在 Mihomo 之前生效。两台路由器都在 IPv4 绕过例外中加入了 `skytigris.cn`、`ftfast.com` 和 `tigerbbs.com`，让这些老虎证券域名继续进入分流引擎。
- **回流入口**由 OpenClash 本机覆写脚本加入。脚本配置 REALITY 和 Hysteria2 监听，仅为这两个认证入口增加两地内网及 Tailscale 的访问规则，并为本网络的 MagicDNS 域名单独指定解析服务。
- **防火墙**为 Tailscale 隧道保留绕过规则，办公室另有 Jump Desktop 例外。两地使用独立的 nftables 断流保护，具体放行范围由各自的防火墙决定。

## 修改后如何生效

| 改动 | 更新方式 | 核对内容 |
| --- | --- | --- |
| 已引用的五份自定义列表 | 发布到 `main` 后，Mihomo 日常配置每小时尝试刷新。上游 MRS 和游戏列表每 24 小时尝试刷新 | 查看规则集更新时间和连接命中的策略组 |
| 日常节点或排序 | Mihomo 的 `all-nodes` 每小时尝试刷新。Shadowrocket 单独更新节点订阅 | 确认组内有节点，回退顺序符合预期 |
| 策略组、DNS、规则顺序或新增规则集 | 更新对应模板，确认 Sub-Store 已读取新版，再更新受影响客户端的完整配置 | 核对实际选择、DNS 和代表性连接的出口 |
| 回流节点 | Mihomo 重新拉取含节点的 `mihomo-local`，Shadowrocket 更新 `local-router` 订阅 | 分别从两个入口测试两地内网、Tailscale 和互联网出口 |

两台 OpenClash 都关闭了整份配置的定时更新。修改日常主模板后，需分别手动更新配置订阅 `mihomo-mrs`（来源为 `mihomo-mrs-ts`），再核对本机回流入口与手动选择。仅刷新节点不会加载新模板。

提交前检查暂存差异。私有订阅地址、令牌、节点凭据、私钥和完整运行配置留在仓库之外。[.gitignore](./.gitignore) 只覆盖部分导出文件名。
