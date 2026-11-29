# Changelog

## V5.3

- 校验器适配 TUN-only 配置：`redir-port` 与 `tproxy-port` 改为可选，`mixed-port` 仍为必需；可选端口一旦声明仍校验范围和重复。
- `allow-lan` 允许省略并沿用 Mihomo 默认 `false`，但显式设置为 `true` 时校验失败；保留不向局域网开放本机代理端口的安全边界。
- 更新 README、Mihomo 设计说明和回归测试；故障注入测试增至 25 项，合法配置变体增至 11 项。

## V5.2

- Mihomo TUN 栈从 `mixed` 调整为官方建议的 `mips`；显式固定 `congestion-controller: cubic`。该参数仅对 MIPS 栈生效，CUBIC 与核心默认值保持一致。
- 同步更新主配置、TUN 策略校验、回归测试、README 与 Mihomo 设计说明；继续以 Mihomo v1.19.33 作为 CI 核心版本。

## V5.1

- CI 内核升级至 Mihomo v1.19.33，与当前使用版本对齐；保留现有 Mihomo 配置文件及其 `strict-route: true`、`dns-mode: hijack`。
- TUN 校验支持 `strict-route` 布尔值与 v1.19.33 的 `dns-mode` 合法值，继续拒绝未知字段和非法类型；回归测试覆盖合法选项、可选字段省略及非法值，去除原 strict-route 测试对 auto-route 中文注释的依赖。
- 重新按当前 Shadowrocket 社区手册与 blackmatrix7 上游结构审核小火箭配置。
- 修复 Apple、Global、China 只加载 classical `.list` 的覆盖缺口；按上游要求新增三份 `*_Domain.list`，分别使用 `DOMAIN-SET` 与原 `RULE-SET` 共同加载。
- 新增 `udp-policy-not-supported-behaviour = REJECT`，避免代理策略的 UDP 在节点不支持时静默降级为直连。
- 新增最小 `tun-excluded-routes` 与显式 `prefer-ipv6 = false`，改善局域网、组播、广播和 mDNS，同时避免旁路 Fake-IP 地址池或可能影响 Tailscale 的 CGNAT 网段。
- Shadowrocket 有序规则由 25 条增至 28 条；校验器新增 DOMAIN-SET、TUN 旁路、IPv6 偏好、UDP 回退和 Apple Domain Set 完整性检查，故障注入测试由 6 个增至 10 个。
- 新增 `docs/shadowrocket-config-guide.md`，逐项说明 General、Proxy Group、Rule、Host 的实际行为、配置理由、与常见模板的差异、限制和导入后检查方法。

## V5.0

- 项目从 `mihomo-config` 重构为 `proxy-routing-config`，定位由单一 Mihomo 模板扩展为多客户端代理分流配置。
- Mihomo 主配置迁移为 `mihomo/mihomo.yaml`，生成的 MRS 迁移到 `mihomo/mrs/`；所有自维护 Rule Provider URL、校验器、测试和 Actions 路径同步更新。
- 新增 `shadowrocket/shadowrocket.conf`：节点与配置分离，使用 blackmatrix7 的 Shadowrocket 原生规则，不包含进程、Adobe、MITM、重写或 Mihomo YAML 的机械转换。
- 小火箭使用与 Mihomo 对应的 14 个策略组和 25 条有序规则；OneDrive / GitHub 先于 Microsoft，YouTube 先于 Google，本地规则先于 Global / China 地域兜底。
- 新增共享规则转换器，将 Direct、ProxyLite、ProxyIP 自动生成 Shadowrocket classical 列表；生成文件不保留源注释。
- 小火箭 `always-real-ip` 与 `rules/FakeIPFilter.list` 逐项同步，继续只保留已确认的 Fake-IP 兼容故障，不增加 NTP 或宽泛国内外域名例外。
- 新增 Shadowrocket 配置校验器和 6 个故障注入测试；Actions 在 Mihomo 全套校验之外同步生成并发布两端规则产物。
- README 改为项目级入口，并拆分 Mihomo 与 Shadowrocket 设计说明、导入步骤、能力边界和维护流程。

## V4.15

- 新增由 GitHub Actions 维护的 `mrs/` 产物目录，自动生成 `Direct.mrs`、`FakeIPFilter.mrs`、`ProxyLite.mrs` 和 `ProxyIP.mrs`。
- `rules/` 继续作为唯一可编辑源；四份产物分别使用 `domain` 或 `ipcidr` behavior，仅在内容变化时由 `github-actions[bot]` 提交，主配置的自维护 Rule Provider 同步切换为直接下载这些 MRS。
- 自动发布 job 只在 `main` 推送或手动运行时启用，且必须等待仓库策略、故障注入与 Mihomo 核心校验全部通过；PR 阶段仍为只读。
- 生成提交只修改 `mrs/`，该目录不在工作流触发路径中，避免 Actions 自触发循环。

