# Changelog

本项目遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/) 的结构，版本号语义化。

## [Unreleased]

### Changed

- 2026-12-28 链接体检：173 条全量复测，162 ok / 10 反爬拦截（401/403/429）/ 1 DEAD。该 DEAD 经 curl 直连与代理复核确认为真实下线，已移除并留档：
  - `www-chuapp-com-mobile-289687-html`（《元梦之星》：派对游戏UGC的未来 - 触乐）：`https://www.chuapp.com/mobile/289687.html` 直连/代理均返回 502 ConnectRefused（`<title>ConnectRefused`）， Chuapp 全站（首页及其他文章 URL）同样 502、HTTP 明文亦 502，阿里云 WAF 回源拒绝；联网搜索未找到可长期复核的官方替代 URL（仅第三方搜索快照），故移除并记录原因。目录条目数由 173 调整为 **177**（新增 5 / 移除 1）。

- 2026-12-21 链接体检：173 条全量复测，153 ok / 9 反爬拦截（401/403/429）/ 6 条 DEAD；6 条 DEAD 经 curl 复核均为 TLS 握手瞬时异常或已知反爬盾误报、非站点下线，无真实死链、无链接更新、无移除，均补 `verify_note` 留档：
  - `create-roblox-com-talent`：curl -L 301 至 devforum.roblox.com/c/collaboration/81、代理实测 200，联网搜索确认仍为官方 Talent Hub 入口，URL 未变。
  - `docs-neoforged-net-docs-resources`：curl 代理 -L 实测 200、title 与库内一致，URL 未变。
  - `github-com-kohya-ss-sd-scripts`：curl 直连实测 200、title 一致，URL 未变。
  - `trends-google-com-trends`：curl 代理实测 200、title 一致，URL 未变。
  - `unsplash-com-license`：curl 直连/代理均 401 反爬盾（bot_wall=true 已知），非下线，URL 未变。
  - `docs-mod-io-unity-ugc-best-practices`：curl 代理实测 200、title 一致，URL 未变。

- 2026-12-07：`create-roblox-com-docs-production-monetization-developer-exc` 链接复核 create.roblox.com → create.roblox.com（URL 未变），周体检 DEAD 实为 `SSL UNEXPECTED_EOF_WHILE_READING` TLS 握手瞬时异常、非站点下线；curl 直连实测 200，保留官方 URL 并补 `verify_note`。
- 2026-12-07：`mod-io` 链接复核 mod.io → mod.io（URL 未变），同上 TLS 误报；本机直连不可达但代理实测 200、`<title>`「Cross Platform Mod Support for Games - mod.io」与库内记录一致，保留官方 URL 并补 `verify_note`。

- 2026-11-23：`create-roblox-com-store` 链接复核 create.roblox.com → create.roblox.com（URL 未变），周体检 DEAD 实为 `SSL UNEXPECTED_EOF_WHILE_READING` TLS 握手瞬时异常、非站点下线；curl 代理实测 200（301 至 /store/models）、直连重试亦曾 200，联网搜索确认仍为官方创作者商店入口，保留官方 URL 并补 `verify_note`。
- 2026-11-23：`docs-neoforged-net-docs-resources` 链接复核 docs.neoforged.net → docs.neoforged.net（URL 未变），同上 TLS 误报；curl 代理实测 200、`<title>`「Resources | NeoForged docs」与库内记录一致，保留官方 URL 并补 `verify_note`。
- 2026-11-16：`huggingface-co-briaai-rmbg-1-4` 链接复核 huggingface.co → huggingface.co（URL 未变），周体检 DEAD 实为 `SSL UNEXPECTED_EOF_WHILE_READING` TLS 握手瞬时异常、非站点下线；curl 代理实测 200、`<title>`「briaai/RMBG-1.4 · Hugging Face」与库内记录一致，保留官方 URL 并补 `verify_note`。
- 2026-11-16：`huggingface-co-microsoft-florence-2-large` 链接复核 huggingface.co → huggingface.co（URL 未变），同上 TLS 误报；curl 直连/代理均 200、`<title>`「microsoft/Florence-2-large · Hugging Face」与库内记录一致，保留官方 URL 并补 `verify_note`。
- **final pass 复核处置**：Roblox 开发者论坛条目换为规范 URL `https://devforum.roblox.com/`（直连 404 / 代理 200 的边缘节点差异）；剔除 2 条全路不可复核的 CN 新闻页（GameLook、半月谈），URL 与原因留档。
- 对复跑时出现 401/403 的条目补 `verify_note`（站点风控抖动，收录时实测 200），并已进入每周体检。
- 目录条目数由 147 调整为 **145**。

