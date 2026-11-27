# 见面聊（FaceTo）项目状态快照

> 用途：让一个新的 Codex 聊天在几分钟内准确了解项目当前状态和下一步工作。
> 更新时间：2026-11-23。本文件为**权威状态快照**；逐任务历史流水保留在 `docs/DEVELOPMENT_STATUS.md`，产品与架构决定见 `docs/DECISIONS.md`，代码结构见 `docs/ARCHITECTURE.md`。

## 新聊天快速开始

1. 先读 `AGENTS.md`（开发规范与红线），再读本文件。
2. 执行 `git status` 与 `git log --oneline -5`，确认分支与未提交修改（**当前有多页面真实 API 对接改动尚未提交，严禁覆盖或还原**）。
3. 需要页面视觉细节时读设计源文件 `见面聊_全页面整理与Figma_AI提示词_珊瑚粉暖橙主题版.md`；需要决策依据时读 `docs/DECISIONS.md`。
4. 从本文件「下一步建议」领取任务，开发前先向用户确认任务范围。

## 一、项目定位与技术栈（已验证事实）

- 项目：「见面聊（FaceTo）」移动客户端；管理后台是独立项目，不在本仓库。
- 技术：UniApp x + Vue 3 + UTS，页面为 `.uvue`（`<script setup lang="uts">`），**不是普通 Vue Web 项目**。
- 渲染：`manifest.json` 已开启 `vapor: true`（Vapor + bytecode 渲染目标）。
- 目标平台：Android、iOS、HarmonyOS、微信小程序；**Android 真机优先验证**。
- 开发环境：HBuilderX `5.26.2026091802`；项目无 `package.json`/npm 依赖/Lint/自动化测试脚本。
- 页面规模：`pages.json` 注册 47 个页面；一级 `tabBar` 5 个（首页、动态、资讯、消息、我的）。
- 品牌主题：珊瑚粉 `#FD5A6B`、渐变中间色 `#FD955E`、暖橙 `#FCAE59`、墨色 `#1F1A17`，暖白背景系；令牌在 `uni.scss`（`$facetof-*`）。

## 二、Git 现状（2026-10-31 实测）

- 分支：`codex/session-2026-10-31`。
- 最近提交：`621cc2d feat: 接入登录/入驻/资料/服务/动态真实 API`；该提交已推送至 `origin/codex/phase2-primary-pages`。
- **当前工作区有公开动态页、服务者资料页、我的关注、我的收藏对接改动尚未提交**：新增 `services/moments-api.uts`、`services/provider-public-api.uts`、`services/social-api.uts`，并修改服务门面、共享类型、首页、动态页、服务者资料页、关注页和收藏页。这批改动已完成静态检查和接口响应结构实测，Android 真机验收待执行。
- 规则：不自动提交/推送/合并；不覆盖未提交修改。提交前请用户确认。

## 三、真实开发进度

### 已完成（代码完成；标注「已真机验证」的另有说明）

**基础能力**
- 品牌主题令牌（`uni.scss` `$facetof-*`）；公共组件 `facetof-button`、`status-pill`、`segment-tabs`（横向滚动 Tab，选项多时不裁切）。
- 共享类型 `types/models.uts`（约 920 行）；轻量共享状态 `state/session-state.uts`（登录/身份/申请/权限分离管理 + 本地持久化）。
- 路由常量与意图恢复 `router/route-guard.uts`（游客触发登录引导后保存原始目标与参数，登录后恢复）。
- 统一 API 层：`services/api-config.uts`（域名单点配置，当前为 Cloudflare 测试域名）、`api-client.uts`（Token、幂等键、超时、响应解析、401 统一处理）、按模块的 `*-api.uts`。
- 数据访问单入口 `services/service-container.uts`（约 94 个导出函数）；页面不直接导入 Mock；测试账号（`test-`/`mock-` 前缀）走 Mock，真实账号走接口。

