# Shadowrocket 分流配置

适合主要在中国大陆使用 iPhone 的用户。国内网站、Apple、微软常规服务、购物和金融服务默认直连。需要代理的流量共用 **🚀 节点选择**，地区组均为手动选择。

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
4. 从旧版升级时，更新主配置和规则集。检查两份个人规则均已加载，并核对 Apple、微软、购物和金融组是否保留了旧选择。

| 主节点选择 | 生效方式 |
| --- | --- |
| `PROXY`（首选） | 跟随 Shadowrocket 首页选中的节点。日常只需在首页切换。 |
| 香港、台湾、日本、美国、其他节点 | 在对应地区组内手动选定具体节点。首页切换不会替你更改地区组的选择。 |
| `DIRECT` 或 `REJECT` | 所有跟随主节点的请求统一直连或拒绝。排查问题后记得恢复。 |

地区组按节点名称筛选。若某组为空，检查订阅名称或改用 `PROXY`。手动选择可避免客户端自动测速换线，服务商仍可能改变公网出口。

## 默认分流

| 流量 | 默认策略 | 例外及范围 |
| --- | --- | --- |
| 国内服务、局域网 | 直连 | 微信、哔哩哔哩、豆包、DeepSeek、国内域名和中国大陆 IP |
| Apple | 直连 | 账户、App Store、iCloud、推送和 Apple 智能共用苹果服务组。外部 ChatGPT 请求按实际域名分流。 |
| Microsoft | 直连 | 登录、Outlook、Office、OneDrive 共用微软服务组。AI 列表中的 Copilot 和部分 Bing 域名走主节点。 |
| 购物与支付 | 直连 | Amazon 美国站、eBay、PayPal、Wise、Stripe 等。Amazon Pay 优先匹配支付，AWS 控制台走主节点。 |
| 银行与券商 | 直连 | 已收录的美国银行、香港银行、汇丰和券商可分组调整。 |
| 其他邮件 | 直连 | 规则覆盖的 Yahoo、Yandex 等邮件端点 |
| Google、Gmail、YouTube、Gemini | 主节点 | 同一入口，无需分别设置 |
| ChatGPT、Claude、Telegram、GitHub 等 | 主节点 | 未命中其他规则的流量也走主节点 |
| HTTPDNS、部分 WebRTC 流量 | 拒绝 | 仅限命中拦截规则的请求，指定 UDP 端口的国内流量优先放行 |

## 匹配顺序与例外

规则从上到下匹配。想知道某次请求为什么走代理，先在连接记录中查看目标域名和命中策略。

1. 先处理 UDP 端口、HTTPDNS 拦截和局域网，再匹配个人例外。
2. 微信、百度、淘宝、京东等常用国内服务优先。支付、购物、微软、银行、券商和 Apple 等与国内域名表有重叠的服务先归入各自策略组，再查询国内域名表。
3. 接着匹配 Google 等代理服务、Apple 补充规则和其他邮件。较宽的国内规则包含整个 `.cn` 后缀，因此排在 `google.cn` 等例外之后。
4. 最后用 `GEOIP,CN` 判断剩余目标，命中则走国内服务，其余交给主节点。新版不再加载两份 Global 列表。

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

## 来源与许可

基于 [LingJingMaster/Shadowrocket-Rules](https://github.com/LingJingMaster/Shadowrocket-Rules)，使用 [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) 的第三方规则，部分 AI 规则参考 [iab0x00/ProxyRules](https://github.com/iab0x00/ProxyRules)。第三方列表会独立更新。

[MIT 许可证](./LICENSE) · [原作者的 Clash 配置](https://github.com/LingJingMaster/Clash-Rules)
