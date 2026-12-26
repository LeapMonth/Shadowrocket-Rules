# Shadowrocket 分流配置

**默认直连，仅代理明确匹配的服务。** 未收录的 App 和网站默认使用当前 Wi-Fi 或蜂窝网络。TikTok、海外社交平台、Google、GitHub、Telegram 和部分 AI 服务共用 **🚀 节点选择**，地区组均为手动选择。

配置只包含规则。请自行添加 WgetCloud 或其他服务商的节点订阅。

## 导入与更新

[下载 Shadowrocket.conf](https://raw.githubusercontent.com/LeapMonth/Shadowrocket-Rules/refs/heads/main/Shadowrocket.conf) · [查看分流配置](./Shadowrocket.conf)

```text
https://raw.githubusercontent.com/LeapMonth/Shadowrocket-Rules/refs/heads/main/Shadowrocket.conf
```

[<img src="./Shadowrocket.png" width="220" alt="扫码获取上方配置地址">](https://raw.githubusercontent.com/LeapMonth/Shadowrocket-Rules/refs/heads/main/Shadowrocket.conf)

1. 在 Shadowrocket 首页添加节点订阅，选中一个可用节点。
2. 打开「配置」，点右上角「+」，粘贴上方地址，下载并启用配置。也可以扫描二维码获取相同地址。
3. 将首页「全局路由」设为「配置」。在策略组中打开 **🚀 节点选择**，按下表选择一种方式。
4. 从旧版升级时请注意，本版新增了软件更新和开发依赖两份规则，请先更新主配置，再刷新规则集。检查 **🐟 漏网之鱼**、**🛠 开发服务**、Apple、微软、购物和金融组均选中 `DIRECT`。

| 主节点选择 | 生效方式 |
| --- | --- |
| `PROXY`（首选） | 跟随 Shadowrocket 首页选中的节点。日常只需在首页切换。 |
| 香港、台湾、日本、美国、其他节点 | 在对应地区组内手动选定具体节点。首页切换不会替你更改地区组的选择。 |

主节点只保留代理选项。需要单独直连或拒绝时，请调整对应业务组或添加个人规则。地区组按节点名称筛选。若某组为空，检查订阅名称或改用 `PROXY`。手动选择可避免客户端自动测速换线，服务商仍可能改变公网出口。

## IPv6

已开启 `ipv6 = true` 和 `prefer-ipv6 = true`。这是地址族偏好，直连与代理仍由分流规则决定。实际能否使用 IPv6 取决于当前 Wi-Fi、蜂窝网络、DNS 和所选节点。

更新配置后，可在 Wi-Fi 和蜂窝网络下分别测试直连网站与代理服务，在连接记录中核对命中策略。若某一网络下连接变慢或超时，可以先将 `prefer-ipv6` 改为 `false` 做对比，保留 IPv6 支持。

## 默认分流

| 流量 | 默认策略 | 例外及范围 |
| --- | --- | --- |
| 国内服务、局域网 | 直连 | 微信、哔哩哔哩、豆包、DeepSeek、国内域名和中国大陆 IP |
| Apple | 直连 | 账户、App Store、iCloud、推送和 Apple 智能共用苹果服务组。外部 ChatGPT 请求按实际域名分流。 |
| Microsoft | 直连 | 登录、Outlook、Office、OneDrive 共用微软服务组。普通 Bing 搜索直连，已列出的 Copilot 入口和 `sydney.bing.com` 走主节点。 |
| 购物与支付 | 直连 | Amazon 美国站、eBay、PayPal、Wise、Stripe 等。Amazon Pay 跟随海外购物。 |
| 银行与券商 | 直连 | 美国银行、香港银行、汇丰和券商可分组调整。渣打按主机名匹配，`www.sc.com` 的其他地区页面也会命中香港银行组。 |
| 其他邮件 | 直连 | 规则覆盖的 Yahoo、Yandex 等邮件端点 |
| [📦 软件更新](./SoftwareUpdate.list) | 主节点 | Clash Verge 新旧镜像、GitHub 发布资源、VS Code、Chrome 和 iTerm2 下载 |
| [🧰 开发依赖](./DevDependencies.list) | 主节点 | Homebrew、GHCR、PyPI、Cargo、Rust、Go 模块和 Maven Central |
| 🛠 开发服务 | 直连 | GitLab、npm、Jira、Trello、Bitbucket、AWS 控制台等。切换此组会影响整组服务。 |
| Google、Gmail、YouTube、Gemini | 主节点 | 同一入口，无需分别设置 |
| ChatGPT、Claude、Telegram、GitHub 等 | 主节点 | [GitHub 专用列表](./GitHub.list) 不含 npm。AI 规则保留已知业务主机，移除了通用日志、客服和部分共享语音域名。 |
| TikTok、Meta、X 等 | 主节点 | 见下方平台清单。抖音及其国内媒体域名仍默认直连。 |
| HTTPDNS、部分 WebRTC 流量 | 拒绝 | 微信 DNS 和个人规则可以例外放行 HTTPDNS。指定 UDP 端口的国内流量优先放行 |
| 🐟 漏网之鱼 | 直连 | 其余未匹配请求。可切换到主节点或拒绝。 |

## 下载分流

「📦 软件更新」与「🧰 开发依赖」可独立切换为直连。个人规则与 HTTPDNS 拦截仍优先。Apple、微软账户、npm、AWS 和兜底策略不变。若公共代理被限流，可只将对应下载组切换为 `DIRECT`。

规则按主机名匹配。同一主机上的其他请求也会跟随该组，例如 `pypi.org` 页面和 `ghcr.io` 上的非 Homebrew 镜像。GitHub 主站、Raw 和第三方重定向按各自域名分流，不保证仅切换一个组就能改变整个下载链路。

## 海外平台代理清单

下列规则共用 **🚀 节点选择**。调整该组即可统一切换，无需逐个选择地区。

| 规则文件 | 覆盖范围 |
| --- | --- |
| [TikTok.list](./TikTok.list) | TikTok 国际版、Shop、LIVE、短视频及静态资源 |
| [Meta.list](./Meta.list) | Facebook、Messenger、Instagram、Threads、WhatsApp |
| [Twitter.list](./Twitter.list) | X、Twitter、短链接与媒体 |
| [Reddit.list](./Reddit.list) | Reddit、图片、视频和分享链接 |
| [Discord.list](./Discord.list) | Discord、邀请链接和附件 |
| [Messaging.list](./Messaging.list) | Signal、LINE |
| [Knowledge.list](./Knowledge.list) | Wikipedia、Wikimedia、Medium |
| [Dropbox.list](./Dropbox.list) | Dropbox、文件传输与分享 |
| [Twitch.list](./Twitch.list) | Twitch、直播播放器与静态资源 |
| [Pinterest.list](./Pinterest.list) | Pinterest、图片和短链接 |

**TikTok 与抖音**　`tiktokd.net` 和 `tiktokd.org` 先匹配 TikTok 规则。字节跳动的共享域名、CloudFront 和 Akamai 不整体走代理。实际可用性还受平台地区政策、设备和网络环境影响。

**语音与视频通话**　UDP 3478、5349、19302–19309 的规则优先于平台域名。中国大陆目标默认直连，其他目标默认拒绝。若消息正常但通话失败，请先检查连接记录是否命中「WebRTC 防泄露」以及节点是否支持 UDP。切换该组会影响所有使用这些端口的应用。

## 新网站打不开时

1. 在连接记录中查看目标域名和命中策略。直连失败不会自动重试代理。
2. 如果命中「漏网之鱼」，可以临时选「节点选择」测试。测试期间其他未匹配请求也会走代理，完成后恢复 `DIRECT`。
3. 只想代理某个网站时，将具体域名写入 [Personal_Proxy.list](./Personal_Proxy.list)，无需长期切换整个兜底组。即使网站能打开，登录、语音或验证码仍可能依赖其他域名。

## 匹配顺序与例外

规则从上到下匹配。想知道某次请求为什么走代理，先在连接记录中查看目标域名和命中策略。

1. 优先处理指定 UDP 端口、显式拦截和局域网。微信的 `dns.weixin.qq.com`、`dns.weixin.qq.com.cn` 和 `119.29.29.98/31` 使用国内服务组，默认允许访问这两个域名和两个 IP。
2. 个人直连、个人代理先于通用 HTTPDNS 拦截。添加例外可能放行应用自己的 DNS 请求，建议按具体主机名配置。
3. 先匹配软件更新和开发依赖，再匹配微信、百度、淘宝等高频国内服务。随后匹配开发工具、购物、金融、Apple、AI 与微软，再处理 TikTok、海外社交和通信平台、Google、GitHub 等服务及其他邮件。
4. 国内域名表放在明确的服务规则之后，避免 `.cn`、`aliyuncs.com` 等宽泛后缀覆盖 Google 和代码托管服务。未归类的 `windows.net` 和 `akadns.net` 主机跟随漏网之鱼。
5. 其余请求先查国内域名和国内规则，再按 `GEOIP,CN` 判断。国内目标走国内服务，其余交给漏网之鱼。两组默认都直连，临时调整兜底时国内流量仍可保持直连。

[Apple](./Apple.list) 和 [Microsoft](./Microsoft_Direct.list) 采用本仓库维护的常用服务清单。共享云服务和 CDN 只按已知业务主机匹配，未收录的域名继续走后续规则。登录、网页和第三方资源可能使用不同的域名。

### 自定义规则

只需在对应文件中每行添加一条规则，策略由主配置指定。两份列表同时命中时，直连优先。

| 文件 | 用途 | 格式示例 |
| --- | --- | --- |
| [Personal_Direct.list](./Personal_Direct.list) | 强制直连单个域名 | `DOMAIN,login.example.com` |
| [Personal_Proxy.list](./Personal_Proxy.list) | 主域名及子域名走主节点 | `DOMAIN-SUFFIX,example.org` |

提交到订阅所指向的分支后，在手机上刷新规则集。此仓库公开，请勿写入订阅密钥、账号或敏感内部地址。共享云平台优先按具体主机名添加例外。

## 验证与排查

- **升级后仍走旧节点**　检查全局路由、当前启用的配置、规则集更新时间和策略组已保存的选择。
- **同一个 App 出现多个出口**　区分账户、第三方登录和图片等域名。优先检查实际登录请求，按需添加精确例外。
- **想确认出口是否稳定**　先确认测试网站命中主节点，再比较重连、切换 Wi-Fi 与蜂窝网络、刷新订阅前后的公网 IP。单次网页测试只能说明该次请求的出口。

## 第三方规则与本地修订

2026-12-25 对照 [blackmatrix7 上游快照](https://github.com/blackmatrix7/ios_rule_script/tree/0b6897dc17e0c513d25449c935a9694818e32f0c/rule/Shadowrocket) 核对了 9 份第三方规则。现在共加载 39 份列表，其中 35 份由本仓库提供，4 份直接引用上游。下表条数不计空行与注释。

### 本仓库维护的 5 份修订版

| 文件 | 上游 → 本版 | 修订内容 |
| --- | ---: | --- |
| [Telegram](./Telegram.list) | 40 → 33 | 保留 19 个服务域名后缀。按 [Telegram 官方清单](https://core.telegram.org/resources/cidr.txt) 写入 9 个 IPv4 和 5 个 IPv6 网段，移除宽泛 ASN、关键词和部分第三方客户端规则。 |
| [YouTube](./YouTube.list) | 190 → 177 | 仅按域名匹配，移除关键词和 User-Agent。重复的两个域名后缀和三个 IP 段由 [Google.list](./Google.list) 处理。 |
| [BiliBili](./BiliBili.list) | 127 → 122 | 移除 4 条 User-Agent 匹配和重复的 `203.107.1.0/24` 直连规则。该网段仍由 BlockHttpDNS 拦截。 |
| [GitLab](./GitLab.list) | 6 → 4 | 保留 GitLab 和资源域名，Gitter 不再跟随开发服务组。 |
| [Atlassian](./Atlassian.list) | 5 → 4 | 保留 Atlassian、Bitbucket 和 Trello，其他平台共用的 `statuspage.io` 不再跟随开发服务组。 |

这 5 份文件不会自动跟随上游变动。维护 Telegram 时需同时核对官方 IPv4 和 IPv6 网段。如果第三方客户端的独立服务无法直连，可根据连接记录将对应主机加入 [Personal_Proxy.list](./Personal_Proxy.list)。

### 直接引用上游的 4 份列表

这些地址跟随上游 `master` 分支。下表日期取自核对时的文件头，客户端缓存时间可能不同。

| 列表 | 上游日期 | 条数 | 用途 |
| --- | --- | ---: | --- |
| Lan.list | 2026-10-20 | 142 | 私有网络，覆盖 IPv6 回环、唯一本地、链路本地和组播。 |
| BlockHttpDNS.list | 2025-06-06 | 63 | HTTPDNS 拦截，含 4 条 IPv6 地址。微信和个人例外优先。 |
| China_Domain.list | 2026-06-22 | 3689 | 国内域名，优先级低于已配置的海外服务和共享域名例外。 |
| China.list | 2026-06-22 | 63 | 国内补充规则，含 `.cn`、`.ms` 和关键词。与国内域名表配套使用。 |

## 来源与许可

基于 [LingJingMaster/Shadowrocket-Rules](https://github.com/LingJingMaster/Shadowrocket-Rules)，使用 [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) 的第三方规则，部分 AI 规则参考 [iab0x00/ProxyRules](https://github.com/iab0x00/ProxyRules)。新增平台域名参考 [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community/tree/master/data)，筛选后由本仓库维护。其余外部规则集会独立更新。

上述 5 份修订版保留上游署名和 [GPL v2 许可证](./LICENSES/blackmatrix7-GPL-2.0.txt)，各文件头附原始版本地址和修改日期。

[项目 MIT 许可证](./LICENSE) · [原作者的 Clash 配置](https://github.com/LingJingMaster/Clash-Rules)