**C 端页面（用户侧）**
- 登录页（手机号+短信验证码已接真实 API；微信/Apple 入口存在但未接真实授权）、身份选择页、服务者入驻申请页（含 3–9 张生活照上传、后端 `details` 校验信息展示、审核中只读回显）。
- 一级页面：首页（真实 `/home/feed/` 卡片流 + 类目接口动态 Tab + 游标分页）、动态（真实 `/moments/` 列表 + 游标分页）、资讯、消息、个人中心。
- 搜索/搜索结果（真实 `/search/` 综合 + `/search/providers|moments|news/` 分类 + `/search/trending/` 热搜；服务分类搜索后端暂无接口）、服务者主页（真实 `/providers/{id}/` + 评价 + 可预约时间 + 关注/收藏）、服务详情（真实 `/services/{id}/`）、动态详情（真实详情 + `/neighbors/` 上下滑动、图片横滑、关联服务卡、点赞/评论/删除本人评论）、确认订单（真实预约下单 + 余额支付 + 下单前报价）、支付结果、订单列表/订单详情/订单支付（未支付订单继续支付：不再创建新订单，按订单选择支付方式后调用已有订单支付）、我的收藏（真实 `/me/favorites/` + 收藏/取消收藏）、我的关注（真实 `/me/following/` + 关注者动态）、设置、我的动态、钱包（真实余额 + 流水）、优惠券、会员中心、实名认证、消息（真实 `/conversations/` 会话+消息收发+CHAT_IMAGE 图片+WebSocket 实时订阅广播；私聊/聊一聊走 `/messaging/conversations/providers/{id}/` 共享会话；消息列表/会话缓存秒开，有缓存不显示骨架、首帧停在最新消息；语音/位置后续阶段）、资讯详情、评价页、编辑资料、我的评价、关于我们、客服帮助、用户协议/隐私政策模板页。
- 全部页面已接路由与跳转关系；公开内容可游客浏览，私有操作触发登录引导（已实现，未全量真机回归）。

**P 端页面（服务者）**
- P01 工作台首页、P02 资料管理、P03 动态管理、P04 发布/编辑动态（含挂载服务选择面板）、P05 服务管理、P06 服务创建/编辑、P07 排期管理、P08/P09 订单管理与详情、P10/P11 收入与提现、P12 评价管理、P13 数据看板、P14 认证中心。
- 真实 API 已接入：服务者资料、服务列表/创建/编辑/上下架/提审、动态管理（列表/草稿/详情/修改/发布/删除/可挂载服务）、服务者订单列表/详情/汇总、接单/开始履约/完成服务/拒单，以及用户确认完成。

**已真机验证（Android）**
- 首页卡片真实数据、分类 Tab、悬浮问题修复、TabBar 闪烁修复、发布动态页遮挡修复、订单/收藏/关注/钱包/优惠券/会员/实名/聊天/资讯/评价/编辑资料等页面的基础交互（用户逐页测试通过的记录见 `docs/DEVELOPMENT_STATUS.md`）。
- 用户已反馈真实 API 登录/入驻/资料/服务/动态管理、首页真实数据、服务者动态管理前三项待验证内容**基本验证没问题**；操作体验优化排到后续任务。

### 进行中 / 待验收

- 公开动态页真实 API 对接已完成：公开列表、类目选项、详情、上下相邻动态、游标分页、多图横滑、关联服务卡；**Android 真机验收待执行**。
- 服务者资料页、我的关注、我的收藏真实 API 对接已完成；**Android 真机验收待执行**。
- 动态点赞、评论真实 API 对接已完成：动态列表点赞、详情点赞/取消点赞、评论列表、发表评论、删除本人评论；**Android 真机验收待执行**。
- 服务者排期管理真实 API 对接已完成：月历/周历、单日时段、单时段状态、批量设置、排期规则读取/创建/删除；页面已限制只能操作今天及未来日期/时段；**Android 真机验收待执行**。
- 服务者订单管理真实 API 对接已完成：订单列表/汇总/详情、接单、开始履约、完成服务、拒单，用户待支付订单支持取消订单与余额继续支付、待确认订单支持确认完成；所有状态操作均二次确认，**Android 真机验收待执行**。
- 我的评价、服务者评价管理/回复、收款方式绑定、收益账户和用户/服务者提现真实 API 已接入；**Android 真机验收待执行**。

### 尚未开始 / 未完成

- 微信登录、Apple 登录的真实平台授权与配置（当前仅入口占位）。
- iOS、HarmonyOS、微信小程序的编译与真机/模拟器验证（`platformConfig.json` 目前仅 `APP-ANDROID`；微信小程序 appid 为空）。
- 聊天、评价、优惠券、会员、服务者财务/数据看板等业务的**真实后端 API 对接**（当前仍为 Mock，等后端接口）。
- 支付真实渠道对接；正式媒体存储（OSS/CSS）；正式协议文案（现为开发模板，等用户提供）。
- 自动化测试/Lint/类型检查（项目尚无对应脚本）。

## 四、API 对接矩阵（页面 → 数据来源）