### Added

- **2026-12-28 周维护新增 5 条**（全部本机 curl 直连实测 HTTP 200，`<title>` 取页面原文，访问日期 2026-12-28；覆盖 mini_world / channels / aola_star 三个薄弱平台，id 与 URL 均不重复）：
  - `dev-wiki-mini1-cn-ugc-wiki-apis-triggerevent` — 触发器事件管理（UGC3.0 脚本 Wiki），`https://dev-wiki.mini1.cn/ugc-wiki/apis/triggerevent.html`，实测标题「迷你世界UGC3.0脚本Wiki」。
  - `dev-wiki-mini1-cn-ugc-wiki-apis-global` — 内置枚举库（UGC3.0 脚本 Wiki），`https://dev-wiki.mini1.cn/ugc-wiki/apis/global.html`，实测标题「内置枚举库 | 迷你世界UGC3.0脚本Wiki」。
  - `studio-miniworldgame-com-network-introduction` — 迷你世界 Studio·网络通信介绍，`https://studio.miniworldgame.com/wiki/Tutorials/Introduce/Network/NetworkIntroduction.html`，实测标题「Studio网络通信介绍 | 迷你世界 Studio」。
  - `developers-weixin-qq-com-doc-channel-management` — 微信开放文档·视频号助手，`https://developers.weixin.qq.com/doc/oplatform/developers/product/channel/channel_management.html`，实测标题「视频号助手 - 微信开放文档 / 开放平台-开发者平台-平台指南 / 操作指南 / 业务管理 / 视频号助手」。
  - `qq-100bt-com-official-officialdes-jsp` — 百田圈圈工作室说明，`https://qq.100bt.com/official/officialDes.jsp`，实测标题「圈圈工作室_百田圈圈_百田网」。
- 2026-12-28 剔除不合格候选：`support.weixin.qq.com` 长视频原创发表活动规则与特效分成计划手册（200 但无 `<title>`、纯 JS 壳「请启用 JavaScript 以继续使用本页面」）、`channels.weixin.qq.com/mcn/login`（返回 JSON 网络错误）、`www.bilibili.com/read/cv54002393` 奥拉星页游创作者招募（200 但无 `<title>`、空正文 JS 壳）。

- **2026-12-21 周维护新增 5 条**（全部本机 curl 直连实测 200，`<title>` 取页面原文，访问日期 2026-12-21；覆盖 mini_world / channels / aola_star 三个薄弱平台，与既有条目 URL 均不重复）：
  - `developers-mini1-cn-wiki-event-html` — 迷你世界开发者脚本·事件系统 Event（世界/游戏/玩家/生物/方块/道具/特效/UI 事件接口清单），`https://developers.mini1.cn/wiki/event.html`。
  - `studio-miniworldgame-com-event-system` — 迷你世界 Studio 事件系统官方教程（Connect/Disconnect/wait），`https://studio.miniworldgame.com/wiki/Tutorials/Introduce/Network/EventSystem.html`。
  - `dev-wiki-mini1-cn-ugc-wiki-componentevent` — UGC3.0 脚本 Wiki 组件事件管理（ObjectEvent 监听与 Lua 示例），`https://dev-wiki.mini1.cn/ugc-wiki/apis/componentevent.html`。
  - `weixin-qq-com-cgi-bin-readtemplate-t-finder-appeal` — 微信视频号原创声明功能使用条款（原创认定与禁止情形），`https://weixin.qq.com/cgi-bin/readtemplate?t=finder_appeal`。
  - `www-100bt-com-act-xqchs-rule-html` — 奥拉星×奥奇传说「星奇策划师」同人征集规则（原创/版权归属/署名），`https://www.100bt.com/act/xqchs/rule.html`。
  - 剔除不合格候选：`support.weixin.qq.com` 原创声明使用须知（HTTP 200 但无 `<title>`，纯 JS 壳）、`support.weixin.qq.com` 创作者权益指南（无 `<title>`）、`www.100bt.com/alx/291068/`（活动已结束多年、正文含大量占位模板文字）。