## V4.14

- 将已审核的 ProxyLite 正式纳入当前仓库，`config.example.yaml` 不再依赖旧仓库或占位 URL。
- 将 7 条域名后缀保存为 `rules/ProxyLite.list` domain text，将 2 条精确 `/32` 地址拆分为 `rules/ProxyIP.list` ipcidr text；两者都可直接转换为 MRS。
- `proxy_ip` 路由使用 `no-resolve` 并紧跟 ProxyLite，保留原有代理语义，同时避免为精确 IP 规则主动解析域名。
- 启用中的自维护规则统一为 `domain` 或 `ipcidr` text；Adobe 仍是唯一保留的 classical YAML 例外，且默认注释。
- CI 新增 ProxyLite 与 ProxyIP 的 text → MRS 真实核心转换，校验器和 18 个故障注入测试同步覆盖新格式。

## V4.13

- 将机场 Provider 健康检查从 600 秒调整为 1800 秒，并显式启用 `lazy: true`；手工选点场景减少约三分之二的周期探测，不改变订阅刷新、当前节点或分流结果。
- 审查实际使用的 `steveyu8749/1/ProxyLite.list`：从 30 条收敛为 9 条，删除重复项、已由专用/MRS 规则覆盖的条目和不再使用的国外 DNS 清单。
- 将会继续误匹配 `zhubajie` 的 `DOMAIN-KEYWORD,bajie` 替换为 `bajie1.com` 与 `bajiexinxi.net` 两个明确后缀，使此前删除 `zhubajie` 的意图真正生效。
- 保留五个个人域名补充项和两个精确 `/32` IP 例外；未改变 ProxyLite 位于专用服务之后、宽泛地域规则之前的优先级。
- 配置、README、设计说明、校验器和故障注入测试同步升级为 V4.13。

## V4.12

- 完成最终全量审查：逐项检查主配置、规则顺序、Provider 引用与 25 个启用的 MetaCubeX MRS，并使用 Mihomo v1.19.29 转换两个自维护文本列表验证核心可读性。
- `rules/FakeIPFilter.list` 从 22 条收敛为 9 条：删除没有实际故障证据的 11 条 NTP 例外；`private_domain` 已覆盖的两个 QQ `localhost` 回调不再重复维护，微信通配回调继续保留。
- Spotify 与 Xbox 的简单子串匹配改用 `PROCESS-NAME-WILDCARD`；`PROCESS-NAME-REGEX` 只保留给真正需要分组、边界或多分支的复杂模式。
- 明确公共跨平台模板不设置 `strict-route`：它影响系统路由接管与防泄漏，不改变规则语义，并可能与 Windows 虚拟化网络冲突。
- 明确 `rules/Direct.list` 是 36 条硬直连补充项，日常国内流量由 `cn_domain` / `cn_ip` 负责；不复制整套国内域名。
- 加强仓库校验器和 15 个故障注入测试，禁止未记录的 NTP、`strict-route`、`skip-domain` 及 DNS/TUN/Sniffer 额外字段回流。

## V4.11

- 将 Google Play Real-IP 例外从 `+.googleapis.cn` 收窄为 `+.services.googleapis.cn`，避免无故覆盖其他 Google API 子域；继续保留 IDN CDN 后缀。
- 增加 `+.msftconnecttest.com`，与 `dns.msftncsi.com` 一起覆盖 Windows NCSI 的 HTTP 联网/强制门户探测和 DNS 探测；仅改变 DNS 返回，不附带硬直连规则。
- 增加 Windows、Apple、Android、Google Public NTP、NTP Pool 与常用国内时间源的窄范围 Real-IP 例外；明确不使用 `time.*.com`、`ntp*.com` 等宽泛模式。
- 增加腾讯登录与微信的三个 `localhost` 回调，保留其本地地址语义；不扩展到整类腾讯域名。
- `rules/Direct.list` 增加 15 个常用科研出版、检索和 DOI 入口，总数由 21 条增至 36 条；仍不复制 `cn_domain`、PT、下载进程或普通厂商大类。
- README、设计说明、配置注释、校验器与回归测试同步升级为 V4.11。

## V4.10

- 为 Wi-Fi Calling 增加 `+.pub.3gppnetwork.org` Real-IP 例外，覆盖运营商 ePDG 主机及其 UDP 500/4500 IKE/IPsec 建链需求。
- 保持最小范围，不使用会额外覆盖其他 3GPP 服务的 `+.3gppnetwork.org`；README、设计说明、校验器与回归测试同步更新。