| 模块 | 数据来源 | 说明 |
|---|---|---|
| 登录/退出/刷新/`/users/me/` | 真实 API | 含 401 统一处理、Token 持久化 |
| 身份选择、服务者入驻申请 | 真实 API | 测试账号走 Mock |
| 个人资料/编辑资料/兴趣标签/城市 | 真实 API | 头像上传已接 |
| 服务者资料管理 | 真实 API | |
| 服务管理/创建/编辑/上下架/提审 | 真实 API | |
| 首页 feed + 服务类目选项 | 真实 API | |
| 服务者动态管理/挂载服务 | 真实 API | 待真机验收 |
| 公开动态列表/详情/上下相邻/动态类目 | 真实 API | `/moments/`、`/moments/{id}/`、`/moments/{id}/neighbors/`、`/moment-options/categories/` |
| 公开服务者资料/评价/可预约时间 | 真实 API | `/providers/{id}/`、`/reviews/`、`/availability/` |
| 关注/取消关注、我的关注 | 真实 API | `/users/{id}/follow/`、`/me/following/` |
| 收藏/取消收藏、我的收藏 | 真实 API | `/favorites/`、`/me/favorites/` |
| 动态点赞/评论/删除本人评论 | 真实 API | `/moments/{id}/like/`、`/moments/{id}/comments/`、`/comments/{id}/` |
| 服务者排期管理/批量设置/排期规则 | 真实 API | `/provider-schedule/calendar/`、`/bulk-update/`、`/rules/`、`/provider-schedule-slots/{id}/status/` |
| 公开服务详情、预约报价、预约下单、余额支付、订单汇总、我的汇总 | 真实 API | `/services/{id}/`、`/orders/quotes/`、`/orders/`、`/orders/summary/`、`/users/me/summary/` |
| 钱包余额、钱包流水 | 真实 API | `/wallet/`、`/wallet/transactions/` |
| 服务者订单列表/详情/汇总、接单/开始/完成/拒单、用户确认完成 | 真实 API | `/orders/?role=PROVIDER`、`/orders/{order_no}/?role=PROVIDER`、`/orders/summary/?role=PROVIDER`、`/orders/{order_no}/actions/{action}/`、`/orders/{order_no}/reject/` |
| 订单评价、我的评价、服务者评价管理/回复 | 真实 API | `/orders/{order_no}/reviews/`、`/review-options/tags/`、`/me/reviews/`、`/provider-reviews/`、`/provider-reviews/{id}/reply/` |
| 收益账户、收益流水、提现、收款方式 | 真实 API | `/earnings/account/`、`/earnings/transactions/`、`/withdrawals/`、`/payout-methods/` |
| 资讯、搜索、聊天、服务者数据看板/认证 | 真实 API | 已逐模块对接；优惠券（列表/详情/领取）、会员中心（状态/套餐/购买/记录）2026-11-27 已接真实 API |

## 五、已知问题与风险（按优先级）

1. **【待复验·中】聊天缓存观感与新消息实时性**：有缓存时已去掉骨架、会话首帧直接停在最新消息；已修复缓存增量刷新“用服务端最新序号跳号导致新消息丢失”的回归（本地序号只随已加载消息推进），并加会话页兜底增量同步（回页面/12 秒）；返回消息列表按聊天缓存本地校正最新预览与未读（服务端列表滞后/已读竞态不再影响显示），离开会话追加最终已读上报。Android 真机待复验：二次打开无加载感、离开期间的新消息重进即显示、会话内实时显示、返回列表预览最新且未读清零。
2. **【待复验·低】申请提现页余额显示**：用户/服务者两处申请提现页“可提现余额”曾因模板误绑旧字段名显示为空，已统一改为 `availableAmount`，Android 真机待复验显示与提现金额校验。
3. **【持续跟进·高】Android 偶发闪退（Vapor 渲染器 onComplete 家族）**：此前为 `java.util.ConcurrentModificationException`（`io.dcloud.uniappxv.x9.onComplete` 迭代 LinkedHashMap），2026-11-11 新增同类 NPE（`io.dcloud.uniappxv.da.onComplete`，日志 `20261111_180723_294_biz.jianmianliao_crash.log`），均为框架渲染完成回调、日志无 JS 栈。已按防御规范修复数组派生问题，并为聊天页异步回调加“页面已销毁”守卫消除渲染竞态诱因；根因尚未完全定位，需结合复现路径与新日志继续跟进，必要时向 DCloud 反馈框架缺陷。
4. 【中】协议阅读页内嵌 WebView 仅在 HBuilderX 标准基座正常加载，自定义调试基座静默不加载（无 loading/error 事件）；已定位为基座与当前 HBuilderX 运行时版本不匹配（WebView 无需在 manifest 额外配置），需用当前 HBuilderX 重新制作自定义调试基座后复验。页面侧已恢复应用内阅读页方案（entry/about 均带 code 参数跳转 viewer）。
5. 【中】本次公开动态页、服务者资料页、关注页、收藏页对接改动尚未提交；Android 真机验收后再确认提交。
6. 【中】`platformConfig.json` 仅 `APP-ANDROID`，与四平台目标不一致；微信小程序 appid 为空，iOS 配置基本为空，HarmonyOS 无独立配置。
7. 【中】HBuilderX CLI 在当前机器启动失败（`Incompatible processor ... neon`），只能通过 HBuilderX 图形界面编译；无法建立命令行编译/检查流水线。
8. 【中】Apple 登录客户端已完成（仅 iOS 展示，走 `uni.login provider=apple` + `/auth/apple/login/`），iOS 真机待验证；内置 Apple 登录不支持自定义 nonce，需后端把 nonce 校验放宽为可选/审计（或前端自研 UTS 原生模块，待用户决策），详见 `docs/Apple登录-后端配合与联调说明.md`。
9. 【低】用户协议/隐私政策为开发模板，等正式文案；正式媒体存储（OSS/CSS）未接入。
10. 【低】开发测试入口按 `process.env.NODE_ENV == 'development'` 隐藏，正式打包仍需实际验证入口彻底移除。