- **2026-12-07 周维护新增 4 条**（全部本机 curl 直连实测 200，`<title>` 取页面原文，访问日期 2026-12-07；聚焦 mini_world 薄弱平台的官方开发文档，与既有条目 URL 均不重复）：
  - `dev-wiki-mini1-cn-ugc-wiki` — 迷你世界 UGC3.0 脚本 Wiki 首页（全模块接口索引），`https://dev-wiki.mini1.cn/ugc-wiki/`。此前 dev-wiki 仅 SPA 壳页不可复核，本次发现 `ugc-wiki/` 静态子站有真 title 与完整正文，可靠性已验证。
  - `dev-wiki-mini1-cn-ugc-wiki-world-html` — 世界模块管理接口 World，`https://dev-wiki.mini1.cn/ugc-wiki/world.html`。
  - `dev-wiki-mini1-cn-ugc-wiki-skybox-html` — 环境（天空盒）模块 Wiki，`https://dev-wiki.mini1.cn/ugc-wiki/data_files/skybox.html`。
  - `wiki-miniworldgame-com-developer-center-documentation` — Developer Features（CREATA Wiki 开发者功能索引），`https://wiki.miniworldgame.com/developer_center:documentation`。
  - 剔除不合格候选：`support.weixin.qq.com` 创作者激励计划与长视频原创活动规则页（200 但无 `<title>`）、`weixin.qq.com/cgi-bin/readtemplate?t=finder_author_rights_guide`（仅 123 字节空壳）、`channels.weixin.qq.com/assistant-support` 帮助页（标题为通用「帮助与反馈」无信息量）、`developers.weixin.qq.com` 社区介绍页（title 为空）、`aola.100bt.com/zixun/`（403）。

- **2026-11-30 周维护新增 5 条**（全部本机 curl 直连实测 200，`<title>` 取页面原文，访问日期 2026-11-30；补齐 mini_world / channels / aola_star 三个薄弱平台，与既有条目 URL 均不重复）：
  - `developers-mini1-cn-wiki-getting-started-html` — 迷你世界开发者脚本帮助文档「脚本是怎么运行的？」（Lua 与事件注册机制），`https://developers.mini1.cn/wiki/getting-started.html`。
  - `developers-mini1-cn-wiki-newcom-play-html` — 同站「基础学习案例」（可复用脚本代码示例），`https://developers.mini1.cn/wiki/newcom_play.html`。
  - `wiki-miniworldgame-com-script` — Mini World: CREATA 官方 Wiki 脚本页（Lua 课程 / API 事件与类 / 实操教程索引），`https://wiki.miniworldgame.com/developer_center:developer_editor:script`。
  - `findeross-weixin-qq-com-helper-center-effect-guide` — 微信官方规则中心「如何制作上传视频号特效？」（指向特效开放平台与审核规则），`https://findeross.weixin.qq.com/cgi-bin/mmfindernodelivecrmwebbroker-bin/helper-center/pages/AXHPeGAsBuaaRs1G`。
  - `www-100bt-com-alx-act-zt-znq2021` — 奥拉星二周年同人创作大赛规则（原创要求、官方宣传使用权与作者永久署名权），`https://www.100bt.com/alx/act/zt-znq2021`。
- **2026-11-30 链接体检**：159 条全量复测，149 ok / 10 反爬拦截（401/403/429）/ **0 DEAD**；无真实死链、无链接更新、无移除。剔除不合格候选：`channels.weixin.qq.com/effect/home`（HTTP 200 但静态 HTML 仅 32 字可读正文，纯 SPA 壳）、`support.weixin.qq.com` 创作者权益指南（无 `<title>`）、`miaojian.weixin.qq.com/creator/effect/web/landing-page`（标题为「服务调整公告」，服务已调整）、`wiki.miniworldgame.com/...:plugin`（DokuWiki「topic does not exist」空页）、`www.gov.cn/zhengce/202311/content_6917778.htm`（《生成式人工智能服务管理暂行办法》与既有 `cac.gov.cn` 条目重复）、`www.100bt.com/alx/activity/themesong/wap`（正文含大量占位模板文字）。
- **2026-11-23 周维护新增 5 条**（全部本机 curl 直连实测 200，`<title>` 取页面原文，访问日期 2026-11-23；覆盖 mini_world / aola_star / channels 三个薄弱平台）：
  - `wiki-miniworldgame-com` — Mini World: CREATA 官方 Wiki（国际版）首页，`https://wiki.miniworldgame.com/`。
  - `wiki-miniworldgame-com-map-developer-guide` — 官方地图开发者指南（尺寸/UI/字体/排行榜规范），`https://wiki.miniworldgame.com/developer_center:developer_editor:map_developer_guide`。
  - `www-100bt-com-alx-320287` — 奥拉星手游六周年「伊乐头像创作征集」规则（含 AI 生成内容限制与版权归属），`https://www.100bt.com/alx/320287/`。
  - `channels-weixin-qq-com` — 视频号助手（微信官方创作者后台），`https://channels.weixin.qq.com/`。
  - `findeross-weixin-qq-com-helper-center-guide` — 微信视频号·视频号助手使用指南，`https://findeross.weixin.qq.com/cgi-bin/mmfindernodelivecrmwebbroker-bin/helper-center/pages/CFop5MyQaj10zRco`。