## V4.9

- 以 V2Fly `domain-list-community`、MetaCubeX MRS 与 blackmatrix7 Scholar / Direct 交叉复核 `rules/Direct.list`；确认现有 21 条已完整覆盖原来的 ScienceDirect、Elsevier、Clarivate（含 `sci`）三组数据，不把普通学术站点、PT、下载进程或厂商大类误并入硬直连列表。
- 重新审查 ShellCrash、qichiyuhub、wwqgtxx 与 silver716 的 Fake-IP Filter；识别其规则继承关系，不以重复出现次数代替故障证据，也不导入其 NTP、通用 STUN、音乐、普通游戏和整类国内域名。
- 将 Google Play Real-IP 例外由 `+.services.googleapis.cn` 收敛为可覆盖该域及相关中国前端的 `+.googleapis.cn`，继续保留 IDN CDN 后缀。
- 新增 `+.plex.direct`，保留 Plex 返回局域网地址的 DNS 语义；Xbox 的四种传统主机模式仅作为注释候选，因现有证据不足而不默认启用。
- 两份自维护列表补充来源、收录边界与故障机制；README、设计说明、校验器和回归测试同步升级为 V4.9。

## V4.8

- 新增仓库自维护的 `rules/Direct.list`，以一个 domain text Provider 统一承载硬直连例外；初始内容合并 ScienceDirect、Elsevier、Clarivate / Web of Science 三个科研集合，以一个下载入口和一条路由规则替代原来的三个入口。
- 新增严格最小化的 `rules/FakeIPFilter.list`，Provider 名继续使用 `fakeip_compat`；仅保留 Windows NCSI、Google Play、Apple APNs 与小米系统服务等已知 Fake-IP 兼容项。
- 为 Google Play 增加 `+.services.googleapis.cn` 与 `+.xn--ngstr-lra8j.com` Real-IP 例外；DNS 返回方式改变，但最终 DIRECT / PROXY 仍由路由规则决定。
- 自维护 Direct 位于全部专用业务域名之后、ProxyLite 和宽泛地域规则之前，避免用户例外遮蔽 Google、Microsoft、Apple 等独立策略组。
- CI 和仓库校验器同步检查两个文本规则集的格式、去重、必要条目、Provider URL、文档说明和 Mihomo 核心转换结果。

## V4.7

- 重新按 Mihomo v1.19.29 官方文档和核心实现审查全部配置；TUN、Fake-IP、Sniffer、策略组与 OneDrive 特殊分流的总体设计保持不变。
- 将自定义 `proxylite` 移到全部专用业务域名之后、GFW / 地域规则之前，避免宽泛自定义条目抢先覆盖 Bing、OneDrive、GitHub、Microsoft、Apple 等独立策略组。
- 显式增加 `mode: rule` 与 `allow-lan: false`，让运行模式和仅本机边界不再依赖默认值。
- 核实全部启用的 MetaCubeX MRS URL，并统一 Bing、MSN、Xbox 的 URL 写法；Provider 的 `behavior` / `format` 与实际数据保持一致。
- 补充 `private.mrs` 中 `198.18.0.0/15` 与 Fake-IP 池重叠的核心处理说明；保留 `private_ip,no-resolve`，不会误接管已恢复域名的 Fake-IP 流量。
- 继续不启用 `respect-rules`；继续使用默认 LRU DNS 缓存，不为未经测量的收益增加 `cache-algorithm: arc`。
- 明确 Rule Provider 未设置 `proxy` 时会作为 Mihomo 内部连接进入正常路由，而不是固定直连或固定代理。
- 将仓库校验器扩展为完整检查：重复 YAML 键、顶层字段、策略组与规则目标引用、Provider 类型和 URL、关键顺序、DNS / TUN / Sniffer、进程正则、注释覆盖、脱敏以及文档版本同步。
- GitHub Actions 改用固定的 Ubuntu 24.04 与 PyYAML 6.0.3，将第三方 Action 固定到已核实的完整提交 SHA，关闭 checkout 凭据持久化，并让 README、Changelog 和设计说明的修改同样触发验证。
- 重写 README 与设计说明，补全使用边界、排障逻辑、规则优先级和维护方法。

## V4.6