## 六、验证状态口径

- **已验证**：Android 真机实测通过（用户逐页测试记录见 `docs/DEVELOPMENT_STATUS.md`）。
- **代码完成待验证**：静态约束检查/导出引用交叉检查/`git diff --check` 通过，但未经真机验收。
- **未验证**：iOS、HarmonyOS、微信小程序一切结论；任何「兼容性」表述默认只覆盖 Android 真机。

## 七、下一步建议（优先级顺序）

1. **Android 真机验收公开动态页、服务者资料页、关注页、收藏页、排期管理页**：首页卡片跳转、评价/可预约时间、关注/收藏切换、排期月/周历、单时段切换、批量设置、版本冲突和错误态。
2. **持续跟进 `ConcurrentModificationException`**：目前未复现但不排除后续再次出现，出现新日志立即按同模式全项目排查。
3. Android 真机验收动态点赞、评论列表、发表评论、删除本人评论和未登录登录引导。
4. Android 真机验收订单评价入口、评价标签、提交评价和重复评价拦截。
5. 将已验证流程中的操作体验优化排入后续任务，不阻塞当前接口验收。
6. Android 真机验收用户取消订单、继续支付、确认完成，以及服务者接单/开始履约/完成服务/拒单和二次确认交互。
7. 等后端接口就绪后，按 API 对接矩阵逐模块替换 Mock（建议顺序：我的评价列表 → 聊天消息 → 优惠券/会员 → 服务者财务/数据）。
8. 补齐 `platformConfig.json` 多平台配置，启动 iOS/HarmonyOS/微信小程序验证。
9. **后端配合**：账号注销新增“强制注销”（二次确认后执行）客户端已完成，当前 OpenAPI 仅有管理端强制注销接口，等后端提供用户自助强制注销接口（约定见 `docs/账号注销-后端接口需求.md` 第 4 节）后联调真机验证。
10. **iOS 验证**：Apple 登录需 Apple Developer 开启 Sign in with Apple 能力、更新描述文件并重新制作 iOS 自定义基座/云打包后真机验证（当前 iOS 全部“未验证”）。
11. **账号安全模块**：账号密码登录、设置/修改密码、找回密码、换绑手机号客户端已完成（Android 待真机验收）；**密码登录生产接口待后端上线**（现仅 dev 测试路径，约定见 `docs/账号密码与账号安全-联调说明.md`）。确认支付按钮已换用户提供的锁形图标（确认订单/订单支付两处），本批新增页面导航栏已统一为标准页风格（Android 待验证）。服务详情/服务者资料详情轮播图已支持点击放大预览（uni.previewImage，Android 待验证）。设置页“产品介绍”行已改为“公司简介”并接入公司简介页（关于我们页保持原样，Android 待验证）。设置页用户协议/隐私政策入口已与关于我们页同步接入应用内阅读页（Android 待验证）。优惠券与会员中心已接真实接口（含余额/微信/支付宝购买会员，Android 待验证）。首页收藏/动态点赞/关注收藏状态已按 viewer_state 与接口返回联动刷新（Android 待验证）。预约下单已支持选择优惠券（报价实时试算+下单携带 coupon_no，Android 待验证）。已修复选券显示/金额刷新 bug 并补计算中反馈（类型字段误置+幂等键防撞，Android 待复验）。全订单模块（用户列表/详情/支付、支付结果、服务者列表/详情）已同步展示优惠券信息（后端 OrderResponse 已含 coupon 字段，Android 待验证）。服务者视频动态已接通（发布视频+必选封面、列表角标、详情播放，Android 待验证）。
