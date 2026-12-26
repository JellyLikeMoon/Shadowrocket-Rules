# 小火箭 Shadowrocket Config

一份开箱即用的 小火箭 Shadowrocket 规则配置（Fork 自 LingJingMaster 并按个人分流习惯定制）：
- 新增 `🇸🇬 新加坡节点`（自动测速）作为各常用策略组的可选节点
- 新增 `🇺🇸 美国AI`（手动选择美国节点），供 `🤖 AI 服务` 默认使用
- 所有 Google 关联服务（含 YouTube、Google 翻译、Gemini、AI Studio、Antigravity 等）统一归口 `🔍 谷歌服务`
- 其他主流国外 AI 服务统一走 `🤖 AI 服务`，国内 AI（豆包、DeepSeek 等）保持直连
- 支持前沿的苹果智能（Apple Intelligence）与香港券商访问
- 导入后添加自己的节点或订阅即可使用

## 快速开始

1. 复制配置文件的 Raw 链接：
   `https://raw.githubusercontent.com/JellyLikeMoon/Shadowrocket-Rules/refs/heads/main/Shadowrocket.conf`
2. 打开 Shadowrocket → 配置 → 右上角 `+` → 粘贴链接 → 下载
3. 点击已下载的配置，设为使用中（✔️）
4. 首页添加你自己的节点或订阅
5. 连通性测试，在 `🇺🇸 美国AI` 中按需手动选定稳定的美国 AI 节点后连接

## 地区策略组

| 策略组 | 类型 | 说明 |
|--------|------|------|
| 🇭🇰 香港节点 | `url-test` | 自动优选香港节点 |
| 🇹🇼 台湾节点 | `url-test` | 自动优选台湾节点 |
| 🇯🇵 日本节点 | `url-test` | 自动优选日本节点 |
| 🇸🇬 新加坡节点 | `url-test` | 自动优选新加坡节点，作为常用分流组可选项 |
| 🇺🇸 美国节点 | `url-test` | 自动优选美国节点 |
| 🇺🇸 美国AI | `select` | 基于美国节点正则筛选，支持手动固定干净的美国节点给 AI 服务 |
| 🌐 其他节点 | `url-test` | 自动排除港/台/日/新/美后的其余地区节点 |

## 分流规则与默认策略

| 优先级 | 服务 | 默认策略 | 可选策略 |
|--------|------|----------|----------|
| 1 | 🛡️ WebRTC 防泄露（非国内 UDP STUN/TURN） | REJECT | 🚀 节点选择、PROXY、DIRECT |
| 2 | 🧱 DNS 防泄露（HTTPDNS） | REJECT | 🚀 节点选择、DIRECT |
| 3 | 📧 邮件服务（IMAP / POP3 / SMTP，保留 Gmail 等客户端端点） | PROXY | DIRECT、🚀 节点选择、🇯🇵 日本节点、🇸🇬 新加坡节点、🇭🇰 香港节点、REJECT |
| 4 | 🔍 谷歌服务（含 YouTube、Google 翻译、Gemini、AI Studio 等全部 Google 关联域名） | 🇺🇸 美国节点 | 🇺🇸 美国AI、🇸🇬 新加坡节点、🇭🇰 香港节点 |
| 5 | 🤖 AI 服务（ChatGPT、Claude、Grok、Apple Intelligence、Copilot、Cursor、Perplexity、Midjourney 等国外非 Google AI） | 🇺🇸 美国AI | 🇺🇸 美国节点、🇸🇬 新加坡节点、🚀 节点选择、PROXY、DIRECT、REJECT |
| 6 | 🔒 哔哩哔哩 | DIRECT | 同 🔒 国内服务 |
| 7 | 🏠 私有网络 / 局域网 | DIRECT | 🚀 节点选择、REJECT |
| 8 | 🎵 TikTok（含 TikTok / 海外字节跳动 API 与全部 CDN、CapCut / Lemon8 / Lark 等） | 🇺🇸 美国节点 | PROXY |
| 9 | 📲 电报消息 | 🇸🇬 新加坡节点 | 🇯🇵 日本节点、🇭🇰 香港节点、🇹🇼 台湾节点 |
| 10 | 🐱 代码托管（GitHub、GitLab、Atlassian） | 🇺🇸 美国节点 | 🇺🇸 美国AI、🇭🇰 香港节点、🇸🇬 新加坡节点、PROXY |
| 11 | Ⓜ️ 微软服务 | DIRECT | 🇭🇰 香港节点、🇺🇸 美国节点、PROXY |
| 12 | 🏦 汇丰香港（含 Reward+） | DIRECT | 🇭🇰 香港节点、🚀 节点选择、PROXY、REJECT |
| 13 | 🏦 香港银行 | DIRECT | 🇭🇰 香港节点、🚀 节点选择、PROXY、REJECT |
| 14 | 📈 券商服务（富途 / moomoo / 长桥 / 老虎 / 雪盈 / 盈透） | 🇭🇰 香港节点 | DIRECT、🚀 节点选择、PROXY、REJECT |
| 15 | 🍎 苹果推送（含 TCP 5223） | 🇺🇸 美国节点 | DIRECT |
| 16 | 🍏 苹果服务 | DIRECT | 🚀 节点选择、🇸🇬 新加坡节点、PROXY、REJECT |
| 17 | 🔒 国内服务（含豆包、DeepSeek 等国内 AI） | DIRECT | 🚀 节点选择、REJECT |
| 18 | 🌍 非中国（境外流量） | PROXY | 🚀 节点选择、🇸🇬 新加坡节点、🇭🇰 香港节点、🇺🇸 美国节点、DIRECT |
| 19 | GEOIP CN | DIRECT | 同 🔒 国内服务 |
| 20 | 🐟 漏网之鱼（兜底） | PROXY | 🚀 节点选择、🇸🇬 新加坡节点、🇭🇰 香港节点、🇺🇸 美国节点、DIRECT |