- 保留 MRS 规则数据层，不依赖 `GEOSITE` / `GEOIP` 或客户端本地 GeoData。
- Sniffer 统一为“只识别、不改目标”，HTTP / TLS / QUIC 均不覆盖原始连接目标，并删除预防性的 `skip-domain`。
- 删除地区筛选、fallback、url-test 和共享 `🌐 全部节点`；只让 `🚀 默认代理` 使用 `include-all`，业务组改为在 `🚀 默认代理` 与硬直连之间选择。
- Proxy Provider 继续每 5 小时刷新订阅、每 10 分钟执行节点健康检查，并使用硬直连完成首次启动的节点加载。
- Rule Provider 不再固定下载代理，更新请求由当前路由规则决定；HTTP Provider 默认每 24 小时更新。
- DNS 使用规则模式 Fake-IP Filter：私有域名和最小兼容集合返回 Real-IP，其余域名统一返回 Fake-IP。
- 新增 `private_ip -> 直连,no-resolve`，为未被 TUN 路由排除覆盖的私有/保留 IP 提供规则层兜底。
- 保留 `cn_ip` 的解析能力，用中国 IP 识别未命中域名规则的国内目标；`apple_ip` 改为 `no-resolve`。
- Apple 域名由 `apple-cn.mrs` 扩展为完整的 `apple.mrs`。
- Windows `onedrive.exe` 保持硬直连，网页版 OneDrive 继续进入独立策略组。
- `category-ai-!cn` 保持为境外 AI 聚合集合，并统一复用 `🤖 ChatGPT` 策略组。
- Adobe 规则、Provider 和专用 YAML 锚点默认全部注释，只在桌面端按需启用。
- Bing、MSN、Xbox 继续单独列出并位于 Microsoft 宽泛集合之前。
- 补齐配置模板中遗漏的字段和规则注释，并补充 `PROCESS-NAME` / `PROCESS-NAME-REGEX` 的使用说明。
- 不启用 `allow-lan`、`respect-rules`、GeoData 自动更新或自定义 `geox-url`。
- 重写 README 和设计说明，使文档、注释、校验脚本与实际配置保持一致。

## V4.5

- 本次只调整 Rule Provider / Rule Set；TUN、Sniffer、端口、策略组、DNS 上游与 Keep Alive 均不变。
- 远程 Rule Provider 更新周期从 18000 秒统一调整为 86400 秒（24 小时）；机场 Proxy Provider 仍保持原来的 18000 秒。
- 新增本地 `inline` 域名规则集 `fakeip_compat`，集中管理少量 Real-IP 兼容项，避免引入整套第三方 Fake-IP 过滤列表。
- `fakeip_compat` 当前包含 `dns.msftncsi.com`、`+.push.apple.com`、`+.market.xiaomi.com`；其中小米项只用于应用商店类 Fake-IP 兼容，不作为局域网“小米互联”修复。
- `fake-ip-filter` 精简为 `private_domain -> real-ip`、`fakeip_compat -> real-ip`、`MATCH -> fake-ip`。
- 删除独立 `cnki_domain` Rule Provider 与对应路由规则；`cn_domain` 已通过 `geolocation-cn -> category-scholar-cn` 覆盖 CNKI，原配置属于重复分流。
- 不引入参考配置中的整套 `fakeipfilter-cn` / `fakeipfilter-!cn`、`private_ip`、`apple_ip`、`winupdate_domain`、NTP/STUN/UU 等额外规则集。

## V4.4

- 核实上游 `microsoft` geosite 包含 `github`，将 `github_domain` 调整到 `microsoft_domain` 前，修复 GitHub 独立策略可能被 Microsoft 提前命中的问题。
- 继续收敛 Fake-IP 例外：`private_domain` 已包含 `.local` 与 `home.arpa`，删除两条重复规则。
- Windows NCSI 仅保留 `dns.msftncsi.com -> real-ip`；删除范围过宽的 `msftconnecttest.com` 与整个 `msftncsi.com` Real-IP 例外。
- 撤回“给 NCSI 增加硬 DIRECT”的方案：NCSI 的固定 DNS 结果需求与 Routing 出口是两个问题，无需额外增加两条路由规则。
- 删除 APNs 的 Sniffer `skip-domain`；继续保留 `push.apple.com -> real-ip` 与 `push.apple.com -> 🍎 Apple`。
- `fake-ip-filter` 从 7 条缩减为 4 条，继续以 `MATCH,fake-ip` 作为默认行为。

## V4.3

- 普通国内域名改为默认 Fake-IP，DIRECT / PROXY 只由 Routing Rules 决定。
- 删除整个 `cn_domain -> real-ip` 保险和 NTP/Google 等重复 Fake-IP/Real-IP 项。

## V4.2

- 修正 Apple Provider 路径、APNs 路由、OpenAI 专用规则和关键规则顺序。

## V4.1

- 新增校验脚本与 GitHub Actions。

## V4

- 重整 TUN、DNS、Sniffer、策略组与规则结构，形成公开脱敏模板。
