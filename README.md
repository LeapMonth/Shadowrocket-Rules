> 如需Clash版本 → [请点击此处](https://github.com/LingJingMaster/Clash-Rules)

---

# 小火箭 Shadowrocket Config

一份开箱即用的 小火箭 Shadowrocket 规则配置
- 支持前沿的苹果智能（Apple Intelligence）
- 在新规下的香港券商访问
- 导入后添加自己的节点或订阅即可使用

## 快速开始

1. 复制配置文件的 Raw 链接：
   `https://raw.githubusercontent.com/LeapMonth/Shadowrocket-Rules/refs/heads/main/Shadowrocket.conf`
2. 打开 Shadowrocket → 配置 → 右上角 `+` → 粘贴链接 → 下载
3. 点击已下载的配置，设为使用中（✔️）
4. 首页添加你自己的节点或订阅
5. 连通性测试，选择可用节点连接

也可以扫描下方二维码获取同一配置链接。配置不包含代理节点，导入后需添加自己的节点或订阅。

[<img src="./Shadowrocket.png" width="240" alt="LeapMonth Shadowrocket 配置二维码">](https://raw.githubusercontent.com/LeapMonth/Shadowrocket-Rules/refs/heads/main/Shadowrocket.conf)

## 分流规则

更新已有配置后，请刷新规则集并核对策略组。若客户端保留了旧选择，可手动切换到下表的默认策略。直连失败时，可单独调整对应策略组。

| 服务 | 默认策略 | 覆盖范围 |
|---|---|---|
| 💳 国际支付 | DIRECT | Amazon Pay、PayPal、Wise、Stripe，优先于购物规则 |
| 🛒 海外购物 | DIRECT | 美国 Amazon、eBay 及部分图片域名 |
| 🏦 美国银行 | DIRECT | Chase、Bank of America、Citi、Amex 等 |
| 🏦 汇丰香港、香港银行 | DIRECT | 汇丰香港及其他已收录的香港银行 |
| 📈 券商服务 | DIRECT | 富途、长桥、老虎、盈透、嘉信等，可手动选择香港或美国节点 |
| Ⓜ️ 微软账户 | DIRECT | 个人及工作账户登录、验证与账户管理 |
| Ⓜ️ 微软服务 | 节点选择 | 其余命中 Microsoft 规则的服务 |
| 📧 邮件服务 | DIRECT | Outlook、iCloud 及部分 Yahoo、Yandex 邮件端点 |
| 📧 Gmail | PROXY | Gmail 网页和收发邮件，优先于 Google 规则 |
| 🍏 苹果服务、🍎 苹果推送 | DIRECT | Apple 账户、App Store、iCloud、推送 |
| 🤖 苹果智能 | DIRECT | Apple Intelligence、部分 Siri、搜索及中继域名，可手动切换美国节点 |
| 🤖 AI 服务 | 美国节点 | ChatGPT、Claude 等 |
| 🔍 谷歌服务 | 日本节点 | Google、Gemini 等 |
| 📹 油管视频、📲 电报消息、🐱 代码托管 | 节点选择 | YouTube、Telegram、GitHub 等 |
| 🧱 DNS 防泄露、🛡️ WebRTC 防泄露 | REJECT | 命中拦截规则的请求 |
| 🏠 私有网络、🔒 国内服务 | DIRECT | 局域网、国内规则及 GEOIP CN |
| 🌍 非中国、🐟 漏网之鱼 | PROXY | Global 规则和最终兜底 |

规则按配置顺序匹配。分流依据是请求域名等信息，账户地区不参与判断。第三方登录、验证码等请求可能使用其他策略。购物规则排除 `aws.amazon.com` 及其子域名，也不整体直连 `amazonaws.com` 或 `cloudfront.net`。

## 本仓库规则集

- 购物与支付使用 `Amazon.list`、`Shopping.list`、`Payment.list`
- 美国银行与微软账户使用 `US_Banks.list`、`Microsoft_Direct.list`
- 苹果智能与其他 AI 分别使用 `AppleAI.list`、`AI.list`
- Gmail 与其他邮箱分别使用 `Gmail.list`、`Mail.list`

## 规则集来源

- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) — 主要规则集
- [iab0x00/ProxyRules](https://github.com/iab0x00/ProxyRules) — AI 服务补充规则
- `Apple.list` 基于 blackmatrix7 Apple 规则，并配套加载 `Apple_Domain.list`，补充 iCloud Photos / Apple CDN 直连域名
- `HK_Broker.list` 补充富途 / moomoo / 长桥 / 老虎 / 雪盈 / 盈透 / TradeUP / Schwab 证券域名及交易 IP 段
- `HSBC_HK.list` 与 `HK_Banks_Direct.list` 收录香港银行网站及 App 服务域名

## Star History

[![Star History Chart](https://api.star-history.com/chart?repos=lingjingmaster/shadowrocket-rules&type=date&legend=top-left)](https://www.star-history.com/?repos=lingjingmaster%2Fshadowrocket-rules&type=date&legend=top-left)

## License

MIT