- **2026-11-23 链接体检**：154 条全量复测，143 ok / 9 反爬拦截（401/403）/ 2 条误报 DEAD（TLS 握手异常，curl 复核均 200）；无真实死链、无链接更新、无移除。剔除不合格候选：dev-wiki 规范/违规案例页（HTTP 200 但无 `<title>`、正文 JS 加载）、`support.weixin.qq.com` 权益指南（无 `<title>`）、`member.bilibili.com/platform/home`（标题与正文均空）、`qmcz.mini1.cn/rules` 与 bilibili 创作功能图鉴（正文仅 JS 壳，无可验证内容）、`blender.org` 与 `docs.blender.org`（403 Cloudflare 反爬盾，无法按命令行复核）、`aola.100bt.com/dayi/93649.html`（与既有投稿说明重复）。
- **2026-11-16 周维护新增 4 条**（补齐 mini_world / aola_star / channels 薄弱平台，全部本机 curl 实测 200，标题取页面 `<title>` 原文，访问日期 2026-11-16）：
  - `www-mini1-cn-article-20190527-839-html` — 《迷你世界》游戏许可及服务协议释义，`https://www.mini1.cn/article/20190527/839.html`。
  - `aola-100bt-com-zixun-167753-html` — 奥拉星官网投稿说明，`https://aola.100bt.com/zixun/167753.html`。
  - `creator-douyin-com` — 抖音创作者中心，`https://creator.douyin.com/`。
  - `creator-xiaohongshu-com` — 小红书创作服务平台，`https://creator.xiaohongshu.com/`。
- **2026-11-16 链接体检**：150 条全量复测，138 ok / 10 反爬拦截（401/403）/ 2 条误报 DEAD（TLS 握手异常，curl 复核均 200）；无真实死链、无链接更新、无移除。剔除 2 条不合格候选：mini1 创作者学院规范页（无 `<title>`、正文 JS 加载）与 samr 国标立项公示页（非已发布标准文本）。
- **2026-11-09 周维护新增 5 条**（补齐 mini_world / aola_star / channels 三个薄弱平台，全部本机 curl 实测 200，标题取页面 `<title>` 原文）：
  - `www-mini1-cn-picture-list` — 迷你世界 图音专区（同人绘 / 壁纸），`https://www.mini1.cn/picture_list`。
  - `www-mini1-cn-news-list-activity-html` — 迷你世界 官方活动（高校游戏创作挑战赛、绘画创作赛等），`https://www.mini1.cn/news_list/activity.html`。
  - `aola-100bt-com-tougaocenter-html` — 奥拉星 投稿专区（亚比手绘 / 鼠绘 / 四格漫画投稿），`https://aola.100bt.com/tougaocenter.html`。
  - `www-kuaishou-com-norm` — 快手社区规范，`https://www.kuaishou.com/norm`。
  - `weixin-qq-com-cgi-bin-readtemplate-t-weixin-agreement-s-video` — 微信视频号运营规范，`https://weixin.qq.com/cgi-bin/readtemplate?t=weixin_agreement&s=video`。
- **2026-11-09 链接体检**：145 条全量复测，136 ok / 0 DEAD / 9 反爬拦截（401/403，非下线），本轮无死链、无链接更新、无移除。

- `scripts/check_links.py`：代理回退条件扩展——直连返回 4xx（非反爬白名单）时也回退代理复测，使本机结果与 CI 更一致。

## [0.1.0] - 2026-10-28

### Added

- 初始版本：`data/catalog.json`（schema v1）作为唯一数据源，收录平台、编辑器、美术/建模/贴图、AI 提效、素材、教程、创作者计划、社区、数据、政策十类资源。
- `README.md`（简体中文）+ `README.en.md`（English），表格与统计区由脚本生成。
- `scripts/build_readme.py`：由数据生成 README 表格，`--check` 供 CI 校验同步。
- `scripts/check_links.py`：并发链接体检，支持 `--strict` 与 JSON 报告。
- `docs/ART-PIPELINE.md`：各平台头部作者的出图工艺拆解。
- `docs/AI-WORKFLOW.md`：按工序落位的 AI 提效工作流与提示词骨架。
- `docs/RESEARCH.md`：调研方法与核验证据记录。
- `docs/PLATFORMS/`：各平台深度笔记。
- `tests/test_catalog.py`：结构、词表、唯一性、README 同步校验。
- CI：`ci.yml`（lint + test + 链接体检）、`links-weekly.yml`（每周体检，腐烂自动开 issue）。
- Issue 模板与 PR 模板，强制附带实测证据。