## Apple 智能与 Siri

已整合 [AppleFlow](https://github.com/Kianuni/AppleFlow) 的 Siri 直连和真实 IP 设置，无需叠加模块。普通 Siri、听写和 Spotlight 搜索直连，在线 Siri AI（`api-siri-prod.apple.com`）、私有云计算（PCC）及相册高质量消除走 🤖 AI 服务。苹果推送仍由 🍎 苹果推送 策略组控制。

请同时更新主配置和 `AI.list`，然后重新连接。仅刷新规则集不会应用新的 DNS 设置。配置保留 `block-quic = all-proxy`，如需排查 PCC 连接问题，可在支持 UDP 的节点上临时测试 `always-allow`，该设置会影响所有代理连接。

## 规则集来源

- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) — 主要规则集（含 `YouTube.list` 并归入 `🔍 谷歌服务`）
- [iab0x00/ProxyRules](https://github.com/iab0x00/ProxyRules) — AI 服务补充规则参考
- `Google.list` 基于 blackmatrix7 Google 规则，补充 Google AI、`.goog` / `.gle` 顶级域及开发平台域名
- `AI.list` 统一维护非 Google 的国外主流 AI 服务规则（含 Apple Intelligence、OpenAI、Anthropic、xAI、Copilot、Cursor、Windsurf、Perplexity、Midjourney、Poe、Mistral、Hugging Face、ElevenLabs、Suno、Runway 等）
- `TikTok.list` 收录 TikTok 及海外字节跳动全量网站、API、静态/直播 CDN 及海外生态应用（CapCut / Lemon8 / Hypic / Lark / BytePlus 等），不劫持国内抖音/头条/飞书/豆包流量
- `Mail.list` 收录 Apple、Gmail、Outlook、Yahoo、Yandex 的邮件协议端点
- `Apple.list` 基于 blackmatrix7 Apple 规则，并配套加载 `Apple_Domain.list`，补充 iCloud Photos / Apple CDN 直连域名
- `HK_Broker.list` 补充富途 / moomoo / 长桥 / 老虎 / 雪盈 / 盈透 / TradeUP / Schwab 证券域名及交易 IP 段
- `HSBC_HK.list` 与 `HK_Banks_Direct.list` 收录香港银行网站及 App 服务域名

## License

MIT
