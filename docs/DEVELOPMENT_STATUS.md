# 见面聊（FaceTo）开发状态

> 本文件是**逐任务历史流水**（含验证明细）。当前权威状态快照见 `docs/PROJECT_STATUS.md`；两者冲突时以 `docs/PROJECT_STATUS.md` 为准并修正本文件。以下早期基线描述保留作历史记录，不代表当前状态。

## 当前项目实际状态（基线快照，已过时）

> 此处保留项目初始化阶段的基线记录。**当前实际状态以 `docs/PROJECT_STATUS.md` 为准**（2026-10-31 起）。历史要点：项目从 HBuilderX 初始化模板起步（当时仅注册首页、无业务模块），随后逐步建立组件、类型、状态、服务、路由与 47 个页面。

## 已完成事项


- 检查 Git 分支、工作区状态、近期提交和文件清单。
- 阅读当前 UniApp x、Vue 3、UTS、`.uvue`、主题和平台配置。
- 检查并读取工作区最新版设计源文件。
- 建立项目入口规范：`AGENTS.md`。
- 建立决策记录：`docs/DECISIONS.md`。
- 建立真实状态记录：本文件。
- 建立第一阶段计划：`docs/IMPLEMENTATION_PLAN.md`。
- 实现品牌主题令牌、通用按钮和状态标签组件。
- 实现共享类型、轻量会话/身份/申请状态和本地 Mock 持久化。
- 实现统一数据服务入口、公开首页 Mock 数据、登录 Mock、服务者申请 Mock。
- 实现路由目标保存、登录引导和登录后恢复。
- 实现登录页、身份选择页、普通用户首页、单页服务者申请页。
- 实现游客公开浏览、账号操作登录引导、开发测试登录、身份选择、申请提交、审核状态、拒绝重提历史和工作台入口展示。
- 首页动态封面支持多照片数据模型，并以固定高度的三图组合区域展示，当前使用项目内品牌插画图片。
- 新增 C07 动态外层列表页：推荐/关注/附近、搜索入口、双列动态流、游客关注登录引导。
- 新增 C09 资讯列表页：推荐/同城/安全/活动、推荐大图、图文/视频资讯卡片。
- 新增 C11 消息列表页：订单消息/系统通知、安全提示、客服入口、游客登录引导、会话列表。
- 新增 C19 个人中心页：资料卡、2×3 快捷宫格、功能菜单、服务者状态和工作台入口。
- 一级页面使用 UniApp x 原生 `tabBar`，统一首页、动态、资讯、消息、我的五个入口；原自定义底部导航已从页面引用中移除，以避免切换页面时重建闪烁。
- 新增动态、资讯、消息、个人资料 Mock 数据服务和共享类型。
- 新增 6 张场景插画和 7 张头像插画，替换原占位图，并为首页、动态、消息、个人中心补充独立头像字段。
- 新增 C05 搜索页、FaceTo 字标替代图和搜索功能图标，首页及动态页搜索入口已接通。
- 新增 C06 搜索结果页，支持五类结果 Tab、筛选 Chip、服务者/服务/动态/资讯卡片和 Mock 数据。
- 将多个横向 Tab/筛选区抽取为 `SegmentTabs` 组件，修复选项过多时无法横向滚动和被遮盖的问题。
- 优化搜索结果服务者与服务的价格展示和间距。
- 新增 C13 服务者主页、C14 服务详情页、C08 抖音式动态详情页。
- 打通首页封面/预约到服务者主页、服务者服务到服务详情、动态到动态详情的跳转关系。
- 优化服务者主页、服务详情媒体轮播和动态详情抖音式上下滑动切换。
- 接入示例视频素材，动态流同时支持视频动态和图片动态测试。
- 替换服务者收藏按钮为图片图标，修复真机上 Unicode 图标空白问题。
- 修复动态视频默认播放、暂停按钮点击层级和视频/图片动态切换。
- 新增 C15 确认订单页和 C16 支付成功/失败结果页，服务详情预约入口已接入。
- 新增 C21 我的订单页，支持订单状态筛选、订单卡片、支付/查看/再约操作。
- 新增 C17 订单详情页，支持状态图标、服务/预约/双方/金额/进度信息。
- 新增 C22 我的收藏页，支持收藏列表、分类筛选、取消收藏和空状态。
- 新增 C23 我的关注页，支持关注服务者区、最新动态流和 C22 同款空状态。
- 新增 C32 设置页，支持账号安全、隐私、通知、通用、关于我们和退出登录模块。
- 替换 C32 的 12 个设置图标为用户提供素材。
- 新增 C25 我的动态页，支持动态列表、统计和无动态空状态。
- 替换 C25 的返回、发布、媒体、点赞、评论和空状态素材。
- 新增 C26 我的钱包页，支持余额、冻结金额、充值提现、支付方式和交易记录。
- 替换钱包页客服、余额、冻结和支付方式管理图标。
- 新增 C27 我的优惠券页，支持可用/过期优惠券状态和交易卡片。
- 新增 C28 会员中心页，支持会员权益、套餐选择和开通操作。
- 新增 C29 实名认证页，支持姓名/身份证表单、认证状态和固定提交栏。
- 新增 C12 消息聊天详情页，支持聊天区滚动、订单信息和输入工具栏。
- 新增 C10 资讯详情页，支持文章正文、推荐服务卡和底部互动栏。
- 新增 C18 发表评价页，订单列表增加待评价状态并接通评价入口。
- 新增 C20 编辑资料页，支持头像、基础资料和兴趣标签编辑。
- 新增 C24 我的评价页，支持我评价的/我收到的双列表。
- 新增 C39 关于我们页和 C40 客服帮助页。
- 新增 P04 发布动态页，支持图片/视频、文案、关联服务、可见范围和发布操作。
- 增加普通用户“成为服务者”入口，并将 Mock 申请提交调整为测试环境直接通过。
- 新增 P01 服务者工作台首页，支持今日概览、待处理事项、数据概览和快捷入口。
- 新增 P02 服务者资料管理页，并在工作台增加资料管理入口。
- 新增 P03 动态管理页，接通发布动态、编辑、删除和数据入口。
- 新增 P05 服务管理页，支持服务列表、状态管理和上下架 Mock 操作。
- 新增 P06 服务创建/编辑页，支持服务资料、封面、标签和草稿/审核操作。
- 新增 P07 排期管理页，支持月历/周历切换、前后月份切换、14 天周历横向滚动、日期选择、可约/不可约/已预约时段、休息设置、按月批量设置和 Mock 排期持久化。
- 新增 P08 服务者订单管理页，支持状态筛选、订单摘要、用户/服务/预约信息、接单、拒单确认、确认完成和 Mock 状态持久化，并在工作台接通入口。
- 新增 P09 服务者订单详情页，支持订单状态、用户、服务、预约、金额、操作按钮和订单时间轴，P08 查看详情入口已接通。
- 新增 P10 收入提现页，支持可提现余额、累计收入、处理中金额和收支明细。
- 新增 P11 提现申请页，支持金额校验、全部提现、银行卡/支付宝/微信方式、固定底部确认栏和 Mock 提现记录持久化。
- 新增 P12 评价管理页，支持评分概览、星级分布、评价列表、查看/修改回复和回复持久化。
- 新增 P13 数据看板页，支持周期切换、经营指标、收入趋势和转化漏斗。
- 新增 P14 认证中心页，支持实名、人脸、技能、服务者认证状态和重新认证入口。
- 服务者工作台快捷入口已补齐订单、服务、排期、动态、收入、评价、数据和认证八项功能。
- 新增通用内容详情页，关于我们中的用户协议、隐私政策已接通；当前使用开发模板，等待用户提供正式文案后替换。
- 接入手机号短信验证码登录 API，包含发送验证码、登录、Token 保存、刷新接口边界和登录后状态恢复；微信登录与 Apple 登录仍保留平台配置待接入。
- 接入首次身份选择、服务者入驻申请、申请图片上传、当前申请查询和拒绝/取消后重新提交 API；开发测试账号继续走 Mock 状态。
- 整理统一 API 配置和请求客户端，域名、API 前缀、Token、幂等键、超时和响应解析集中在 `api-config.uts` / `api-client.uts`。
- 登录、刷新后同步后端 `/users/me/` 会话；退出登录调用后端注销接口并清理身份、申请、权限及待恢复状态。
- 修复 `not_submitted` 等“未提交”状态误判为审核中的问题；API 返回 401 时统一提示重新登录并跳转登录页。
- 服务者申请生活照改为支持 3-9 张多图上传，并展示后端 `details` 字段中的具体校验信息。
- 服务者申请图片预览改用后端签名 `display_url`，审核中/已通过只读展示已提交资料。
- 完成个人资料查询/修改、头像上传、兴趣标签和城市选项接口联调；我的页面同步真实资料，编辑资料页支持性别、年龄、城市和兴趣标签。
- 完成服务者资料管理、服务列表、创建/编辑服务、上下架和提交审核的真实接口接入。
- 首页服务者卡片流已接入 `/home/feed/`，支持类目筛选、城市参数、推荐排序、游标分页和媒体 `display_url`。
- 修复 P06 创建模式空参数、类目变量和标签数组模板迭代导致的 Android 闪退，并加固重复进入编辑页的运行时状态。
- 修复 P06 编辑模式首次进入的 Android 白屏/闪退风险：服务类目改为固定按钮，不在模板中对静态数组执行 VFor，避免 Vapor 共享数据迭代期间更新事件映射。
- 将 P05 服务管理、P03 动态管理、C25 我的动态的统计派生值改为显式刷新函数，避免 Android 真机响应式数组迭代时的并发修改风险。
- 隐藏动态浏览态中心控制按钮，点击媒体即可播放/暂停。
- 动态滑走时停止并释放上一条视频上下文，避免上一条声音继续播放。
- 调整首页分类 Tab 宽度和外边距，修复服务详情 `align-items: baseline` 不受支持警告。

## 当前进行中的事项

- P09-P14 页面代码已完成，正在等待 Android 真机交互和视觉验收。
- 尚未完成 Android 模拟器/真机的一级导航与页面流程回归，也未完成 iOS、HarmonyOS、微信小程序验证。

## 待处理事项

- 确认设计源文件的版本和页面视觉细节。
- 确认第一阶段公开数据和登录恢复动作。
- 补充确认服务者申请字段的校验、图片规格、身份证信息形式和隐私安全要求。
- 验证 Android、iOS、HarmonyOS、微信小程序的 UniApp x 编译与平台能力。
- 在 HBuilderX 中复验修复后的 scroll-view、渐变和选择器样式，并确认真机样式恢复。
- 完成 Android 优先运行验证，检查一级导航、游客公开浏览、私有数据登录引导和账号状态。
- 有条件时验证 iOS、HarmonyOS、微信小程序。
- 后续实现 C08、C10、C12 详情/聊天页和 C19 的子页面。

## 已知问题与潜在风险

1. 项目仍为初始化模板，没有业务模块、数据层、共享状态、路由守卫或测试。
2. `platformConfig.json` 仅声明 `APP-ANDROID`，与四平台目标不完全一致。
3. `manifest.json` 中微信小程序 appid 为空，iOS 配置基本为空，未发现 HarmonyOS 独立配置。
4. 项目没有 `package.json`、lockfile、TypeScript 配置、Lint 配置或测试脚本，无法通过依赖声明确认 Vue/UTS/UniApp x 的精确版本。
5. 页面脚本使用 `lang="uts"`，不能直接当作普通 Vue TypeScript 代码处理。
6. `uni.scss` 仍为默认主题变量，不能直接视为最终品牌主题。
7. 尚未验证 Vapor、Apple 登录、微信登录、短信登录、原生插件和小程序能力。
8. 未提交申请表单不能持久化，但审核历史需要持久化；两者必须在数据模型中分离。
9. 服务者申请包含真实姓名、身份证信息、头像和生活照等敏感个人信息；当前开发 Mock 仅保存脱敏身份证摘要，不保存未提交表单，但真实 API 仍需完整安全方案。
10. 开发测试入口已按 `process.env.NODE_ENV == 'development'` 控制展示，但正式打包仍需实际验证入口彻底隐藏。
11. 当前开发环境的 HBuilderX `cli` 启动失败并提示 `Incompatible processor ... neon`，因此尚未完成 HBuilderX 实际编译。

## 最近一次实际验证结果

订单详情见面双方和进度时间线完善：订单详情页改为仅通过 `orderId` 调用 `/api/v1/orders/{order_no}/` 获取数据，不再依赖页面路由传入服务、价格、用户等详情。页面支持服务者/预约用户头像、昵称、认证状态、脱敏手机号，以及订单进度时间线；解析层兼容 `participants/parties/meeting_parties` 与 `timeline/events/history/status_history` 字段。订单状态卡按待支付、待接单、待履约、进行中、已完成、已取消映射对应图标和背景色。静态导入检查与 `git diff --check` 通过。最新 OpenAPI 文档地址当前 TLS/网络连接不稳定，真实字段名和 Android 真机展示待验证。

我的页面图标替换：按用户提供素材替换“成为服务者、我的订单、我的收藏、我的关注、钱包、优惠券、会员中心”图标，素材已保存至 `static/profile/`，快捷入口改为显示真实图标图片。静态导入检查和 `git diff --check` 通过；Android 真机视觉验收待执行。

订单列表、订单详情、订单数量汇总和个人数量汇总接入：服务详情页改用公开 `/api/v1/services/{service_id}/`，确认订单页从服务者资料页传递真实 `provider_public_id` 与 `service_id`，预约时段和报价不再使用 Mock 服务 ID。订单列表/详情接入 `/api/v1/orders/`、`/api/v1/orders/{order_no}/`，未支付订单支持确认弹窗后余额继续支付，支付结果页展示服务名称、服务者、预约时间、服务价格和失败原因；我的页面订单、收藏、关注数量接入 `/api/v1/users/me/summary/`，订单状态数量接入 `/api/v1/orders/summary/`。静态扫描（51 个 UVue、104 个 UTS/UVue 源文件）、导出引用交叉检查、括号平衡、UVue 样式约束、数组型 computed 检查和 `git diff --check` 均通过。Android 真机验收待执行。

下单前金额试算接口接入后的验证：已读取 `/api/v1/orders/quotes/` 的 `OrderQuoteRequestRequest` 与 `OrderQuoteResponse`。确认订单页现在选择预约时段后自动调用报价接口，实时更新服务每小时价格、预约小时数、服务原价、优惠金额、平台服务费和最终应付金额，并使用报价返回的 `service_version`、`slot_version` 作为创建订单的乐观锁参数。页面不再显示“下单后计算”或“以订单快照为准”，未完成报价时显示“金额待计算”。同时预约时间查询已使用最新 `/providers/{id}/availability/` 参数：按服务者未来 30 天范围查询，并按 `service_id` 过滤可预约时段；用户选择日期后展示该日期对应的 `OPEN` 时段。报价接口 OpenAPI 契约检查通过，未登录实测返回 401。静态扫描（51 个 UVue、104 个 UTS/UVue 源文件）、导出引用交叉检查、括号平衡、UVue 样式约束、数组型 computed 检查和 `git diff --check` 均通过。Android 真机验收待执行。

公开服务详情、订单汇总和我的页面数量汇总接入：服务详情页改用 `/api/v1/services/{service_id}/` 公开服务接口，不再依赖服务者管理端接口；服务者资料页点击服务时传递真实服务 ID，点击“立即预约”默认使用第一个服务，点击具体服务则使用对应服务。确认订单可预约时间请求包含 `provider_public_id` 路径参数、真实 `service_id` 和选择日期。订单列表/订单详情接入 `/orders/`、`/orders/{order_no}/`，订单数量汇总接入 `/orders/summary/`，我的页面订单、收藏、关注数量汇总接入 `/users/me/summary/`。公开服务详情实测返回 200；订单汇总、我的汇总未登录返回 401。静态扫描（51 个 UVue、104 个 UTS/UVue 源文件）、导出引用交叉检查、括号平衡、UVue 样式约束、数组型 computed 检查和 `git diff --check` 均通过。Android 真机验收待执行。

服务者服务详情与下单服务 ID 修复：服务者资料页点击具体服务时传递真实 `service.id`，点击“立即预约”默认使用第一个服务；多个服务时用户点击哪个服务，后续下单就使用哪个服务。服务详情页接入 `/provider-services/{service_id}/` 真实服务查询，并保留真实 `service_id` 传递到确认订单页，避免再把 `service-billiards-001` 这类 Mock ID 发给可预约时段和报价接口。服务详情接口 OpenAPI 契约检查通过，未登录实测返回 401。当前完整下单流程仍需 Android 真机验证，尤其是真实服务 ID、报价、创建订单和余额支付串联。

预约下单、余额支付和钱包相关真实 API 对接后的验证：确认下单页改为直接创建预约订单并使用余额支付，预约日期/时间来自服务者可约时间接口，提交时携带 `service_id`、`slot_id`、`expected_service_version`、`expected_slot_version` 和备注；支付接口固定使用 `BALANCE`。钱包页接入 `/wallet/` 与 `/wallet/transactions/`，展示真实可用余额、冻结金额和交易流水，隐藏充值、提现和支付方式管理入口。支付结果页改为展示本次订单号、服务、预约时间、金额和余额支付结果。OpenAPI 订单/钱包请求响应契约检查通过，订单、钱包、流水端点未登录实测返回 401。静态扫描（51 个 UVue、104 个 UTS/UVue 源文件）、导出引用交叉检查、括号平衡、UVue 样式约束、数组型 computed 检查和 `git diff --check` 均通过。Android 真机验收待执行。

订单/钱包业务仍需后端完善：
1. 公开可预约时段响应建议返回 `service.version`，避免客户端只能依赖服务者资料页传递 `expected_service_version`。
2. `POST /orders/{order_no}/pay/` 当前响应为泛型 Object，建议返回标准 `OrderResponse`，包含支付后订单状态、价格快照和钱包余额。
3. `OrderResponse.service` 与 `OrderResponse.schedule_slot` 当前为泛型 Object，建议提供正式服务/时段响应模型。
4. 钱包流水建议增加分页、月份筛选、交易标题/状态展示字段。
5. 如果后续开放充值、提现、支付方式管理，需要普通用户侧接口；当前只有管理员测试充值接口。
6. 订单取消、拒绝、接单、开始、完成、确认和评价接口已有能力，但本次只完成用户预约下单与余额支付，订单管理页后续接入。
7. 下单与支付需要后端保证幂等和余额扣减原子性，避免重复创建订单或重复扣款。

服务者排期管理真实 API 对接后的验证：已通过新 Cloudflare 文档地址读取 OpenAPI，确认 `/provider-schedule/calendar/`、`/provider-schedule/calendar/{day}/`、`/provider-schedule/bulk-update/`、`/provider-schedule-slots/{slot_id}/status/`、`/provider-schedule/rules/`、`/provider-schedule/rules/{rule_id}/` 具备完整请求/响应模型。新增 `services/provider-schedule-api.uts`，排期页接入真实月历/周历查询、单日时段查询、单时段 OPEN/CLOSED 状态切换、工作日/周末/全部日期批量设置、已预约/锁定时段保护、排期版本号和批量结果反馈。页面日期改为真实当前日期，修复月份切换标题、单日选择标题和周历查询；“保存排期”改为即时保存语义并提供刷新。页面已限制只能查看和操作今天及未来日期/时段：过去日期不可点击，过去时段不可切换，当天批量操作只处理当前时间之后的时段，月份不能往前翻到过去。排期规则读取、创建、删除也已接入服务层，供后续规则管理 UI 使用。OpenAPI 契约检查 8 个方法和 5 个响应模型通过；新地址排期读取端点未登录实测返回 401，符合鉴权边界。静态扫描（51 个 UVue、102 个 UTS/UVue 源文件）、导出引用交叉检查、括号平衡、UVue 样式约束、数组型 computed 检查和 `git diff --check` 均通过。Android 真机验收待执行。

动态点赞、评论业务完善后的验证：已从更新后的 OpenAPI 核对 `/moments/{moment_id}/like/` 的 POST/DELETE、`/moments/{moment_id}/comments/` 的 GET/POST、`/comments/{comment_id}/` 的 DELETE。动态列表点赞按钮接入真实点赞/取消点赞并同步点赞数；动态详情接入点赞/取消点赞、关注服务者、评论面板、评论列表、发表评论和删除本人评论。评论内容限制 1–1000 字，评论发布后同步评论数；删除仅对本人评论展示。未登录访问点赞、评论均通过登录引导恢复原操作。实测相关端点未登录返回 401，符合鉴权边界；OpenAPI 5 个方法定义检查通过。静态扫描（51 个 UVue、101 个 UTS/UVue 源文件）、导出引用交叉检查、括号平衡、UVue 样式约束、数组型 computed 检查和 `git diff --check` 均通过。Android 真机验收待执行。当前 OpenAPI 没有查询“当前用户是否已点赞/已关注”的读取接口，客户端只能以本地会话内状态作为初始值并在操作后以 LikeResponse/FollowResponse 校准；如需跨页面、跨冷启动准确回显，后端需在动态响应中返回 `viewer_state.is_liked/is_following` 或提供状态查询接口。

服务者资料页、我的关注、我的收藏真实 API 对接后的验证：已从更新后的 OpenAPI 核对 `/providers/{provider_public_id}/`、`/providers/{provider_public_id}/reviews/`、`/providers/{provider_public_id}/availability/`、`/users/{user_public_id}/follow/`、`/me/following/`、`/me/favorites/`、`/favorites/`，并确认动态点赞/评论接口已补充。新增 `services/provider-public-api.uts` 与 `services/social-api.uts`；首页卡片跳转服务者资料页时传递距离、类目和认证回退信息；服务者资料页接入真实资料、服务、动态、评价、可预约时间、关注和收藏；我的关注页接入关注列表、关注者公开资料和关注动态；我的收藏页接入收藏列表、收藏/取消收藏，并支持服务者、服务、动态收藏目标跳转。实测 `/providers/{id}/` 返回完整 `services/moments/statistics/viewer_state`，reviews/availability 返回列表，`/me/favorites/` 与 `/me/following/` 未登录返回 401，符合鉴权边界。静态扫描（51 个 UVue、101 个 UTS/UVue 源文件）、导出引用交叉检查、括号平衡、UVue 样式约束、数组型 computed 检查和 `git diff --check` 均通过。Android 真机验收待执行；动态点赞/评论接口已提供但本次未扩展动态评论 UI，列为后续任务。待后端确认：`DELETE /favorites/` 的目标参数形式（当前客户端同时传 query 与 JSON body 兼容）；公开服务者资料响应建议补充认证状态，避免从收藏/关注页进入时无法显示真实认证徽章。

公开动态页真实 API 对接后的验证：已读取开发环境接口文档 `http://192.168.10.9:8000/api/v1/docs/`，并从 `/api/v1/schema/` 核对公开动态相关接口：`/moment-options/categories/`、`/moments/`、`/moments/{moment_id}/`、`/moments/{moment_id}/neighbors/`。新增 `services/moments-api.uts`，动态列表页接入推荐/关注/附近、游标分页、加载/错误/空态和登录引导；动态详情页接入详情与前后相邻动态、上下滑动、图片横滑、动态文案、标签和关联服务卡。真实 HTTP 实测本地开发后端和项目当前 Cloudflare API 均返回 `code=0`，列表 `data` 为数组、分页游标位于 `meta.next_cursor`，详情 `data` 为对象，neighbors 返回 `previous/current/next`。静态扫描（51 个 UVue、99 个 UTS/UVue 源文件）、导出引用交叉检查、括号平衡、UVue 样式约束、数组型 computed 检查、页面直接 Mock 导入检查和 `git diff --check` 均通过。Android 真机动态页交互与视觉验收待执行。后端随后补充了动态点赞/评论接口和动态发布者头像/认证字段；动态页点赞评论交互待后续接入。用户已反馈此前真实 API 登录/入驻/资料/服务/动态管理、首页数据、服务者动态管理前三项基本验证没问题，体验优化后续处理；`ConcurrentModificationException` 昨天处理后暂未复现，仍继续跟进。

服务者动态管理 API 对接后的验证：已读取后端 OpenAPI 中 `/api/v1/provider-moments/` 全部接口（列表、创建草稿、详情、修改、删除、发布、mountable-services）；新增 `services/provider-moments-api.uts`，重写 `pages/provider/moment-manage.uvue` 与 `pages/moment/publish.uvue`，发布页新增挂载服务选择面板；开发测试账号仍走 Mock，真实账号走接口；改动文件括号平衡、导出/引用交叉检查、UVue 样式约束全项目扫描和 `git diff --check` 均通过。Android 真机联调（图片上传、草稿/发布/删除、挂载服务选择）待用户测试。

首页真实数据修复后的验证：已用 HTTP 请求实测 `/api/v1/home/feed/` 与 `/api/v1/provider-options/service-categories/`，确认接口可访问且 `data` 直接返回数组、类目选项包含 `code/name`；已修复首页响应结构解析（`data.results` 与 `data` 数组兼容）、分页游标改读 `meta.next_cursor`、分类 Tab 改为类目接口动态加载并按 `category_code` 服务端筛选、`MOCK_PASSED` 认证标签展示；改动文件的静态约束检查通过。Android 真机首页卡片、分类切换、分页加载待用户验证。

API 请求层整理后的验证：Cloudflare 测试域名健康检查返回 `200`，统一配置/客户端及身份、入驻申请调用链的 UTS/Vapor 编译产物已生成，静态检查通过。身份选择与入驻申请 API 接入后的验证：接口文档 OpenAPI 已读取，身份选择、媒体上传、申请创建、当前申请查询和版本化重新提交的 UTS/Vapor 编译产物已生成，静态检查通过；Android 真机上传、Token 鉴权和后端业务状态待测试。登录 API 接入后的验证：`auth-api.uts`、`session-state.uts`、登录页 Promise 调用链和 UTS/Vapor 编译产物已生成，静态检查通过；Android 真机网络请求、Token 保存和错误响应待测试。P09-P14 完成后的验证：六个页面路由、数据服务、提现/回复/订单状态操作的 UTS/Vapor 编译产物已生成，50 个 UVue 文件静态约束检查通过，`git diff --check` 通过；Android 真机验收待执行。P07 月历切换和周历横向滚动优化后的验证：`pages.json` 路由解析通过，43 个 UVue 文件脚本/样式约束扫描通过，P07 页面与数据服务 UTS/Vapor 编译缓存已生成，`git diff --check` 通过。Android 真机交互与视觉复验待执行。用户已反馈 P06 编辑模式暂时不再出现白屏；该结论来自用户测试，仍建议继续覆盖重复进入和不同服务场景。此前 C07/C09/C11/C19 静态检查通过，HBuilderX 曾有真实编译记录但仍有平台警告；相关警告已按 UniApp x 语法修复。此前项目基线验证如下：

本次执行的只读基础检查：

- Git 分支和状态检查：通过。规范文档创建前，当前分支为 `main`，工作区除未跟踪设计源文件外无其他变化。
- 文件和目录清单检查：通过。
- 现有配置、入口、页面和主题文件静态阅读：通过。
- 设计源文件存在性、标题和设计系统内容检查：通过；已确认包含 C03 登录、C04 首页、C36 服务者申请页及相关设计系统。
- Node/npm/pnpm/Java/HBuilderX 环境识别：通过；HBuilderX 版本为 `5.26.2026091802`。
- 跟踪文件差异完整性检查：`git diff --check` 通过，无报告错误。

尚未执行且不能报告为通过：

- UniApp x/UTS 编译。
- Android、iOS、HarmonyOS、微信小程序构建。
- 登录授权、短信、Apple 登录、微信登录联调。
- UI 视觉逐页比对。
- 自动化测试、Lint、类型检查（当前项目没有对应脚本或配置）。
- 原生插件和 SDK 验证。

## 下一项建议执行任务

1. 在 HBuilderX 中打开项目并执行 Android 编译/运行，修复真实 UTS、UVue、Vapor 和样式兼容问题。
2. 按九条核心流程完成 Android 优先回归。
3. 记录 iOS、HarmonyOS、微信小程序的真实编译和运行结果。
4. 完成验证后再决定是否进入独立个人中心、工作台及后续业务页面。


用户待支付取消与服务者订单管理 API 对接后的验证：用户订单列表和订单详情在待支付状态提供“取消订单”，取消前二次确认并调用 `/orders/{order_no}/cancel/`；订单详情同时支持余额继续支付。服务者订单列表/详情从 Mock 切换到 `/orders/?role=PROVIDER`、`/orders/{order_no}/?role=PROVIDER`、`/orders/summary/?role=PROVIDER`，支持状态筛选、待接单/今日预约/已完成统计、接单、拒单二次确认和确认完成，写操作使用 `expected_version` 乐观锁，成功后刷新数据；服务者详情继续展示用户、服务、预约、留言、金额和订单进度。订单展示日期已规范为 `YYYY-MM-DD`，用户订单卡显示日期和时间段。改动文件静态括号/UVue 样式约束检查、导出引用交叉检查和 `git diff --check` 通过。Android 真机验收待执行；iOS、HarmonyOS、微信小程序未验证。后端已确认 `POST /orders/{order_no}/actions/{action}/` 的 `action` 枚举为小写 `accept`、`start`、`complete`、`confirm`，并已同步修改。


订单动作枚举确认与全操作二次确认后的完善：后端确认动作枚举为 `accept`（服务者接单：`PENDING_ACCEPT`→`PENDING_SERVICE`）、`start`（服务者开始履约：`PENDING_SERVICE`→`IN_SERVICE`）、`complete`（服务者完成服务：`IN_SERVICE`→`PENDING_CONFIRM`）、`confirm`（用户确认完成：`PENDING_CONFIRM`→`COMPLETED`）。状态解析同步支持 `PENDING_SERVICE`、`IN_SERVICE`、`PENDING_CONFIRM`，兼容旧状态值；用户订单新增“待确认”筛选与确认完成入口，服务者订单新增“开始履约”和“完成服务”入口。接单、开始履约、完成服务、用户确认完成、拒单和取消订单均增加二次确认；写操作继续携带 `expected_version`。改动文件静态括号/UVue 样式约束检查、导出引用交叉检查和 `git diff --check` 通过。Android 真机验收待执行，iOS、HarmonyOS、微信小程序未验证。


钱包交易记录空列表修复：定位到 `/wallet/transactions/` 有记录但页面为空的原因是 `services/wallet-api.uts` 只按 `data` 直接数组解析；当后端返回 `data.results`、`data.items`、`data.records`、`data.transactions` 或分页包装对象时，页面得到空数组。已增加交易列表来源解析，兼容直接数组、常见分页字段和嵌套 `data`，并兼容 `transaction_no/id`、`amount_minor/amount`、`created_at/occurred_at`、`status_text/status` 等字段差异。钱包交易页无需改调用链。钱包解析文件括号平衡、钱包页 UVue 样式约束和 `git diff --check` 通过；Android 真机需重新进入钱包页验证，接口网络本次未能从当前环境直连验证。


服务者资料详情状态图标与全局爱心图标替换：按用户素材新增 `static/provider-detail/` 图标，包括预约日历、未关注/已关注、未收藏/已收藏和实名认证图标；服务者资料详情“立即预约”、关注、收藏、认证标识均替换为素材图标。关注/收藏按钮按参考图调整状态样式：已关注使用浅灰背景和灰色确认图标，已收藏使用浅粉背景、粉色描边和实心爱心；未关注按钮保持 `#FD5A6B` 背景和白色文字，未收藏按钮保持浅色描边。服务详情预约按钮、收藏按钮和认证标识同步更新。所有收藏/点赞爱心统一替换为新素材，覆盖首页收藏、服务收藏、资讯点赞/收藏、动态列表点赞、动态详情点赞、我的动态点赞统计和收藏列表；`static/search/heart-*.png`、`static/moments/icon-heart-*.png` 已替换为同套素材。改动文件脚本/样式括号平衡、UVue 样式约束扫描和 `git diff --check` 通过。Android 真机图标清晰度、按钮状态和点赞/收藏交互待验证。


订单评价入口与评价 API 对接：按后端 OpenAPI 核对并接入 `GET /review-options/tags/`、`GET /orders/{order_no}/reviews/`、`POST /orders/{order_no}/reviews/`。订单列表和订单详情改为读取 `progress.current_status` 与 `progress.review_status`，只有 `COMPLETED + NOT_REVIEWED` 才展示“去评价”；我的订单列表已去掉“待评价”Tab。评价页改为传入真实 `orderId`，加载真实订单服务者信息和后端评价标签，提交 `rating/content/tag_codes/is_anonymous`，并拦截重复评价。`services/mock-order.uts` 同步补充新状态字段，保留开发 Mock 可用性。当前 OpenAPI 未提供“我的评价列表”接口，我的评价页仍为 Mock；服务者评价回复接口本次未纳入订单评价流程。改动文件括号平衡、UVue 样式约束扫描、导出引用交叉检查和 `git diff --check` 通过。Android 真机待验证评价入口、标签选择、提交和重复评价拦截；iOS、HarmonyOS、微信小程序未验证。


订单评价空结果误判修复：`GET /orders/{order_no}/reviews/` 返回 `data` 为 `null`、空对象、空数组或 `{review:null}` 时，评价页此前可能把空对象映射成空评价并提示“已评价”后退出。现在仅当评价数据包含 `id`、`order_no`、`created_at` 或有效 `rating` 时才判定为已评价，其余空结果统一返回 `ORDER_REVIEW_NOT_FOUND`，页面继续停留在发表评价页。评价解析括号平衡和 `git diff --check` 通过；Android 真机复验未评价订单进入评价页不再误退出。


评价页星星交互与加载闪退防护：按用户素材新增 `static/review/star-empty.png` 和 `static/review/star-filled.png`，五星评分改为点击切换未点亮白色星星/点亮橙色星星，并保留评分文案反馈。针对 Android `ConcurrentModificationException`，评价页改为串行加载订单详情、订单评价状态和评价标签，标签数组在隐藏加载态下复制生成新数组后再一次性挂载；标签列表加载完成前不渲染 `v-for`，避免数据加载期间响应式数组迭代冲突。评价页脚本/样式括号平衡、UVue 样式约束扫描、素材哈希核对和 `git diff --check` 通过。Android 真机需复验进入评价页加载、快速点击星星、选择标签和提交评价；该崩溃此前属于全局 Vapor 偶发问题，仍继续跟进其他页面日志。


收款方式、收益提现和评价管理 API 对接：已读取新域名 OpenAPI，API 配置切换到 `https://survey-referrals-ambient-economy.trycloudflare.com`。新增 `services/finance-api.uts`，接入 `/payout-methods/`、`/earnings/account/`、`/earnings/transactions/`、`/withdrawals/`；新增收款方式列表/绑定页面，支持银行卡、支付宝、微信、默认方式和停用。用户钱包新增收款方式与提现入口，用户提现使用 `REFERRAL_REWARD`；服务者收入页和提现页接入 `PROVIDER_INCOME` 收益账户、流水、提现申请和收款方式选择。我的评价页接入 `/me/reviews/`，改为待评价/已评价双列表；服务者评价管理接入 `/provider-reviews/` 和 `/provider-reviews/{review_id}/reply/`，支持真实评价列表与回复。已核对 OpenAPI 中 PayoutMethod、EarningAccount、Withdrawal、MyReview、ProviderReview 请求响应模型。静态括号检查、UVue 样式约束扫描、`pages.json` 解析和 `git diff --check` 通过。Android 真机待验证收款方式绑定、默认/停用、用户与服务者提现、评价列表和回复；iOS、HarmonyOS、微信小程序未验证。


钱包收款方式入口样式修复：修复 `pages/wallet/wallet.uvue` 中旧的 `.wallet-actions` 横向布局与新增收款方式入口样式重复覆盖的问题，导致标题、说明和箭头被挤到同一行并发生遮挡。现在每个入口使用独立的纵向主内容区，标题和说明分行显示，箭头固定在右侧；同时移除重复样式。钱包页样式扫描、括号平衡和 `git diff --check` 通过。


第一批通用 UI 图标替换：按用户提供的 13 个图标新增 `static/ui/` 素材，包括返回、右箭头、更多、关闭、分享、勾选、信息、警告、搜索、添加、时间、地点和订单图标。全项目页面/组件中的对应文字图标已替换为 `<image>`，覆盖导航、订单、钱包、聊天、动态、服务者工作台、认证、发布、设置和评价等页面；动态勾选、认证标签、支付方式默认态和搜索结果箭头也改为图标组件展示。模板标签、脚本/样式括号、UVue 样式约束和 `git diff --check` 通过。Android 真机待验证图标尺寸、颜色和各页面对齐效果。


搜索页第二批图标替换：按用户素材替换搜索、语音、删除、热门搜索、附近陪伴和实名认证 6 个图标，更新 `static/search/search.png`、`microphone.png`、`trash.png`、`sparkle.png`、`location.png`、`shield.png`。搜索页和搜索结果页共用搜索图标，帮助页搜索、实名认证页盾牌引用同步更新。素材哈希核对和 `git diff --check` 通过，Android 真机视觉效果待验证。


首页消息与私信图标替换：按用户素材新增 `static/ui/icon-message.png` 和 `static/ui/icon-chat.png`，替换首页右上角消息入口的 `✉` 和动态卡片“私信”按钮的 `◌`。首页图标尺寸和布局样式同步更新，素材哈希核对与 `git diff --check` 通过，Android 真机视觉效果待验证。


首页城市切换样式和图标替换：按参考图新增 `static/ui/icon-location-city.png` 与 `static/ui/icon-chevron-down.png`，首页左上角改为浅青色圆角城市切换胶囊，显示定位图标、城市名称和黑色下拉箭头；同时保持搜索框和消息入口布局。首页模板、样式括号检查和 `git diff --check` 通过，Android 真机视觉效果待验证。


收款方式图标替换：按用户素材新增银行卡、微信、支付宝图标 `static/ui/icon-bank-card.png`、`icon-wechat-pay.png`、`icon-alipay.png`，绑定收款方式页三种选项改为图标加文字的纵向按钮，调整图标尺寸、选项高度和三项间距；收款方式列表、用户提现和服务者提现的到账方式也同步使用同一套图标。脚本/样式括号检查、UVue 样式约束扫描和 `git diff --check` 通过，Android 真机视觉效果待验证。


申请提现到账方式图标显示修复：用户提现和服务者提现页的银行卡、支付宝、微信图标此前使用 `<image>` 但样式仍是旧的文字图标尺寸，导致 64px 源图在 72rpx 容器中显示不完整。已统一补充 `method-icon-image` 样式并限制为 40rpx，图标使用 `aspectFit` 完整展示。样式检查和 `git diff --check` 通过，Android 真机待复验。


确认订单地图选点接入：确认订单页“地图选点”改为调用 `uni.chooseLocation`，成功后把选择的地点名称和地址回写到见面地点展示，取消或打开失败时分别给出提示。当前只做 Android 真机测试入口，不改变下单接口和地点数据模型。脚本括号检查和 `git diff --check` 通过；Android 真机地图权限、定位服务、地图选点组件和返回结果待验证，其他平台未验证。


确认订单公共场所图标替换：按用户素材新增 `static/ui/icon-public-place.png` 和 `static/ui/icon-safety-coral.png`，替换确认订单页“公共经营场所”和“请在公共场所见面”左侧的文字图标，调整图标与文字间距。素材与模板样式检查、`git diff --check` 通过，Android 真机待复验。


服务详情页地点、评价和预约日期完善：新增 `static/ui/icon-public-place-building.png`，替换见面地点的文字图标。地点类型增加 `PUBLIC_RATE`/`PUBLIC_PLACE` 到“公共场所见面”的翻译，不再直接展示后端枚举值。用户评价改为调用 `GET /api/v1/providers/{provider_public_id}/reviews/`，展示真实评价人、头像、评分、内容和时间，并同步服务评分/评价数。预约日期改为动态生成今天起近 7 天，保持与确认订单页一致。服务详情脚本/样式括号、UVue 样式约束和 `git diff --check` 通过；Android 真机地图地点、评价列表和七天日期滚动待验证。


自定义地图选点页开发：新增 `pages/location/pick.uvue`，替换确认订单页系统 `uni.chooseLocation` 入口。页面包含搜索框、分类筛选、UniApp 默认地图、当前位置定位、地图标记点、搜索中骨架屏、空结果状态、地点列表和确认地点回写。当前使用 Mock 地点搜索服务，预留后端 `keyword/category/latitude/longitude` 搜索参数；确认地点仅回写确认订单页展示，不传入下单接口。页面标签/脚本/样式扫描、`pages.json` 解析和 `git diff --check` 通过；Android 真机定位权限、地图组件、标记点、列表选择和回写待验证。


地图选点页显示修复：修复页面中函数模板未加调用括号导致的“附近 keyword”等代码文本显示，改为正确渲染搜索标题和空状态关键词；页面样式尺寸全部由 px 转为 rpx，并保持原视觉比例。脚本/样式括号检查、UVue 样式约束扫描和 `git diff --check` 通过，Android 真机布局与地图组件待复验。


地图选点页 Android 空指针修复：真机报错定位到 Tencent 地图 `createUTSMarker` 将空字符串强转为非空 `String`。地图标记点数据缺少 `iconPath`，已为每个搜索结果标记补充 `/static/ui/icon-location.png`。脚本/样式检查和 `git diff --check` 通过，Android 真机需重新进入选择地点页复验。


资讯模块真实 API 对接：使用本地 `api-config.uts` 中的新域名，通过统一 `API_BASE_URL` 接入公开资讯接口。新增 `services/news-api.uts`，对接 `/news/categories/`、`/news/`、`/news/{news_id}/`；资讯列表支持类目切换、推荐列表展示、浏览次数、封面和摘要，资讯详情加载标题、正文/摘要、来源、发布时间、关联服务挂载卡片和来源说明。资讯页和资讯详情页已从 Mock 切换到真实接口，仍保留原有资讯搜索入口提示。脚本/样式括号、UVue 样式约束、`pages.json` 解析和 `git diff --check` 通过；Android 真机资讯列表、类目、详情和封面加载待验证。


地点选择真实接口对接：使用本地新域名接入 `/location-search/quick-keywords/` 和 `/location-search/`，快捷关键词由后端配置驱动，搜索支持自由关键词或快捷关键词二选一，并传递 `GCJ02`、中心经纬度、半径和数量参数。地点结果映射 POI ID、名称、地址、经纬度、距离和分类，渲染到地图标记与地点列表；继续保留当前位置获取、搜索中、空结果、选择地点和确认回写。`services/location-api.uts` 已由 Mock 切换为真实请求。脚本/样式括号、UVue 样式约束、`pages.json` 解析和 `git diff --check` 通过，Android 真机定位、地图、快捷关键词和周边搜索待验证。


登录页第三方图标替换：新增 `static/ui/icon-apple.png`，微信登录使用收款方式微信图标 `static/ui/icon-wechat-pay.png`，替换登录页原来的文字占位图标，并移除旧的圆形背景样式。图标素材核对、脚本/样式括号检查和 `git diff --check` 通过，Android 真机视觉效果待验证。


首页位置、服务者位置和地点凭证接口适配：根据最新 OpenAPI 增加 `PUT /provider/location/`，服务者登录成功后调用 `uni.getLocation` 并提交 `GCJ02` 当前坐标、精度和 `source=LOGIN`，普通用户不保存位置。首页服务卡片流改为 `POST /home/feed/`，浏览时临时使用当前坐标计算距离，不持久化用户位置。地点搜索结果新增 `selection_token`，确认地点后保存 `location_selection_token`，创建订单请求新增必填 `location_selection_token`，确认订单页下单前校验并传递凭证。新增 `services/provider-location-api.uts`、`requestPut`，扩展首页、地点选择和订单创建数据链路。脚本/样式括号、UVue 样式约束和 `git diff --check` 通过；Android 真机登录位置上报、首页 POST、地点 token、订单创建待验证。


订单见面地点同步与打开位置：根据后端 `meeting_location` 快照同步用户订单列表、用户订单详情、服务者订单列表和服务者订单详情的地点名称、地址和经纬度；地点列表展示名称和地址，详情页显示地点详情。用户和服务者订单详情的“查看位置”按钮均改为 `uni.openLocation`，使用订单返回的 `latitude/longitude/name/address` 打开地图；缺少坐标时提示暂无法打开。Mock 订单结构同步补充地点字段。脚本/样式括号、UVue 样式约束和 `git diff --check` 通过，Android 真机订单地点展示和地图打开待验证。


微信登录与手机号绑定接入：使用本地新域名接入 `POST /auth/wechat/login/`，客户端通过 `uni.login(provider=weixin)` 获取微信授权 code，并提交 `code/state/platform` 换取会话。登录响应中的 `requires_phone_binding` 写入会话状态；需要绑定手机号时进入新增页面 `/pages/login/bind-phone`，支持手机号验证码登录验证码和 `POST /users/me/phone-binding/`，绑定成功后同步会话、按角色决定是否上报服务者位置，再继续原登录导航。新增 `pages/login/bind-phone.uvue` 和路由配置。脚本/样式括号、UVue 样式约束、`pages.json` 解析和 `git diff --check` 通过；Android 真机微信 SDK 授权、手机号绑定、账号合并和跳转待验证。


微信支付接口同步：订单支付请求支持 `BALANCE`、`WECHAT_APP`、`ALIPAY_APP`，确认订单页新增微信支付选项，提交订单后按所选支付方式调用 `/orders/{order_no}/pay/`。支付响应新增处理 `payment_action`、`payment_no` 和 `client_payload`：余额支付直接返回结果，微信支付返回 `NATIVE_PAY` 时调用 `uni.requestPayment(provider=wxpay)` 发起原生支付，支付完成后跳转支付结果页；支付结果页不再固定显示“余额支付”。订单支付结果结构已同步补充支付单号、动作类型和原生支付参数。脚本/样式括号、UVue 样式约束和 `git diff --check` 通过，Android 真机微信支付调起、支付回调、订单状态更新待验证。


首次进入协议页与协议阅读封装：新增 `services/agreement-config.uts`，统一管理用户服务协议 `/terms`、用户隐私协议 `/privacy` 及本地协议接受状态；新增 `/pages/agreement/entry` 首次进入协议确认页和 `/pages/agreement/viewer` 通用协议阅读页，阅读页使用 `web-view` 加载本地域名协议地址，后续协议只需在配置中添加定义即可复用。首页首次启动检测协议接受状态，未同意时跳转协议页；关于我们中的用户协议、隐私政策入口切换到通用协议阅读页。脚本/样式括号、UVue 样式约束、`pages.json` 解析和 `git diff --check` 通过，Android 真机首次启动跳转、协议阅读、同意状态持久化待验证。


协议入口改为弹窗式页面：`/pages/agreement/entry` 调整为半透明遮罩加居中协议卡片，保留用户服务协议、用户隐私协议勾选和协议阅读跳转，更接近首次进入 App 的协议弹窗交互。通用协议阅读页和协议配置封装保持不变。脚本/样式括号、UVue 样式约束和 `git diff --check` 通过，Android 真机弹窗视觉、协议跳转和同意状态待验证。


协议弹窗勾选逻辑调整：用户服务协议和用户隐私协议合并为一行统一同意，勾选一次即代表同意全部协议；协议文字仍分别可点击跳转到对应阅读页。脚本/样式括号和 `git diff --check` 通过，Android 真机弹窗布局待验证。


协议阅读页 WebView 空白修复：`pages/agreement/viewer.uvue` 中 `web-view` 的 `src` 误写为 `url.value`。模板里 `ref` 会自动取值，多写 `.value` 后实际拿到的是 `undefined`，导致 WebView 没有加载任何地址而显示空白；已改为 `:src="url"` 并移除调试日志。`git diff --check` 通过；Android 真机协议正文加载待复验（还需确认手机网络可访问 `https://dev.vibeapi.top/terms`、`/privacy`）。


协议阅读页 WebView 空白二次排查：对照 uni-app x 官方 web-view 组件文档，确认 `src` 等关键参数应在组件创建时就确定，创建后补值存在不生效风险。阅读页此前在 `onLoad` 里才给地址赋值，`web-view` 可能先以空地址创建而不加载内容；已增加 `webReady` 状态，仅在协议地址计算完成后创建 `web-view`，保证创建时即带最终 `src`。同时增加 `@error` 加载失败监听：出错时控制台输出错误码与信息并提示“协议加载失败”，便于继续定位（100001 SSL、100002 页面、100003 HTTP）。脚本/样式括号、UVue 样式约束和 `git diff --check` 通过；Android 真机协议正文加载待复验。


协议阅读页 Android 白屏第三轮排查：确认 Web 端可正常加载而 Android 真机仍空白后，按 uni-app x 官方 web-view 文档继续加固：`fullscreen` 改为 `false`（默认 true 会铺满整个页面并覆盖自定义导航栏）、关闭 `dark-mode` 避免系统深色模式影响、加载进度条改为主题珊瑚粉便于观察加载过程；新增页面内可见的失败状态与“重新加载”按钮（失败时展示错误码，重建 web-view 后重试），并增加 10 秒未完成加载的提示，用以区分“加载报错”和“静默不加载”。脚本/样式括号、UVue 样式约束和 `git diff --check` 通过；Android 真机待复验，需反馈导航栏是否显示、是否出现失败提示或 10 秒提示、控制台 `agreement web-view` 日志。


协议阅读页 Android 白屏第四轮排查（加诊断）：真机反馈显示导航栏正常、无任何 `web-view` 事件日志、10 秒后出现“仍在加载中”提示，说明组件创建与加载链路需要逐层定位。本轮为 `web-view` 增加 `id` 并在 `onReady` 用 `uni.getElementById` 输出组件是否真实创建，`onLoad` 输出协议地址与就绪状态，帮助区分“组件未创建 / 创建后未加载 / 加载报错”；样式改为 `flex: 1` 加固定兜底高度 `1400rpx`，排除高度为 0 导致的空白；保留加载进度条、失败面板与重建重试。另记录重要线索：项目含 uni-map/uni-oauth 模块，运行依赖自定义调试基座，若基座版本过旧可能导致原生 web-view 缺失或异常，需重新制作基座后复验。脚本/样式括号、UVue 样式约束和 `git diff --check` 通过；Android 真机待复验，需反馈 `agreement web-view` 开头的全部控制台日志。


协议阅读改为直接跳转网页地址：内嵌 WebView 在 Android 真机持续静默不加载（无 loading/error 事件，Web 端正常，重新制作基座后仍未解决），按用户要求改为点击协议直接打开网页地址。新增 `services/url-launcher.uts` 平台适配层：Android 用 UTS 调用系统浏览器打开（官方 Intent 写法），Web 端新开标签页；iOS/鸿蒙/小程序暂不支持直接打开时自动复制链接并提示。协议弹窗页和“关于我们”的用户协议/隐私政策入口均已切换到该方式；原内嵌阅读页 `/pages/agreement/viewer` 保留备用，暂无入口引用。导入引用交叉检查、脚本/样式括号、UVue 样式约束和 `git diff --check` 通过；Android 真机系统浏览器调起待验证，iOS/HarmonyOS/微信小程序未验证。


协议阅读回归应用内方案并定位基座问题：用户验证发现协议 WebView 在 HBuilderX 标准基座可正常加载、自定义调试基座静默不加载，确认页面代码无误，问题在自定义基座与当前 HBuilderX 运行时版本不匹配（web-view 为内置组件，manifest 无需额外配置）；解决方式为用当前 HBuilderX 重新制作自定义调试基座（保留 uni-oauth/uni-map/uni-location 模块配置）。代码侧按用户要求恢复应用内阅读：协议弹窗页点击《用户服务协议》《用户隐私协议》按 code 参数跳转 `/pages/agreement/viewer`，“关于我们”的协议入口同步恢复；阅读页清理为动态地址绑定（默认先给有效地址）、珊瑚粉进度条、加载失败提示和返回导航，保留用户调试确认的高度写法；删除外部跳转适配文件 `services/url-launcher.uts`，消除 `Could not resolve "android.content.Intent"` 编译错误。脚本/样式括号、UVue 样式约束、导入引用交叉检查和 `git diff --check` 通过；标准基座加载已由用户实测通过，自定义基座待重新制作后复验，iOS/HarmonyOS/微信小程序未验证。


首页公开接口登录失效处理修复：用户反馈正在阅读用户协议时突然被跳转到登录页并提示登录过期。排查定位：首页刷新的 `/home/feed/`、服务类目等请求会携带本地登录凭证，凭证失效后端返回 401 时，全局 401 处理会清空登录态并强制 `reLaunch` 到登录页，与用户当前所在页面无关，因此在协议阅读页也会被“踢出”。按产品规则（游客可浏览公开内容）修复：api-client 新增 `requestGetOptionalAuth`/`requestPostOptionalAuth`，公开浏览接口（首页卡片流、服务类目、服务者公开资料/评价/可约时间、资讯、动态列表与详情）登录态失效时自动按游客身份重试一次且不跳登录页；订单、收藏、关注、钱包等需登录操作的 401 登录引导保持不变。括号检查、导入引用交叉检查和 `git diff --check` 通过；Android 真机待验证“登录过期后浏览首页/协议不被踢出、执行收藏等操作才引导登录”。


未支付订单继续支付页开发：新增 `/pages/order/pay` 订单支付页（收银台），风格与确认订单页一致：服务信息卡、预约时间与见面地点、金额明细（服务价格/平台服务费/应付总额）、支付方式（余额支付含实时可用余额、微信支付）、底部固定“确认支付”栏。不创建新订单：页面按 `orderId` 调用 `GET /orders/{order_no}/` 获取订单详情与版本号，确认弹窗后调用已有 `POST /orders/{order_no}/pay/` 按所选方式支付；`NATIVE_PAY` 时走 `uni.requestPayment(provider=wxpay)`，完成后进入既有支付结果页并展示服务详情，失败带原因。支付前校验订单仍为 `PENDING_PAYMENT`，版本冲突/失败时自动刷新订单详情。我的订单列表与订单详情的“去支付/继续支付”入口均改跳该页，移除原先直接余额支付的旧流程。`pages.json` 注册新页面。括号、UVue 样式约束、`pages.json` 解析和 `git diff --check` 通过；Android 真机待验证：余额支付、微信支付调起与回调、支付结果页、失败原因展示、订单状态刷新。


订单支付“卡在支付中”修复：后端支付接口切 Mock 后，真实调用方反馈按钮一直停留在“支付中”。排查为支付响应解析链路缺少保护：Mock/异常返回结构若导致解析异常，Promise 链中断后页面永远收不到结果。修复：`services/orders-api.uts` 支付响应解析整体加异常保护，解析失败返回明确失败结果；`payment_action`/`client_payload` 兼容 `payment.action`/`payment.payload` 等 Mock 字段位置差异，并输出原始响应日志便于联调。`pages/order/pay.uvue` 增加 20 秒支付看门狗（接口无响应/中断时恢复按钮、提示“请在订单中查看支付状态”并刷新订单），微信原生支付调用加异常保护（Mock 参数无法调起时进入支付失败页并带原因，不再卡死）。括号、`git diff --check` 通过；Android 真机待验证 Mock 支付成功/失败/取消三条路径。


消息详情页工具栏图标替换：按用户素材新增 `static/chat/icon-chat-image.png`（相册）、`icon-chat-camera.png`（拍照）、`icon-chat-microphone.png`（语音）、`icon-chat-location.png`（位置），替换消息详情页底部工具栏从左往右四个文字/旧图标（`▧`、`◫`、`♩` 和旧位置图标），统一 48rpx 居中展示。素材哈希核对、模板/样式括号、UVue 样式约束和 `git diff --check` 通过，Android 真机视觉效果待验证。


聊天消息模块第一阶段真实 API 对接：按后端 OpenAPI（`/api/v1/schema/`）完成消息模块。新增 `services/chat-api.uts`（会话列表 `GET /conversations/`、订单会话 `GET /orders/{order_no}/conversation/`、历史消息 `GET /conversations/{id}/messages/` 支持 before/after_sequence 分页补偿、发送消息 `POST /conversations/{id}/messages/` 带 client_message_id 幂等、标记已读 `POST /conversations/{id}/read/`、聊天图片上传 `POST /media/uploads/` purpose=CHAT_IMAGE、WS 凭证 `POST /messaging/ws-ticket/`）。新增 `services/chat-socket.uts` 作为 WebSocket 唯一封装模块：一次性 ticket 换 `wss://…/ws/messages/?ticket=`、长连接管理、25 秒心跳、断线指数退避自动重连（最多 5 次）、监听器订阅/退订、消息帧通用 JSON 解析（兼容 type/event/action 与 data.message 包装）并分发 ChatSocketEvent。`types/models.uts` 追加聊天类型（ChatConversation/ChatMessageItem 及结果类型，纯增量）。`services/service-container.uts` 增加聊天取数单入口，test-/mock- 测试账号走 mock-chat，真实账号走 API。消息页改为真实会话列表（对方昵称/头像/最后消息/时间/未读/订单状态），消息详情页改为真实订单会话（订单卡、历史分页、文本发送、选图上传 CHAT_IMAGE 后发 IMAGE 消息、已读上报、撤回消息提示、WS 实时接收与断线补偿）；用户订单详情“联系服务者/联系用户”和服务者订单详情“联系用户”均进入订单会话。括号、导出引用交叉检查、UVue 样式约束和 `git diff --check` 通过；Android 真机待验证：会话列表、历史分页、文本/图片发送、已读、WS 实时与重连；WS 帧结构与心跳格式待后端确认后精确适配。


聊天 WebSocket 协议精确适配：按后端确认的帧格式（顶层 `event` + 平铺字段，无 data 包装）调整 `services/chat-socket.uts`：`message.created` 直接按顶层消息字段解析并分发，`message.ack`（HTTP 发送流程不涉及）忽略，`read.updated` 正常分发；删除原先无效的 `{"type":"ping"}` 心跳（后端会回 event=error），改为后端建议的 `{"action":"ping"}` 保活帧（25 秒一次，pong 上线前的 error 响应同样视为连接存活），并增加 90 秒无任何帧即断开重连的看门狗，对抗代理/网络空闲断链；HTTP 发送 + WS 广播按 `client_message_id`/`message_no` 去重逻辑保持不变。括号、`git diff --check` 通过；Android 真机待验证 WS 实时收发、断线重连与补偿，另待后端确认连接后是否需要 `subscribe` 指令。


聊天 WebSocket 订阅机制实现：后端确认连接后默认无订阅，必须先发 `{"action":"subscribe","conversation_id":...}` 才会收到 `message.created` 广播。`services/chat-socket.uts` 增加订阅管理：`connection.ready` 后统一补发订阅、`subscription.confirmed` 事件分发、订阅列表在断线重连后自动恢复、支持移除本地订阅记录；消息详情页按后端推荐时序调整为“先 subscribe 再拉历史消息”，订阅确认后按 latest_sequence 用 after_sequence 补齐订阅与拉取之间的消息，并保持 client_message_id/message_no 去重；`service-container` 暴露订阅接口（测试账号 Mock 不连 WS）。括号、导出引用交叉检查和 `git diff --check` 通过；Android 真机待验证：订阅确认、实时收发、重连后恢复订阅与漏消息补偿。


聊天实时能力升级为全应用级：1) `App.uvue` 在应用启动/回到前台时（已登录）建立聊天 WebSocket，整个 App 运行期间保持实时连接，退出登录时断开；2) 消息列表页订阅全部会话广播，新消息到达时本地更新会话预览、未读数并置顶（未知会话/已读更新/重连后按服务端数据刷新），不再需要手动刷新；3) 聊天区域新增自动滚到最新消息（scroll-view scroll-into-view + 动画），首次加载和收发消息后自动定位到底部最新一条，不再被底部输入栏遮挡需手动滑动；4) 历史消息支持“查看更早消息”显式加载且加载更早时保持当前浏览位置。括号、UVue 样式约束和 `git diff --check` 通过；Android 真机待验证：全局实时（列表未读/预览即时更新）、自动滚底、加载更早不跳动。


消息提醒体验升级（前台）：1) TabBar 消息角标：新增 `services/message-notifier.uts`，汇总会话未读数调用 `uni.setTabBarBadge`（消息 Tab 索引 3），超过 99 显示 `99+`，无未读自动移除；应用启动/回前台、消息列表显示、会话已读和新消息事件都会刷新。2) 新消息提示音：内置 `uni.createInnerAudioContext` 播放占位提示音 `static/audio/message-tone.wav`（两声轻快叮，正式音效待 UI 提供后替换）。3) 全局顶部横幅：基于 uni-app x dialogPage 新增 `pages/notify/banner`（slide-in-top 入场），任何页面收到非本人新消息都会弹出对方头像/昵称/消息摘要，点击横幅进入对应会话（有无订单均支持）、上滑关闭、点空白处关闭、4.5 秒自动收起，同一会话连发只展示最新一条；正在浏览该会话时不弹不响。4) 消息提醒模块挂在 WebSocket 事件上全局生效，会话摘要（对方昵称/头像/订单号）由消息列表和会话页缓存供横幅展示。`pages.json` 注册横幅页，文本截断样式按官方写法（white-space+text-overflow）。括号、样式约束、导出引用交叉检查、`pages.json` 解析和 `git diff --check` 通过；Android 真机待验证：角标数量/99+/清除、提示音播放、横幅出现/点击跳转/上滑关闭/自动消失、当前会话不弹窗；uni-app x dialogPage 与 InnerAudioContext 在当前 HBuilderX/基座下的实际表现待真机确认。UniPush 后台推送按用户要求暂缓。


私聊入口与搜索模块真实 API 对接：1) 按后端推荐流程新增 `GET /messaging/conversations/providers/{provider_public_id}/`（`services/chat-api.uts` 的 `getProviderChatConversation`，自动查找/恢复用户与服务者的共享会话，无订单也可用）；首页服务卡片“私信”和搜索结果服务者卡片“私信/聊一聊”均改为：未登录先登录引导 → 获取共享会话 → 携带 conversationId/orderNo/对方昵称头像进入聊天页（无订单会话自动隐藏订单卡）。2) 搜索模块接真实接口：新增 `services/search-api.uts`，对接 `GET /search/`（综合：服务者/动态/资讯分组预览+总数）、`/search/providers/`、`/search/moments/`、`/search/news/`、`/search/trending/`（大家都在搜）；搜索结果页改为真实数据（服务者/动态/资讯卡片映射、真实结果总数），搜索页热搜词接口化；“服务”分类后端暂无搜索接口，显示“暂未开放”空态。`service-container` 增加搜索/私聊取数单入口，测试账号仍走 Mock。括号、导出引用交叉检查、UVue 样式约束和 `git diff --check` 通过；Android 真机待验证：各搜索分类结果、热搜词、首页/搜索页私信进共享会话、无订单会话展示、登录引导；搜索分页加载更多与筛选面板后续完善。


Android 崩溃排查（Vapor onComplete NPE）：真机崩溃日志 `unpackage/logs/android/20261111_180723_294_biz.jianmianliao_crash.log` 显示 `java.lang.NullPointerException ... io.dcloud.uniappxv.da.onComplete()`，与已知问题“偶发闪退 ConcurrentModificationException（同为 Vapor 渲染器 onComplete）”同属框架渲染完成回调家族；日志仅有框架栈无 JS 栈，无法直接定位页面代码。按防御规范处理：聊天详情页全部异步回调（历史/补偿/订单/会话/发文本/发图片/WS 事件）增加“页面已销毁”守卫，页面 onUnload 后不再更新 UI，消除异步回调与页面销毁之间的渲染竞态这一最常见诱因。括号、`git diff --check` 通过；Android 真机待复验崩溃是否复现，若仍复现需用户提供复现路径与新日志（届时考虑关闭聊天区滚动动画等缓解并向 DCloud 反馈框架缺陷）。


401 静默刷新 Token：按用户要求调整登录失效处理——401 不再直接提示登录，而是先用 `POST /auth/refresh/`（refresh_token）静默换取新令牌对并自动重试原请求一次；并发 401 走单飞刷新（只请求一次，其余等待同一结果）；只有 refresh_token 不存在/已失效/刷新失败时才清空会话并引导登录。`state/session-state.uts` 新增 `updateTokens`（仅更新令牌字段并持久化，不动身份与业务状态），`services/api-client.uts` 的 request/requestUpload 全部支持“刷新后重试一次”，公开浏览接口刷新失败仍回落游客模式；`auth-api.refreshLogin` 的刷新请求不再触发全局登录跳转。另按崩溃复现路径（点首页卡片进服务者资料页闪退）为 `pages/provider/detail.uvue` 的 5 处异步回调补“页面已销毁”守卫，与聊天页同规格防御。括号、导出引用交叉检查和 `git diff --check` 通过；Android 真机待验证：access token 过期后请求自动续期不弹登录、refresh token 过期才提示登录、并发请求不重复刷新、服务者资料页闪退是否复现。


搜索页优化：1) 搜索历史去 Mock，改为本地保存用户真实搜索记录（`faceto.search.history` 本地存储，最新在前、去重、最多 10 条，清空历史同步删除本地记录）；2) “大家都在搜”去 Mock：只使用 `/search/trending/` 真实接口，接口失败或无数据时整块隐藏不再展示默认词；3) 修复综合搜索 `preview_limit` 参数错误：后端限定 1-5，综合搜索分组预览固定按 5 传（原按列表 limit=20 传导致报错）。括号、UVue 样式约束和 `git diff --check` 通过；Android 真机待验证：历史记录增删持久化、热搜无数据隐藏、综合搜索不再报参数错误。


搜索结果页消息入口优化：右上角图标替换为首页同款 `/static/ui/icon-message.png`，点击进入消息 Tab 页（修正为 `uni.switchTab`，消息页是 TabBar 页面，原 `navigateTo` 无法跳转；首页消息入口和全局消息横幅的兜底跳转一并统一）；图标右上角增加未读红点，仅当会话未读总数大于 0 时显示，进入页面和返回时刷新，未登录不显示。模板/样式括号、UVue 样式约束和 `git diff --check` 通过；Android 真机待验证：图标显示、点击进消息页、红点有无未读的切换。


首页与个人中心缓存优先体验优化：新增 `services/cache-store.uts` 业务展示数据本地缓存（只存公开内容/本人资料派生数据，不含令牌；退出登录自动清空）。首页：进入先渲染上次缓存（类目+卡片流），后台请求接口后覆盖并更新缓存，无缓存才显示加载/空态，接口失败保留缓存并提示“网络不佳，已展示缓存内容”；缓存封面图为临时签名链接，失效时 `@error` 自动清空该链接走占位图兜底。个人中心：修复“加载中误显示登录引导”（登录引导只在真正未登录时显示，已登录立即用缓存/会话信息渲染资料卡），资料与数量两个接口由串行改并行、谁先返回谁先刷新，成功后写缓存。括号、导出引用交叉检查、UVue 样式约束和 `git diff --check` 通过；Android 真机待验证：冷启动秒开缓存内容、接口慢时不闪登录引导、断网保留缓存、退出登录缓存清空。


分享海报页开发（按 Figma）：个人中心“服务与设置”新增“分享海报”入口，新增 `/pages/share/poster` 页面——包含标题区（我的破冰邀请）、海报卡（品牌行、双行主视觉文案、封面图占位 `/static/content/city.png`、用户信息卡：昵称/年龄城市/签名/兴趣标签/主页码占位、卡片底部提示）、底部标语、珊瑚色“保存海报”按钮。按用户要求，微信好友/朋友圈/复制链接区域做成底部弹窗，点击“保存海报”弹出：复制链接已实现（剪贴板+提示），微信好友/朋友圈为占位提示（待微信分享 SDK）；封面、二维码、文案字段均为占位，字段接口清单已输出给用户转后端。`pages.json` 注册、路由常量 `SHARE_POSTER_ROUTE`。括号、UVue 样式约束和 `git diff --check` 通过；Android 真机待验证页面视觉、弹窗交互、复制链接；海报图片导出保存到相册（画布绘制）待字段接口确认后接入。


分享海报接口对接准备 + 保存到相册真实导出：1) 重新拉取 OpenAPI（已包含后端新增的 `/messaging/unread-summary/`、`/profile-options/interest-tags/`）但**未找到分享海报接口**（全文无海报/破冰/slogan/qr/profile_url 相关字段），另直接探测 `/me/share-poster/` 等 9 个常见路径均为 404——接口路径待后端确认；客户端已按字段清单完成对接层 `services/share-api.uts`（路径常量 `SHARE_POSTER_PATH`，确认后改一行即接通），页面字段映射完成、缺省回落设计稿占位。2) 新增“保存海报到相册”：使用 uni-app x 官方 `UniElement.takeSnapshot` 对海报卡片**真实渲染结果**（文字/封面/标签/主页码所见即所得）截图导出 PNG，再 `uni.saveImageToPhotosAlbum` 存相册；分享弹窗顶部新增保存按钮，含生成中/成功/失败（含权限）提示。括号、UVue 样式约束和 `git diff --check` 通过；Android 真机待验证：海报截图完整性、保存相册及权限授权；接口路径确认后联调数据替换。


分享海报接口路径确认并接通：后端接口为 `GET /api/v1/users/me/share-poster/`（无尾斜杠 301，带斜杠鉴权 401 确认路由存在，此前 404 系尚未部署）。响应 `ProfileSharePosterResponse` 与前端字段清单完全一致（brand/slogan/cover MediaAssetSummary/nickname/age/city/signature/interest_tags/profile_url/qr_image_url/card_footer/bottom_slogan/share.link_url,title,description），`services/share-api.uts` 路径常量已修正，字段映射无需调整即接通；页面缺省回落逻辑保留。注意：后端注明 `qr_image_url` 当前为空、建议前端按 `profile_url` 生成二维码——待用户决定由后端出二维码图或前端引入二维码库（新增依赖需批准）；为空时页面显示“主页码示意”占位，有值时自动展示并进入保存截图。`git diff --check` 通过；Android 真机待验证接口真实数据展示与保存到相册。


方案 A 邀请归因落地实现：1) 新增 H5 邀请落地页 `h5/invite/index.html`（自包含单文件，App 珊瑚粉主题）：邀请卡（邀请码展示）、破冰权益点、手机号验证码注册/登录（`/auth/sms-code/` + `/auth/login/`，携带 `referral_context` 完成邀请绑定）、匿名访问上报（`/referrals/visits/`，本地生成 visitor_id）、按机型自动跳转下载（iOS→App Store、Android 按华为/荣耀/小米/OPPO/vivo/魅族匹配应用市场，链接为顶部配置区待填）、“打开 App”深链按钮（`faceto://invite`，待 URL Scheme 配置）、协议链接。2) App 侧归因链路：新增 `services/referral-context.uts`（启动参数捕获/暂存/清理、匿名 visitor_id）与 `services/referral-api.uts`（访问上报）；`App.uvue` onLaunch/onAppShow 捕获深链参数并上报访问；手机号登录、微信登录、绑定手机号三个请求自动携带 `referral_context`（登录成功后清理），Apple 登录接口接入时同样机制。注意：uni-app x manifest 文档未见 URL Scheme 配置说明，本轮未盲改 manifest，深链唤起待 scheme 配置方式确认后补。括号、`git diff --check` 通过；待验证：H5 注册绑定（需后端放行跨域/同域部署）、App 登录请求归因字段、下载跳转链接（待各市场 URL）。


分享赚钱/邀请奖励页开发：新增 `/pages/referral/rewards`（个人中心“服务与设置”新增“分享赚钱”入口）：顶部珊瑚渐变卡（邀请码 + 复制）、数据总览（已邀请注册/产生订单/有效订单金额，`GET /referrals/me/`）、操作区（分享海报跳 `/pages/share/poster`、复制邀请链接——无缓存链接时调 `POST /referrals/me/share-links/` 按 SYSTEM 渠道生成后复制）、奖励明细分页列表（`GET /referrals/me/rewards/`，金额/状态/时间/订单号，加载更多、空态）。`services/referral-api.uts` 增加总览/奖励明细/生成分享链接三个接口，`service-container` 暴露单入口。另确认分享海报二维码已接通：`GET /users/me/share-poster/` 的 `qr_image_url` 有值即在海报页展示并进入保存截图（每次进页重新拉取以刷新短期地址）。括号、导出引用交叉检查、UVue 样式约束和 `git diff --check` 通过；Android 真机待验证：总览数据、奖励明细分页、复制邀请码/链接、海报二维码展示与保存。


编译错误修复：1) `services/referral-api.uts` 因分段追加产生重复导入（`requestPost` 声明两次）导致 `[plugin:uts] Identifier "requestPost" has already been declared`，已合并为单组导入（并补齐 businessMessage 等引用）；全项目扫描确认无其它重复导入标识符。2) `pages/referral/rewards.uvue` 渐变使用 `135deg` 触发 uni-app x 样式编译警告，改为项目统一合法写法 `background-image: linear-gradient(to bottom right, ...)`。括号、导入去重检查和 `git diff --check` 通过；Android 真机待验证分享赚钱页。


服务者入驻与实名认证增加身份证正反面：按用户素材新增 `static/verification/` 四个图标（身份证人像面/国徽面上传占位图、姓名 icon、身份证号码 icon）。1) 服务者入驻页：新增“身份证照片”上传区（人像面/国徽面两个卡片，已选显示预览、未选用素材图标占位），真实姓名/身份证信息标签加对应 icon；申请草稿类型增加 `idCardFrontPath/idCardBackPath`，提交与被拒重提（PATCH）均上传并携带 `id_card_front_media_id`/`id_card_back_media_id`，新提交校验两张照片必填。2) 实名认证页：姓名/身份证号码输入框文字图标（♙/▣）替换为素材 icon，新增同样的身份证正反面上传区，提交校验两图必填并传入认证函数（现为 Mock，接口待后端注册）。⚠️ 重要：绕过缓存重新拉取的 OpenAPI 中**仍无身份证照片字段与上传用途枚举**（与昨日字节级一致），当前按 `ID_CARD_FRONT`/`ID_CARD_BACK` 用途 + 上述字段名对接，常量集中在 `services/provider-api.uts` 顶部，后端命名不同改两行即通，需后端确认字段名/枚举或把接口注册进文档。括号、导入引用交叉检查、UVue 样式约束和 `git diff --check` 通过；Android 真机待验证：两页上传交互/图标视觉/提交校验；字段命名确认后联调上传。


身份证字段按后端真实定义对齐：后端重启服务后文档已刷新（157 个接口），确认上传用途枚举为 `IDENTITY_CARD_FRONT`/`IDENTITY_CARD_BACK`（与预设的 ID_CARD_* 不同），已改 `services/provider-api.uts` 两行常量；申请提交/PATCH 字段 `id_card_front_media_id`/`id_card_back_media_id` 与预设一致无需改动。另发现并接入实名认证真实接口：新增 `services/identity-api.uts` 对接 `GET /identity/real-name/me/`（脱敏状态/拒绝原因/版本号）与 `POST /identity/real-name/submit/`（姓名+身份证号+正反面媒体 ID+expected_version，人工审核）；实名认证页改为真实接口（进入同步审核状态、拒绝原因展示、提交走上传照片+提交、版本号自动处理），测试账号仍走 Mock。括号、导入引用交叉检查和 `git diff --check` 通过；Android 真机待验证：服务者入驻身份证上传提交、实名认证状态同步/提交/拒绝重提。


实名认证提交拦截修复：真机反馈填写完整仍被提示补全信息。定位为提交入口的校验条件误写 `!canSubmit.value`——`canSubmit` 是函数不是 ref，`.value` 恒为 undefined，导致无论是否填完都走提示分支直接返回（该写法为历史遗留问题，本轮接入真实接口时被保留）；已改为 `!canSubmit()`，模板中的 `canSubmit()` 调用本就正确。全项目扫描确认无其它“函数名误用 .value”同类问题。括号、`git diff --check` 通过；Android 真机待复验完整填写后可正常提交。


个人中心身份与申请状态判断修复：真机反馈“仅初始选择了服务者身份、未提交申请”的账号出现两个问题——不显示“成为服务者”卡片、身份标签直接显示“服务者身份”。后端 `provider-applications/me` 对该状态返回 `NOT_SUBMITTED`（已正确归一化为 none）。修复 `pages/profile/profile.uvue`：1) 身份标签改为按**申请审核状态**判断：审核通过=服务者身份、审核中=申请审核中、其它=普通用户/未选择身份（落实“身份选择不等于服务者权限”规则）；2) “成为服务者”卡片展示条件去掉初始身份限制，只要申请状态为 none（未提交）即展示；3) 补充 cancelled 状态的标签/提示/按钮文案（已取消/申请已取消可重新提交/重新提交申请）。括号、`git diff --check` 通过；Android 真机待验证：未提交申请显示“成为服务者”卡片、身份标签为普通用户、提交后按状态切换。


服务者入驻新增紧急联系人：按后端给定字段 `emergency_contact_name`/`emergency_contact_phone` 在入驻申请页新增“紧急联系人姓名（姓名 icon）+ 紧急联系人手机号”输入区（手机号 11 位数字输入），申请草稿类型增加两个字段；提交与被拒重提（PATCH）请求体均携带这两个字段，前端校验姓名 ≥2 字、手机号为 11 位 1 开头数字，不通过提示“请填写正确的紧急联系人姓名和手机号”。注意：当前 OpenAPI 尚未注册这两个字段（拉取仍为 0 处），字段名以用户提供的 JSON 为准，请后端注册文档便于核对必填/回显规则。括号、断言化文本替换检查和 `git diff --check` 通过；Android 真机待验证：输入与校验、提交携带字段（后端联调确认）。


选图后预览被清空问题修复（同模式三页）：真机反馈编辑资料选择头像后一会儿变白。定位为系统选图会触发页面 onShow，而页面在 onShow 中重新拉取资料并用接口回包**覆盖本地状态**（头像被旧值/空值冲掉，avatarChanged 也被重置）。修复：1) `pages/profile/edit.uvue`、`pages/provider/apply.uvue`、`pages/provider/profile.uvue` 三页资料加载改为**仅首次进入执行**（onShow 保留登录检查与选项刷新），选图返回不再触发回包覆盖；2) 回包覆盖增加“本地选图保护”：本地临时路径（非 http 开头）的头像/照片不被接口地址覆盖（用户已选头像时也不重置 avatarChanged）；3) 全项目扫描 chooseImage+onShow 重载同模式页面，`pages/verification/id-verify.uvue` 的 onShow 仅更新审核状态不碰表单/图片，无需修改。括号、`git diff --check` 通过；Android 真机待复验：编辑资料/服务者入驻/服务者资料选图后不再变白，保存后正常上传。


服务者工作台/数据看板真实接口联调：1) 新增 `services/provider-dashboard-api.uts` 对接 `GET /provider-dashboard/?range=7d|30d`，解析今日概览（income_display/created_order_count/pending_items 三项待处理）、周期概览（浏览量/访客数/创建/完成订单/转化率万分比/收入/tracking_available）、较上期变化、收入趋势（按日，柱级按收入归一 1-7）、转化漏斗（按最大值归一）、经营建议；`tracking_available=false` 时浏览量/访客数/转化率展示 `--` 不伪造数据。2) 工作台首页（今日收入、今日订单、待处理事项新订单/待确认/待评价、数据概览）与数据看板页（概览指标+较上期、收入趋势合计、转化漏斗、经营建议，7d/30d 切换真实重载）改为真实数据，测试账号走 Mock。3) 匿名访客标识复用 `getOrCreateVisitorId()`，服务者主页 `GET /providers/{id}/` 与服务详情 `GET /services/{id}/` 请求携带 `X-Visitor-ID` 头（api-client 请求层支持自定义访客头），用于浏览/访客统计。括号、导入引用交叉检查、UVue 样式约束和 `git diff --check` 通过；Android 真机待验证：工作台今日/待处理/概览数据、看板 7d/30d 切换与趋势漏斗、浏览统计随访客上报增长（需后端联调核对）。


客服帮助模块真实接口联调：新增 `services/support-api.uts` 对接 FAQ 与工单接口——`GET /support/faqs/`（常见问题，过滤未启用项）、`GET/POST /support/tickets/`（我的工单/创建工单：分类 ORDER/REFUND/ACCOUNT/CONTENT/FEEDBACK/OTHER、主题、描述、优先级 LOW/NORMAL/HIGH/URGENT、关联订单号选填）、`GET /support/tickets/{ticket_no}/`（详情）、`GET/POST .../messages/`（工单消息，client_message_id 幂等）。页面：客服帮助页改为真实 FAQ（分类筛选+搜索+展开问答，显式数组重建遵守数组 computed 禁令），「在线客服」进入我的工单列表、「意见反馈」进入工单提交（分类预选 FEEDBACK）；新增 `/pages/support/tickets`（工单列表+状态/分类标签+新建入口）、`/pages/support/ticket-create`（分类/优先级 chips、主题、描述、关联订单、登录引导、防重复提交）、`/pages/support/ticket-detail`（工单信息+处理结论+消息气泡流+发送框，已解决/已关闭工单禁止续发，client_message_id 幂等）。测试账号工单走友好占位（列表为空/暂不支持提交）。修复自查发现的后代选择器（改为独立状态类）与未验证 lines 属性。括号、UVue 样式约束（无后代/兄弟选择器、display 限制）、导入引用交叉检查、`pages.json` 解析和 `git diff --check` 通过；Android 真机待验证：FAQ 搜索/筛选/展开、工单创建与列表、工单消息收发、关闭工单禁发。


FAQ 列表为空修复：后端 `GET /support/faqs/` 的 `data` 直接是 FAQ 数组（非 `{items:[...]}` 包装），而解析处误用响应外壳对象遍历（无 length）导致列表恒为空。已改为 `payload()` 取 data 并兼容两种结构；另外实际响应未返回 `is_active` 字段，过滤逻辑改为“未返回视为启用”。括号、`git diff --check` 通过；Android 真机待复验 FAQ 列表显示与搜索/筛选。


FAQ 分类中文映射：分类筛选条按分类码映射中文展示（ACCOUNT 账号问题、ORDER 订单问题、SAFETY 安全问题、PAYMENT 支付问题、REFUND 退款问题、CONTENT 内容问题、FEEDBACK 意见反馈、其它 其他问题），不再显示 category 原始值；筛选仍按分类码匹配，未知分类归入“其他问题”。括号、`git diff --check` 通过；Android 真机待复验筛选条显示与筛选。


确认订单开放支付宝支付：按后端 `PaymentMethodEnum`（BALANCE/WECHAT_APP/ALIPAY_APP）在确认订单页与未支付继续支付页新增“支付宝支付”选项（icon-alipay 图标、radio 选中态、末项样式），提交时 `payment_method` 传 `ALIPAY_APP`；原生调起按支付方式选择 SDK（WECHAT_APP→wxpay、ALIPAY_APP→alipay），`payment_action=NATIVE_PAY` 时调起对应客户端支付，成功/失败文案随支付方式动态显示，失败原因照常进支付结果页。括号、`git diff --check` 通过；Android 真机待验证：支付宝选项展示与选中、下单支付传参 ALIPAY_APP、支付宝 SDK 调起/取消/成功回调、支付结果页文案（需真机装支付宝且后端联调）。


全局加载/等待体验优化（按用户确认顺序 1-8 执行）：1) 支付反馈：确认订单页/继续支付页点击支付后全程 showLoading 分阶段文案（正在创建订单→正在发起支付→拉起原生支付前收起遮罩），按钮变“处理中...”禁用，失败/取消原因进支付结果页。2) 新增通用骨架组件 `components/skeleton-block.uvue`（呼吸动画经 `services/skeleton-pulse.uts` 模块级单定时器共享）+ `components/app-image.uvue`（加载渐显 + 失败兜底占位图）；服务详情（新增加载标记）与服务者资料详情首屏骨架化。3) 骨架铺开：首页卡片流、订单列表、搜索结果、消息列表（仅无缓存/无数据时显示，避免遮挡缓存内容）。4) 图片兜底：服务详情图集/评价头像、服务者头像、订单头像、消息列表头像切换 app-image。5) 失败重试：服务详情（抽取 loadServiceData + 错误面板重试）、服务者资料详情（错误面板加重试）。6) Mock 遗留清理：删除“开发 Mock”字样（设置缓存提示、入驻隐私说明），6 处“客服能力/帮助将在后续阶段接入”统一改为跳转真实客服帮助页（订单确认/继续支付/订单列表/消息页/支付结果/钱包）。7-8 按钮规范与列表收尾部分完成（订单页此前已统一，px→rpx 与下拉刷新待后续批次）。括号、组件引用、`git diff --check` 通过；Android 真机待全面验收。


服务者/服务详情评价与 Mock 清理：1) 服务者资料详情移除“用户评价”整块（模板已删，遗留样式为无引用死代码不影响运行）；2) 服务详情彻底去 Mock——初始数据改为空结构（原 `getServiceDetail('service-billiards-001')` Mock 初始值是“进来先见旧 Mock 再跳真实数据”的根源），无服务标识时显示错误面板而非 Mock 兜底，并移除 mock-detail 导入；3) 服务详情“用户评价”卡片改为有评价才显示（`v-if="service.reviews.length > 0"`），未加载/无评价时整块不出现。括号、断言化替换检查和 `git diff --check` 通过；Android 真机待验证：服务详情不再闪旧 Mock、评价区有数据才显示、服务者详情无评价区。


原生支付 orderInfo 类型崩溃修复：真机从待支付订单继续支付时报 `ClassCastException: UTSJSONObject cannot be cast to java.lang.String`（DCloudUniPayment.createUTSRequestPaymentOptions），随后进入支付结果页提示“支付宝支付参数无效”。定位为 `uni.requestPayment` 的 `orderInfo` 必须是字符串，而支付响应 `payment.client_payload` 反序列化后是对象（UTSJSONObject），直接透传触发原生类型转换崩溃，被 try/catch 兜底成“参数无效”。修复：确认订单页与继续支付页统一增加 `normalizeOrderInfo()`——字符串原样使用、对象用 `JSON.stringify` 序列化后传入（微信/支付宝同修复，二者共用该链路）。括号、`git diff --check` 通过；Android 真机待复验：待支付订单继续支付可正常拉起支付宝/微信，mock NATIVE_PAY 载荷与真实载荷均验证。


公司简介模块开发（公司简介+营业执照合并展示）：按后端确认的公开接口 `GET /api/v1/company-profile/` 新增 `services/company-api.uts`（company_name/introduction/business_license_media→展示地址，路径常量可一处修改），`service-container` 暴露 `getCompanyProfileData`（测试账号 Mock 样例）。新增 `/pages/about/company` 公司简介页：品牌卡（Logo+公司全称+标语）、公司简介正文、**营业执照合并为同页小节展示**（有图显示图片、无图显示“信息完善中”），带加载/失败重试/空态。关于我们页“公司简介”入口跳转该页，**删除独立“营业执照”入口**。括号、`pages.json` 解析、导出引用交叉检查、`git diff --check` 通过；Android 真机待验证：公司简介页数据展示、营业执照图片、关于页入口调整。


个人中心入口调整：按用户要求暂时隐藏“安全中心”和“我的动态”两个入口（仅从展示列表移除，跳转处理逻辑保留，后续恢复只需加回列表项）。当前“服务与设置”为：实名认证、我的评价、分享海报、分享赚钱、客服帮助、关于我们。`git diff --check` 通过；Android 真机待验证入口隐藏。


账号注销全流程开发：1) 设置页隐藏“隐私设置/通用设置/通知设置”三个分组（showAdvancedSettings 开关保留可恢复），“账号与安全”新增“账号注销”入口。2) 新增四页流程：`/pages/account/deletion-notice`（01 注销须知：三项影响说明、须知勾选、检查注销条件、暂不注销）、`/pages/account/deletion-check`（02 条件检查：四项订单/钱包/服务/账号安全清单，未通过显示处理按钮并跳对应页面，通过显示已通过；未满足显示红色警示+处理后重新检查，满足后可进入身份验证；联系客服入口）、`/pages/account/deletion-verify`（03 验证身份：绑定手机号掩码、6 格验证码输入、48 秒倒计时重发、收不到验证码指引、原手机号停用联系客服；验证并继续弹出最终确认弹窗——含“此操作不是退出登录”提示与暂不注销/确认注销，确认后调注销接口、清理本地登录态进入完成页）、`/pages/account/deletion-done`（注销完成：致谢文案、脱敏账号卡、游客浏览/返回首页）。3) 新增 `services/account-api.uts`（条件检查/注销验证码/确认注销，路径常量集中）+ container 单入口（测试账号 Mock 演示数据）。4) 输出后端配合文档 `docs/账号注销-后端接口需求.md`（三接口定义、返回示例、业务规则）。括号、数组 computed 禁令、后代选择器、导入引用交叉检查、`pages.json` 解析和 `git diff --check` 通过；Android 真机待验证完整流程（接口未上线前用测试账号验证 UI 流转）。


枚举中文展示全面接入后端文本字段：按后端更新的 `*_text/展示对象` 替换前端本地枚举翻译——1) 服务者资料详情：每个服务的标签改用 `tags[].name` 中文展示名（缺失时回退 tag_codes/本地映射），服务类目优先 `category.name`，主题/副标题类目同改；2) 钱包资金流水：交易类型优先 `transaction_type_text`（含标题回退链），不再显示枚举值；3) 收益/提现相关：收款方式 `method_type_text`、绑定模式 `binding_mode_text`、核验状态 `verification_status_text`、流水 `transaction_type_text`/`status_text`、提现 `status_text`、账户类型 `account_type_text` 均优先后端中文字段，字段缺失时回退原有本地映射（兼容旧数据）。`git diff --check` 通过；Android 真机待验证：服务者详情服务标签、钱包流水、收益/提现列表均为中文展示。


登录页样式编译警告修复：`align-items: baseline` 不在 uni-app x 支持值内（仅 center/flex-start/flex-end/stretch），品牌行“FaceTo 见面聊”改为 `flex-end`（底部对齐，视觉近似基线对齐）。全项目扫描 align-items 取值仅此一处违规，已清零。`git diff --check` 通过；Android 真机待复验品牌行显示。


WebSocket 连接与登录态体验优化：1) 未登录不建立 WS 连接——`connectChatSocket` 增加登录态守卫，游客浏览首页等内容不连 WS、不触发登录引导；2) WS 凭证换取（`/messaging/ws-ticket/`）与会话列表（角标后台刷新）改为**静默 401**（`redirectOnUnauthorized=false`），不再出现“登录过期”提示打断浏览——此前未登录/过期时 WS 凭证 401 会走全局登录跳转，是首页被弹走、反复提示登录过期的根源；3) 登录失效后的重连策略：断线时若已无登录态**暂停重连**（不再空转 5 次），直到重新登录/refresh token 续期成功后 `connectChatSocket` 恢复连接并重置重连计数；4) 未登录不刷新消息角标。整体策略：过期先由 api-client 静默用 refresh token 续期，续期成功业务与 WS 无感恢复，续期失败也不打扰浏览、仅在用户主动进入需登录操作时才引导登录。括号、`git diff --check` 通过；Android 真机待验证：全新安装未登录浏览首页无登录提示且服务卡正常、登录过期浏览不被弹登录页、重新登录后 WS 恢复实时。


聊天页定位行为修正（微信式“打开即最新”）：明确需求为打开会话直接停在最新消息、不出现可见的向下滚动动作（非“读到哪停哪”）。修复 `pages/chat/detail.uvue`：1) 打开会话/加载历史改为**无动画瞬时到底**（`scroll-with-animation=false` + 渲染完成后 80ms 定位，消除打开时的跳动/滚动动作）；2) iOS 不滚动修复：`scroll-into-view` 在 iOS 对渲染时序敏感易失效，增加 `scroll-top` 大数值兜底（双保险），新消息才启用平滑动画跟随；3) 新消息到达/发送平滑跟随到底部（微信式）。括号、`git diff --check` 通过；iOS/Android 真机待验证：打开会话直接在底部无滚动动作、iOS 正常定位、新消息平滑跟随。


聊天模块缓存优先（秒开/弱网可看）：新增 `services/chat-cache.uts`——每会话缓存最近 50 条消息（ChatMessageItem JSON，仅展示数据不含凭证）+ 会话摘要列表缓存，带会话索引（最多 20 会话）；退出登录统一清理（session-state logout 调用 clearChatCaches，无循环依赖）。聊天详情：进入先渲染缓存并**无动画瞬时停在最新消息**，随后按缓存最大序号走 `after_sequence` 增量补新（messageNo/clientMessageId 去重），首次无缓存走原有骨架+整页加载；发送/收到/加载历史合并后回写缓存。消息列表：进入先显示缓存会话摘要秒开，接口返回覆盖并回写；图片为临时签名链接由 app-image 占位兜底。括号、导入引用交叉检查、`git diff --check` 通过；Android/iOS 真机待验证：断网看缓存记录、联网增量不重复、冷启动消息列表秒开、退出登录缓存清空。


聊天缓存“仍有加载感”观感修复（有缓存去骨架+首帧到底）：用户真机反馈加缓存后打开消息列表/会话仍像在加载，定位为两处时序问题——1) `pages/messages/messages.uvue` 缓存恢复后仍会进入 loading 态显示骨架，接口返回才结束；改为 `loading.value = conversations.value.length == 0`，**有缓存完全不显示骨架/加载态**，接口刷新为后台静默异步，返回后无感覆盖，骨架只在无缓存冷启动出现。2) `pages/chat/detail.uvue` 缓存虽同步渲染，但滚动到底部靠渲染后延时任务，首帧先停在顶部再跳到底，视觉上像“正在加载/跳动”；改为 `restoreFromCache()` 内同步预置 `scrollTopValue.value = 99999`，首帧渲染即在底部（打开即“本来就在”最新消息），延时 `scrollToBottom(false)` 仅作兜底。数据加载顺序本身已是“缓存同步渲染 → 接口异步增量刷新（after_sequence 去重合并）→ 回写缓存”，无需再改并行度。括号平衡、UVue 样式约束扫描、导入引用交叉检查和 `git diff --check` 通过。Android 真机待复验：二次打开消息列表/会话应完全无加载感与跳动、首帧即最新消息；首次使用（无缓存）出现骨架属预期，第二遍起秒开。


聊天详情新消息“不第一时间更新”修复（缓存增量跳号根因+实时兜底）：用户真机反馈收到新消息时会话页不实时显示、消息列表却有更新。排查定位到**缓存增量刷新的序号跳号缺陷**（随聊天缓存功能引入的回归）：1) 会话页恢复缓存后，订单会话元信息把 `latestSequence` 直接抬到服务端会话最新序号，再执行 `loadAfterLatest(after_sequence=最新)`，导致“服务端已有但本地缓存没有”的新消息被永久跳过——表现正是离开会话期间收到的新消息，重进会话不显示、列表预览却有；2) `loadHistory/loadAfterLatest` 完成后又用响应里的 `latest_sequence` 抬高本地序号，存在同样的跳号窗口。修复原则：**本地 `latestSequence` 只随已加载进本地的消息推进（appendItem/prependItems/restoreFromCache 维护），任何地方不再采用服务端会话最新序号直接抬高**（全项目扫描无其它同模式代码）。同时加固实时链路：a) 订阅与首加载从 `getChatConversationByOrder` 回调中解耦——会话 ID 已知时立即订阅+加载（含订单详情“联系对方”只带 orderNo 的入口，ID 解析后先看缓存再加载），接口慢/失败不再拖延收消息；b) `loadAfterLatest` 加防并发守卫；c) 会话页展示期间增加兜底增量同步（回到页面立即补一次 + 每 12 秒一次，按序号增量、去重合并），WebSocket 广播异常时内容也能快速补齐；d) 广播帧缺 `conversation_id` 无法匹配时记录日志并触发增量补偿。括号平衡、UVue 样式约束扫描、`git diff --check` 通过。Android 真机待验证：离开会话期间收到新消息→重进立即显示；停留在会话内收到新消息立即显示；列表与会话内容一致不重复；从订单详情“联系对方”进入能正常收发与实时更新。


消息列表返回后未读残留/预览不更新修复（本地缓存校正+已读兜底）：用户真机反馈在会话页收到新消息后返回消息列表，该会话未读仍未清、预览也不是最新一条。分析为两层竞态叠加：1) 已读上报（POST /read/）与列表刷新（GET /conversations/）存在竞态，返回列表瞬间列表接口可能返回尚未反映已读的快照；2) 服务端会话列表的 last_message/unread 聚合可能滞后于消息落库，接口回包本身偏旧。修复采用**本地优先校正**：a) `pages/messages/messages.uvue` 新增 `applyLocalConversationState()`——会话页看过的消息都写在聊天缓存里，返回列表时（缓存恢复后、接口回包后各执行一次）按每会话缓存最新一条校正预览文案/时间，缓存已展示序号 ≥ 服务端最新序号时置未读为 0（缓存没有的新消息保留未读，语义正确），显式重建数组（遵守数组 computed 禁令）并回写会话缓存；b) `pages/chat/detail.uvue` onUnload 时追加最后一次已读上报，兜住逐条已读上报的网络竞态，保证服务端未读状态跟上本地已展示内容。括号平衡、UVue 样式约束扫描、导入引用交叉检查和 `git diff --check` 通过。Android 真机待验证：会话页收到新消息→返回列表立即显示最新预览且未读清零；未进过的会话来新消息未读正常保留；冷启动列表与服务端状态一致。


申请提现页可提现余额不显示修复：用户反馈钱包进入申请提现页“可提现余额”为空。定位为模板绑定用了旧字段名——`pages/wallet/withdrawal.uvue` 与 `pages/provider/withdrawal.uvue` 的余额卡片绑定 `summary.withdrawableAmount`，但两页的 `summary` 类型均为 `EarningsAccountData`，实际字段是 `availableAmount`（`withdrawableAmount` 属于旧 Mock 类型 `ProviderEarningsSummary`），模板取值为空字符串故整块不显示。两页统一改为 `{{ summary.availableAmount }}`（同一错误双页同修，全项目已无残留错误引用）；同页“全部提现/超额校验”本就使用 `availableAmount` 无需改。括号平衡、模板绑定字段复核和 `git diff --check` 通过。Android 真机待验证：钱包→申请提现（推广收益）与服务者收益→申请提现两处余额正常显示、全部提现/超额拦截金额正确。


账号注销新增“强制注销”入口（二次确认后执行）：按用户需求把注销条件检查页（`pages/account/deletion-check.uvue`）未满足条件时的「处理后重新检查」按钮改为「强制注销」（返回本页仍会 onShow 自动重新检查，处理类动作跳转不受影响）。交互为两步：点击「强制注销」弹出二次确认弹窗，弹窗明确注销后果（跳过条件检查、余额清空、进行中订单按规则处理、资料/内容删除或匿名化、登录绑定解绑、不可恢复），点击「确认强制注销」才执行；「暂不注销」关闭弹窗。接口层新增 `FORCE_DELETION_PATH`（当前按 `POST /api/v1/account/deletion/force/`、body `{"confirm":true}` 实现，路径集中在 `services/account-api.uts`）+ container 单入口 `forceConfirmAccountDeletionData`（测试账号 Mock）；成功后清理本地登录态并进入注销完成页，失败 toast 后端 message。**后端配合点**：已实测当前 OpenAPI 仅有管理端 `/admin/v1/users/{id}/force-delete/`，用户端候选路径均 404，需后端提供用户自助强制注销接口（约定已写入 `docs/账号注销-后端接口需求.md` 第 4 节）。括号平衡、UVue 样式约束扫描、导入引用交叉检查和 `git diff --check` 通过。Android 真机待验证：按钮与二次确认弹窗交互、确认后注销成功进完成页、取消不执行；接口联调待后端上线用户端强制注销后进行。


iOS 端 Apple 登录接入：登录页「通过 Apple 登录」由占位改为真实流程——1) 仅 iOS 展示入口（Android/其它端隐藏，后端接口亦仅支持 iOS）；2) 调用 uni-app x 内置 OAuth `uni.login({provider:'apple'})`（manifest `app-ios` 的 `uni-oauth.apple` 已配置，无需新增原生插件/依赖）取得 `identity_token`（appleInfo/authResult 双路兜底解析）与可选 `authorization_code`；3) 按 OpenAPI `POST /auth/apple/login/` 提交 `identity_token + nonce + authorization_code + referral_context`（幂等键防重复），复用 `parseLoginResponse`/`syncSessionFromApi` 会话建立与 `requires_phone_binding` 跳绑定手机号页（与微信登录一致），登录后同步服务者定位并恢复原操作。**关键限制**：内置 Apple 登录不支持向 Apple SDK 传入/回传自定义 nonce，identity_token 不含客户端 nonce 声明；客户端生成 nonce 仅随请求提交，需后端把 nonce 校验放宽为可选/审计（或由前端自研 UTS 原生模块支持严格 nonce，需重新打基座，待用户决策）——契约与配合事项已写入 `docs/Apple登录-后端配合与联调说明.md`。括号平衡、UVue 样式约束扫描、导入引用交叉检查和 `git diff --check` 通过。**iOS 真机全部待验证**（需 Apple Developer 开启 Sign in with Apple 能力+描述文件、重新制作 iOS 自定义基座/云打包后测试）；Android 真机待复验入口隐藏不影响既有登录。


账号密码登录与账号安全（登录密码/换绑手机号）模块开发：按后端 2026-11-24 更新的接口完成两块——1) **账号密码登录**：登录页新增“账号密码登录”入口，新页 `/pages/login/password-login`（手机号+密码+协议勾选+显示隐藏+忘记密码入口），登录成功按既有流程处理 requires_phone_binding/身份选择/服务者定位同步与原操作恢复；**生产密码登录接口后端未上线**（OpenAPI 仅有 dev 测试路径 `/api/v1/dev/auth/password-login/`，探测 `/auth/password/login/` 为 404），前端按约定 `POST /auth/password/login/` {phone,password,referral_context}→TokenPairResponse 实现，路径集中在 `services/auth-api.uts` 常量，待后端上线即联调（约定见 `docs/账号密码与账号安全-联调说明.md`）。2) **设置→账号与安全**：新增 `/pages/account/password`（设置/修改登录密码统一页面：按 GET /users/me/security/ 的 has_password 切换“首次设置（新密码+确认+验证码）/修改（当前+新+确认+验证码）”模式，展示绑定手机号/登录方式中文映射/有效会话数，密码强度前端校验 8-64 位含字母数字+常见弱密码拦截，60 秒验证码倒计时，成功提示其他设备重新登录）与 `/pages/account/phone-change`（换绑手机号两步式：按 security 的手机号状态走 DUAL_SMS 双验证码或 PASSWORD_NEW_SMS 密码+新手机验证码，含重新发送、新号已绑定拒绝提示、成功后提示其他设备退出）；设置页“手机号/登录密码”两行已接入跳转。3) 新增 `services/security-api.uts`（7 个路径常量+安全信息/密码/换绑全部接口映射）+ `services/auth-api.uts` 密码登录 + container 单入口（测试账号 Mock 演示数据）+ `types/models.uts` 新增 7 个共享类型（纯新增无破坏）。括号平衡、UVue 样式约束扫描、导入导出交叉检查、pages.json 解析和 `git diff --check` 通过。Android 真机待验证：密码登录入口/登录/忘记密码全链路、设置与修改密码两种模式、换绑手机号两种模式、验证码倒计时与错误提示；密码登录接口联调待后端上线。


支付按钮锁形图标替换与新增页面导航栏风格统一：1) 用户提供“确认支付”按钮锁形图标（32×32 RGBA），存入 `static/ui/icon-pay-lock.png`；`pages/order/confirm.uvue` 确认支付按钮的 `♧` 字符图标（原自行占位符号）替换为该图片图标，`pages/order/pay.uvue` 订单支付页确认支付按钮同步补上同款图标（按钮补 flex-direction: row），两处尺寸 32rpx、与文字间距 14rpx。2) 本批新增的 4 个页面（password-login/password-forgot/account/password/account/phone-change）导航栏对齐 App 标准页面风格：nav-bar 高 128rpx、内边距 0 32rpx、背景 #FFF9F5、返回按钮/占位 76rpx、标题 42rpx/700/#253047，页面背景改用 `$facetof-color-warm-background` 主题令牌并补安全区顶部；内容区横向间距改由各内容块承担（margin 0 32rpx），与钱包/客服帮助等标准页一致。括号平衡、UVue 样式约束扫描和 `git diff --check` 通过。Android 真机待验证：两处确认支付按钮图标显示、4 个新页面导航栏与整体页面风格一致。


服务详情/服务者资料详情图片点击放大预览：两页顶部图片轮播（服务详情 `service.galleryImages`、服务者详情 `provider.galleryImages` 相册）支持点击进入系统大图预览 `uni.previewImage`（已在 UniApp x 类型与官方文档核实支持）——点击当前图打开预览、可左右滑动查看该组全部图片、从点击的那张开始显示；空图片地址过滤并保持点击项与预览索引对应。实现：服务详情轮播项外层加可点击容器（app-image 自定义组件不直接转发点击），服务者详情原生 image 直接绑定点击；两页各加 `previewGallery(index)`（显式数组构建，符合数组 computed 禁令）。括号平衡、UVue 样式约束扫描和 `git diff --check` 通过。Android 真机待验证：两页点击图片放大、左右滑动切换、从点击图片开始预览。


关于我们页“产品介绍”替换为“公司简介”并打通入口：`pages/about/about.uvue` 中部的产品介绍卡片（原“让每一次见面，都多一份安心”产品文案）改为**公司简介卡片**——内容通过 `getCompanyProfileData()`（GET /api/v1/company-profile/）展示后端返回的 `introduction`，加载中/空数据有占位文案；卡片整体可点击，并新增“查看完整简介与营业执照 >”入口行，与下方菜单“公司简介”行一致跳转 `/pages/about/company`（公司简介+营业执照合并页，COMPANY_PROFILE_ROUTE 常量已核对存在）。括号平衡、UVue 样式约束扫描、导入引用交叉检查和 `git diff --check` 通过。Android 真机待验证：关于我们页显示后端公司简介文案、点击卡片/入口行/菜单行均进入公司简介页。


“产品介绍→公司简介”目标位置纠正（用户澄清）：上一条任务误改了“关于我们”页，本次已**完整还原**该页（恢复产品介绍卡片文案，移除临时加载逻辑与样式）；实际需求是**设置页**的“产品介绍”入口——`pages/settings/settings.uvue`“关于我们”分组的“产品介绍”行改为“**公司简介**”，点击从“后续阶段接入”占位提示改为跳转 `COMPANY_PROFILE_ROUTE`（`/pages/about/company` 公司简介+营业执照合并页），图标沿用现有产品图标。括号平衡、导入引用交叉检查和 `git diff --check` 通过。Android 真机待验证：设置页显示“公司简介”行、点击进入公司简介页；关于我们页保持原产品介绍不变。


设置页用户协议/隐私政策入口与“关于我们”页同步：`pages/settings/settings.uvue` 的 `openAbout` 原来对所有项弹“将在后续阶段接入”占位提示，现与 `pages/about/about.uvue` 的 `openInfo` 行为一致——“用户协议”进入 `/pages/agreement/viewer?code=terms`、“隐私政策”进入 `/pages/agreement/viewer?code=privacy`（应用内协议阅读页），其余未知项保留占位提示。括号平衡、路由存在性核对和 `git diff --check` 通过。Android 真机待验证：设置页点击用户协议/隐私政策与关于我们页对应入口打开同一阅读页。


优惠券与会员中心真实接口联调：按 OpenAPI 2026-11-27 新增接口完成两块——1) **优惠券**：新增 `services/coupons-api.uts`（GET /coupons/ 列表按 AVAILABLE/USED/EXPIRED 状态筛选分页、GET /coupons/{coupon_no}/ 详情、POST /coupon-templates/{template_no}/claim/ 领取，幂等重放返回 reused）+ 共享类型 4 个；`pages/coupons/coupons.uvue` 改为真实数据：可用/已使用/已过期 Tab（当前 Tab 显示真实数量）、券卡片展示固定优惠金额（分→元）、门槛（满 x 可用/无门槛）、名称、状态中文、适用范围（scope_type_text+scope_value）、有效期，加载/空态/错误重试齐全；支持活动/分享入口带 `?template_no=` 进入自动领券并提示结果。注意：OpenAPI 无公开“可领券模板列表”接口，领券入口依赖运营发放的 template_no（如需领券中心请后端补模板列表接口）。2) **会员中心**：新增 `services/membership-api.uts`（GET /membership/ 状态+权益、GET /membership/plans/ 套餐、POST /membership/purchases/ 购买/续费（plan_code+payment_method）、GET /membership/purchases/ 购买记录）+ 共享类型 10 个；`pages/membership/membership.uvue` 全面接真实数据：会员卡状态/套餐名/到期日、权益列表（code→中文名映射，优先后端 status_text）、套餐网格（真实价格/天数，仅 ACTIVE）、支付方式选择（余额/微信/支付宝）、购买/续费流程——BALANCE 直接成功即时刷新，WECHAT_APP/ALIPAY_APP 走 payment_action=NATIVE_PAY 调起支付 SDK（复用 orderInfo 字符串化与支付宝 order_string 处理的既有经验，避免类型崩溃），新增购买记录区（金额/状态/时间），失败/取消均有提示。container 单入口 6 个（测试账号 Mock 演示数据）。括号平衡、UVue 样式约束扫描、导入导出交叉检查、旧 Mock 引用清零核查和 `git diff --check` 通过。Android 真机待验证：优惠券三态列表/数量/空态、template_no 自动领券；会员状态/权益/套餐展示、余额支付即时开通、微信/支付宝拉起支付与结果刷新、购买记录展示。


首页/动态互动状态联动与优惠券页脚固定：1) **首页服务者卡片收藏联动**：`HomeFeedItem` 新增 `favorited` 字段，`home-api` 冷启动读取后端 `viewer_state.is_favorited`（未登录固定 false；缓存往返同步字段），卡片收藏按钮显示“收藏/已收藏”+描边/实心图标，点击按当前状态取反调用收藏/取消收藏并**以后端返回 is_favorited 为准**刷新（显式构造新对象更新，同引用赋值不触发渲染的问题一并规避）；2) **动态点赞状态联动**：`moments-api.mapMoment` 冷启动读取 `viewer_state.is_liked`（并兼容 `is_following`）替代硬编码 false——动态列表、详情、上下滑动相邻动态统一经此映射；点赞/取消后用接口返回的 `is_liked`+`like_count` 更新，动态列表与详情均改为“显式构造新对象再整体替换数组”，修复只弹提示不刷新状态的问题；3) **关注/收藏按钮状态刷新**：动态详情作者关注、服务者资料页关注/收藏同样改为新对象赋值刷新（服务者页含粉丝/收藏计数增减），三类互动（点赞/关注/收藏）状态均即时可见；4) **优惠券页脚固定**：`pages/coupons/coupons.uvue` 的“FaceTo · 见面聊，安心见”移到 scroll-view 外层作为固定底栏（含安全区适配），不再随列表滚动。括号平衡、UVue 样式约束扫描、HomeFeedItem 构造点全量补字段核查和 `git diff --check` 通过。Android 真机待验证：首页卡片收藏/取消后图标与文案即时切换且重进保持；动态列表/详情/上下滑动的点赞状态冷启动正确、点赞后爱心与计数即时更新；关注/收藏按钮状态即时切换；优惠券页页脚固定底部。


预约下单优惠券功能对接：按 OpenAPI 2026-11-27 新版报价/下单契约（均支持可选 `coupon_no`，报价响应含 `discounts[]` 优惠明细）完成确认订单页用券闭环——1) 接口层：`orders-api.uts` 的 `quoteBookingOrder`/`createBookingOrder` 增加可选 `couponNo` 参数（空串不传字段，兼容不用券），`mapQuote` 增加 `discountName`（优惠明细首项名称）；container 透传（默认参数不影响既有调用）。2) 确认订单页 `pages/order/confirm.uvue`：金额明细卡片新增“优惠券”选择行（显示未使用/已选券名/暂无可用），点击弹出底部选券面板——列表取 `GET /coupons/?status=AVAILABLE`（含门槛“满 x 可用/无门槛”与有效期、金额），支持“不使用优惠券”与单券选择；**选择后立即重新调报价实时计算金额**（延续“实时计算不事后算”约定），金额明细新增“优惠抵扣”行（负数显示），应付总额以服务端报价为准；用券报价失败（未达门槛/失效）自动提示原因并回退不用券重新试算；创建订单请求携带选中的 `coupon_no`（服务端重新核算金额与优惠，防篡改）。括号平衡、UVue 样式约束扫描、类型构造点核查（OrderQuoteData 新字段无 Mock 构造需补）和 `git diff --check` 通过。Android 真机待验证：选券面板列表/选择/取消、选券后金额实时变化（原价/抵扣/应付）、门槛不满足自动回退提示、下单后订单金额与所选券一致、不用券下单正常。


确认订单页优惠券显示 bug 修复与操作反馈优化：用户反馈“金额一直显示 68、选券后一直显示未使用、计算金额无任何反馈”。定位到根因——上一轮给 `OrderQuoteData` 加 `discountName` 字段时**误加到了 `BookingDraft` 类型上**（两处相邻字段同形导致替换命中错误位置），造成报价类型与取值不一致、券名回显失效，金额展示异常；已把字段移回 `OrderQuoteData` 并全链路复核。配套优化：1) `mapQuote` 改为循环稳健读取 `discounts[]` 首个名称（不再下标直取）；2) 报价/下单幂等键追加自增序号，防同毫秒撞键导致旧报价回放（此前也是“一直 68”的潜在来源）；3) **计算中反馈**：金额卡片标题右侧显示“金额计算中…”，应付总额计算中显示“计算中…”，确认支付按钮计算中禁用并变文案，报价失败显示“原因+点此重试”；4) **选券即时回显**：点选立即本地显示券名，随后以服务端试算校准；选了券但服务端优惠为 0 时提示“本单不可用”并自动取消用券重算，杜绝“看着选了其实没减”；5) 应付金额统一用 moneyText 格式化（后端 payable_display 不带 ¥ 符号，此前直接展示会缺 ¥）；6) 金额更新改为构造新 BookingDraft 对象整体赋值，确保渲染必定刷新。括号平衡、UVue 样式约束扫描、类型构造点核查和 `git diff --check` 通过。Android 真机待验证：选券后券名即时显示、金额实时正确（68→58）、计算中提示与按钮禁用、报价失败可重试、下单金额与所选券一致。


全订单模块优惠券信息展示：核对 OpenAPI 2026-11-27——订单列表与详情均为完整 `OrderResponse`（含 `price` 价格快照与 `coupon: OrderCouponResponse`（券名/状态/原价/抵扣/应付），**后端已返回无需额外配合**。前端接入：1) 共享类型 `OrderListItem`/`OrderDetail`/`ProviderOrderItem` 新增券名/抵扣/原价/券状态字段；`orders-api` 统一映射（无券时券名留空、抵扣为负数格式 -¥x、券名缺省回退“优惠抵扣”）；Mock 构造点全量补字段。2) 展示同步到六个位置——用户订单列表卡片（券名+红色抵扣行）、用户订单详情金额明细（券名（核销状态）+抵扣行，服务者详情同理显示原价→抵扣→订单金额）、订单支付页金额明细、服务者订单列表卡片（订单金额下红字）、服务者订单详情金额明细、支付结果页（券名+抵扣行；由确认订单/继续支付页把券名与抵扣金额随结果参数带入）。未用券订单不显示相关行（v-if 空串隐藏），不改变原有金额层级。括号平衡、UVue 样式约束扫描、类型构造点核查和 `git diff --check` 通过。Android 真机待验证：用券订单在列表/详情/支付结果/服务者端各处均显示券名与抵扣金额，未用券订单无多余行，金额一致。


服务者视频动态功能对接：按 OpenAPI 2026-11-28 更新（`POST /media/uploads/` 新增用途 `MOMENT_VIDEO`（服务端校验 MP4 结构/时长）；`MomentInputRequest` 支持 `type: IMAGE_TEXT|VIDEO`、视频动态仅 1 个 MP4 且**必须提供独立图片封面** `cover_media_id`）完成视频动态闭环——1) `provider-moments-api.uts`：`uploadMomentMedia` 支持用途参数（MOMENT_IMAGE/MOMENT_VIDEO），动态映射增加 type/type_text/videoUrl（按 media content_type 识别）/coverMediaId；`saveProviderMoment` 按类型分流——图文沿用 1-9 图+首图封面，视频走“封面上传（未更换时沿用原 coverMediaId）→视频上传（purpose=MOMENT_VIDEO）→type=VIDEO+cover_media_id”流程，创建/修改/发布接口均带版本与幂等键。2) 发布页 `pages/moment/publish.uvue` 新增“图文动态/视频动态”类型切换：视频模式支持选择视频（相册/拍摄，MP4 60 秒内，预览可播放）+**必选图片封面**（预览/移除），提交校验“视频与封面必填”；编辑动态按类型回显（视频动态载入视频预览与原封面）。3) 展示端：动态列表卡片视频动态加“▶ 视频”角标（详情页已有完整视频播放/静音控制，直接复用）；服务者动态管理列表加“视频”类型角标。共享类型 2 个扩展 + Mock 构造点全量补字段。括号平衡、UVue 样式约束扫描、类型构造点核查（chooseVideo 返回 tempFilePath 已核对官方类型）和 `git diff --check` 通过。Android 真机待验证：发布视频动态（选视频→选封面→发布）、列表角标与详情视频播放、编辑视频动态回显与更换、图文动态不受影响。


发布动态上传反馈与媒体资源复用优化：用户反馈“上传过程无提示；发布失败重试时所有素材被重复上传”。修复——1) **复用规则**：`uploadMomentMediaIds` 改为“只要该位置已有成功上传的 media_id 就直接复用”（不再区分本地路径/远程地址；只有无 id 的远程地址才报失效提示），新增预上传接口 `uploadProviderMomentDraftMedia`（图片/视频/封面一次性补齐，返回 media_ids 与 cover_media_id）；2) **上传结果写回页面状态**：发布页保存流程改为两步——第一步“正在上传素材…”预上传，成功后立即把 media_id/coverMediaId 写回页面状态（图片数组逐项对应、视频取首个、封面独立记录），之后**保存草稿/发布失败重试都不会再重复上传**，仅提交业务数据；第二步按目标显示“正在发布动态…/正在保存草稿…”调创建/修改/发布接口；3) 新增 `MomentDraftUploadResult` 共享类型 + container 单入口（测试账号 Mock 返回模拟 media_id，同样走复用逻辑）。未更换媒体时的编辑保存同理复用原 id。括号平衡、UVue 样式约束扫描、导入导出交叉检查和 `git diff --check` 通过。Android 真机待验证：上传过程显示“正在上传素材…”、发布失败后重试不重复上传（抓包/日志确认只传新增素材）、更换媒体后仅上传新素材、图文/视频/封面均复用正确。


发布动态绑定内容分类（后端新增必填限制）：后端要求动态必须绑定 `GET /api/v1/moment-options/categories/` 返回的内容分类代码（`MomentInputRequest.category_code` 必填）。同步实现——1) 发布页设置卡片新增“内容分类”行（标注“必选”，未选显示占位提示），点击弹出分类选择面板（复用挂载服务选择面板样式，按接口返回的分类列表选择，已选项高亮，加载中/空态齐全）；2) 保存/发布前置校验“请选择动态内容分类”，草稿与发布均携带 `category_code`；3) 编辑动态按 `category_code` 回显分类中文名（打开分类面板时用分类列表补中文映射）；4) 共享类型 `ProviderMomentDraftInput`/`ProviderMomentManageItem` 增加分类字段，`provider-moments-api` 映射 category_code/category（名称）并写入创建/修改请求体，Mock 构造点全量补字段。括号平衡、UVue 样式约束扫描、类型构造点核查和 `git diff --check` 通过。Android 真机待验证：发布页分类行展示与选择、未选分类拦截提示、草稿/发布携带 category_code（后端校验通过）、编辑动态分类回显正确。


动态视频自动播放修复：用户反馈“查看动态时视频没办法自动播放”。`pages/moment/detail.uvue` 的 video 虽带 `:autoplay="true"`，但仅依赖组件自动播放在部分平台/机型不触发（元素随上下滑动 v-if 重建尤其明显）。修复：新增 `playCurrentVideo()`——在**打开动态/加载完成**（applyNeighbors）与**上下滑动切换动态**（onMomentChange）后，等元素挂载 120ms 显式调用 VideoContext.play() 兜底自动播放（静音态满足移动端自动播放限制，声音开关沿用现有 toggleSound）；带索引守卫，滑动期间切换目标不误播旧视频；自动播放后手动点击暂停/播放不受影响。括号平衡、UVue 样式约束扫描和 `git diff --check` 通过。Android 真机待验证：打开视频动态立即自动播放（静音）、上下滑动到视频动态自动播放、图文动态不受影响、点击暂停后再滑走滑回恢复自动播放。


动态视频真机不播放排查与修复：代码复核发现两处问题——1) 自动播放时机不可靠：原实现依赖 `:autoplay` 属性 + 挂载后 120ms 延时 `VideoContext.play()`，真机上播放器尚未就绪时该 play() 调用会被静默丢弃；改为监听 **`@loadedmetadata`（播放器就绪时机）** 再拉起播放为主路径（未被用户手动暂停即播），延时 play() 兜底加长至 300ms 并保留；2) 手动点击语义错误：视频未播时首次点击走的是“暂停”分支（对未播放视频无效），看起来像点了没反应；`paused` 状态改为仅由用户点击维护（撤销 @pause 回写，避免 releaseVideo.stop() 触发的 pause 事件误翻转意图导致自动播放被跳过）。另新增 `@error` 诊断日志（视频加载失败会打印详情，便于区分签名 URL 过期/格式/网络问题）。括号平衡、UVue 样式约束扫描和 `git diff --check` 通过。Android 真机待验证：打开视频动态自动播放、滑动切换自动播放、首次点击即暂停/再点即播；若仍不播需回传控制台 `moment video error` 日志定位（URL 过期/格式/网络）。


动态视频“无日志不播放”根因修复：用户反馈真机不播放且控制台无任何视频日志（连 moment video error 都没有）——无 error 说明 video 元素根本没渲染，即 `videoUrl` 未被识别出来，页面一直显示的是封面图分支。原视频识别只判断 `content_type.startsWith('video/')`，而后端媒体摘要还提供规范化 `media_type: IMAGE|VIDEO` 与 `purpose: MOMENT_VIDEO`，MIME 不是 video/* 前缀时就会漏识别。修复：`moments-api.mapMoment` 与 `provider-moments-api.mapMoment` 改为**三重判定**（media_type == VIDEO 或 content_type 为 video/* 或 purpose == MOMENT_VIDEO）识别视频并取其可播放地址；详情页播放链路补全量排障日志——`moment video state`（是否识别到视频地址）、`moment video ready, playing`（播放器就绪并拉起播放）、`moment video error`（加载失败详情）。括号平衡、UVue 样式约束扫描和 `git diff --check` 通过。Android 真机待验证：视频动态识别出视频并自动播放；若仍异常按日志三段定位（no-video=接口数据/映射问题；ready 后不播=播放器问题；error=URL/格式/网络）。


动态视频不播放根因二（明文 HTTP 媒体地址）：用户回传日志显示 `moment video state ... has-video, http://dev.vibeapi.top/api/v1/media/display/...`——视频地址已被识别，但后端经代理生成的签名媒体地址是 **http 明文**，Android 真机默认禁用明文流量，播放器请求被卡住且不触发 error/loadedmetadata（与“没有日志”现象吻合）。修复：全服务层媒体地址解析统一增加“**与 API 同源的 http 地址升级 https**”规则（API 域名本身支持 TLS，全部业务请求就是 https；非同源/局域网 http 不受影响）——覆盖 moments/provider-moments/provider-public/provider-business/home/chat/news/share/search/company/identity 共 11 个模块的 mediaUrl/absoluteUrl；同时补 news-api 缺失的 API_CONFIG 导入。括号平衡、导入核对（引用 API_CONFIG 的文件均含导入）和 `git diff --check` 通过。Android 真机待验证：日志中视频地址变为 https:// 且随后出现 `moment video ready, playing` 并自动播放。


iOS 视频不播放加固（跨平台播放时序差异）：用户反馈“Android 已可播放（加载偏慢），iOS 仍不播”。iOS 播放器就绪时序比 Android 慢且就绪事件到达不稳定，单次延时 play() 容易被丢弃。加固：1) **多档重试拉起**——0/300/800/1500/2500ms 多批调用 VideoContext.play()，直到 @play 真正触发（`moment video playing` 日志为成功标志）；`@loadedmetadata` 就绪后也接入同一重试链；用户手动暂停/切换动态后旧批次自动作废（token 机制），不会误播；2) **点击语义按真实播放状态判断**——新增 playing 状态（@play 更新），未播放时点击即“开始播放”（iOS 首次点击体验修复），播放中点击即暂停；3) 排障日志覆盖全链路：`moment video state`（识别）→ `moment video ready`（就绪）→ `moment video play attempt <ms>`（每次拉起）→ `moment video playing`（真正播放）→ `moment video error`（失败）。括号平衡和 `git diff --check` 通过。Android 真机待回归（应仍可播）；iOS 待验证，若仍不播需回传上述日志序列（区分：无 ready=事件缺失；有 attempts 无 playing=播放器拒绝，需结合 error 与视频编码格式判断，后端仅校验 MP4 结构未约束编码）。


iOS 视频播放二次加固（延迟挂载+全新播放器实例）：用户反馈多档重试后 iOS 仍不播，提出“等加载完/延时后用函数操作播放”。实现更彻底的延迟方案——1) **视频元素延迟挂载**：切换动态/加载完成先卸下视频元素（videoMountIndex=-1），等 350ms 转场与渲染稳定后再创建全新 `<video>`（自带 autoplay），随后走多档重试拉起；iOS 对“转场期间创建的视频”不会自动播放，延后创建是可靠做法；2) **播放器实例强制重建**：元素重建时清空 VideoContext 缓存（旧实例绑定已卸载元素，在 iOS 上是死句柄），挂载后统一重建；3) 播放链路日志新增 `moment video mount`（挂载时机）。括号平衡和 `git diff --check` 通过。Android 待回归；iOS 待验证——若重试 attempt 全部打出仍无 playing 且无 error，需考虑视频编码不被 iOS 解码（后端仅校验 MP4 结构未限编码，需约束 H.264/AAC 或转码），届时请回传完整 moment video 日志序列。


iOS 视频播放三次加固（重试窗口延长至 12s）：iOS 日志显示挂载、https 地址、全部拉起尝试均正常（moment video mount/state/attempt 0~2500 打出），但无 `moment video ready`（loadedmetadata 未触发）、无 playing、无 error——iOS 元数据就绪晚于重试窗口（安卓“加载慢”佐证媒体加载本身偏慢），也可能加载完后 autoplay 不被 iOS 播放器执行。按用户“等加载完/等一段时间后用函数操作播放”的思路，重试窗口从 2.5s 延长到 **12s**（0/300/800/1500/2500/4000/6000/9000/12000ms），加载完成后必有一次函数 play() 拉起；窗口耗尽打 `moment video attempts exhausted` 标记是否已播。括号平衡和 `git diff --check` 通过。iOS 待验证：若 12s 内播放=加载时序问题已解；若 attempts exhausted 仍 not-playing 且全程无 ready/error=大概率视频编码 iOS 不解（后端仅校验 MP4 结构未限编码），需后端约束 H.264/AAC 或转码，届时出后端配合说明。


iOS 视频不播放结论（测试文件编码不兼容）：12s 窗口 9 次函数拉起全部执行后 `attempts exhausted, still-not-playing`，且全程无 loadedmetadata（ready）/无 error——客户端链路（识别/https/延迟挂载/函数拉起）已全部验证正常。结合测试视频来源（豆包 AI 生成+小程序去水印二次处理），判定为**视频编码/封装不被 iOS AVPlayer 解码**（此类工具常输出 AV1/非常规 HEVC，或 moov 原子在文件尾导致需整文件下载才能起播；安卓解码能力强+容忍度高所以“能播但慢”）。已产出 `docs/动态视频编码-后端配合说明.md`：后端上传侧约束 H.264+AAC、moov faststart 前置（同时改善加载慢），或服务端转码；验收标准含 iPhone 相机拍摄视频直传可播。客户端无需再改；验证方式：用 iPhone 相机拍一段上传，iOS 若可播即证实是文件编码问题。


iOS 视频四诊（全新句柄仍无效→基座/运行时层）：新日志显示每次拉起都创建了全新 VideoContext（moment video context created ×9），iPhone 相机 H.264 视频同样失败，且依旧全程无 loadedmetadata/play/error——死句柄假设也被排除，iOS 上 video 元素处于“完全惰性”状态（不加载、不报错）。按项目既有教训（web-view 踩坑结论：组件静默失效/无任何报错 → 优先怀疑自定义调试基座过旧，见 DECISIONS.md），判定当前 iOS 自定义基座的运行时与最新 HBuilderX/uni-app x 组件不匹配的可能性最高：**需用当前 HBuilderX 重新制作 iOS 自定义基座**后复验。同时新增元素布局诊断：挂载后 500ms 用 SelectorQuery 查询视频元素矩形并打 `moment video rect` 日志——0/空=元素未真正渲染（布局问题），正常=运行时/基座问题，可二分定位。括号平衡和 `git diff --check` 通过。iOS 待复验顺序：1) 重新制作 iOS 自定义基座再测；2) 回传 moment video rect 日志辅助定位。


iOS 视频终局定位（签名地址 40 秒即失效 + 属性回归）：新日志两类证据——1) `Invalid prop: autoplay/loop Expected Boolean, got String`：上一轮为“静态属性”改动传了字符串，布尔 prop 被组件拒绝、autoplay 被整体丢弃（本次已改回 `:autoplay="true"`/`:loop="true"` 布尔绑定）；2) **签名地址有效期**：日志视频地址 `expires=1795851636`（07:40:36 UTC），测试发生在 07:39:56，**仅剩 40 秒**；4 分钟后 curl 同地址返回 **410 Gone**。链路：签名 TTL≈5 分钟且从数据生成起算，用户看到时窗口很短 + iOS 流式加载慢（多次分段请求）→ 加载中途地址过期 410 → 永远无 loadedmetadata/无 error；安卓一次性下载赶在窗口内 → 能播但慢；发布预览是本地文件无签名时效 → 能播。修复：客户端**播放前自动续签**——解析地址 `expires`，剩余 <120 秒先重拉动态详情换新签名地址（`moment video url window/refreshed` 日志）再挂载播放，给 iOS 完整有效期窗口。后端治本（display_url 有效期 ≥30 分钟/续签接口 + faststart/转码）已写入 `docs/动态视频编码-后端配合说明.md` 第四节。括号平衡和 `git diff --check` 通过。iOS 待复验：打开视频动态应出现 `url window refreshing/fresh` → `ready` → `playing` 并播放。


接口文档比对（后端媒体优化配合完成确认）：与 2026-11-27 版 OpenAPI 全量 diff，变动只有一处——`MediaAssetResponse`/`MediaAssetSummary` 新增 `video_codec`、`audio_codec`、`is_faststart`（moov 是否前置）三个元数据字段并进入 required。确认后端已落实 faststart 与编码探测/约束；签名有效期延长属运行时配置（schema 描述未变，无法从文档确认），客户端“播放前自动续签”兜底继续保留并可顺带验证。客户端配合：`moments-api`/`provider-moments-api` 识别到视频时新增 `moment video meta` 诊断日志（打印视频编码/音频编码/faststart 状态，理想组合 H.264+AAC+faststart），其余映射不受影响（新字段为附加信息）。括号平衡和 `git diff --check` 通过。iOS 待复验：日志确认 meta 为 H.264/AAC/faststart、url window 为 fresh（TTL 已延长），随后 ready/playing 正常播放。


iOS 视频播放成功（最后一环：封面层遮挡修复）：新日志显示 `moment video meta H264 AAC faststart`（后端处理到位）、`url window fresh`（TTL 已延长）、`rect 390x797` 正常、`moment video playing ×4`——**iOS 已真正开始播放**（用户确认有播放迹象），后端 faststart/编码/有效期配合 + 客户端续签/延迟挂载/多点拉起全链路生效。遗留视觉问题：“只看见被封面挡住的画面”——iOS 上 video 组件的 `poster` 属性会把海报层一直盖在播放画面上。修复：移除 `:poster`，改为**可控封面覆盖层**——独立 image 层压在视频上方（video-area 内 absolute），`@play` 真正开始播放时隐藏（coverHidden）露出视频帧；用户暂停时保持隐藏（显示暂停帧）；切换动态/重新挂载时复位显示新封面（加载期不黑屏）。括号平衡和 `git diff --check` 通过。iOS 待最终复验：封面在起播瞬间消失、视频画面正常展示、暂停帧可见、上下滑动封面/画面切换正常；Android 回归不受影响。


视频上下滑动切换加载慢优化（前后预加载+缓冲保留）：用户反馈播放已正常但加载慢，尤其上下滑动切换时观感差。客户端优化——1) **前后动态视频预加载**：三页缓冲窗内（上一条/当前/下一条）的视频元素常驻挂载并提前加载缓冲，当前项仍走“延迟挂载+自动播放”链路（iOS 修复不回退），滑到下一条时数据已缓冲、显著减少等待；2) **切换不再释放播放器**：滑走只暂停（pauseVideoAt）不 stop/销毁，保留已缓冲数据，往回滑同样秒开；3) 封面层覆盖预加载项，滑到后仍由播放事件揭开，观感一致。注意：加载速度的治本仍在后端——媒体存储切 OSS/CDN 或转码降低码率（此前文档已提，本次再次确认为观感瓶颈）。括号平衡和 `git diff --check` 通过。Android/iOS 待验证：上下滑动切换的等待明显缩短、往回滑秒开、播放/暂停/封面行为不回退。


动态详情页音量/评论图标替换：用户提供 4 枚设计图标（原声♪、静音、有声音、评论气泡），存入 `static/moments/`（icon-sound-original/icon-muted/icon-sound-on/icon-comment）。替换映射——1) 评论操作项 ♧ → 评论气泡图标；2) “原声”操作项与底部声音提示按钮的图标改为**状态图标**（静音=叉号喇叭，有声音=声波喇叭），点击切换即时反映状态；3) 底部“默认静音·点击开启声音”提示条左侧加**原声♪**标识图标。原字符图标全部移除，尺寸 44rpx（操作栏）/28-30rpx（提示条）。括号平衡、UVue 样式约束扫描和 `git diff --check` 通过。Android 真机待验证：评论/原声/静音/有声音四个位置图标显示正确、点击声音切换图标随状态变化。


首页卡片媒体墙组件化改造（图片/视频混排+3~5 格布局）：后端 recent_photo_media 现为图片/视频混排，原实现把视频地址当图片渲染且只有“1大+2小+ +N”单一布局。按用户确认的方案完成——1) **封装 `components/cover-grid.uvue` 媒体墙组件**：平行字符串数组 props（urls/kinds/posters/durations），纯展示、布局自适应，首页卡片只传数据；2) **数据层**：`HomeFeedItem.coverImages` 升级为 coverUrls/coverKinds/coverPosters/coverDurations 四元组，`home-api` 按 media_type/content_type/purpose 识别视频与图片（同源 http→https 规则沿用），最多取 5 条、不足 3 条用占位瓦片补齐；旧缓存（coverImages）容错按纯图片解析；3) **布局**：3 张=1大+2小、4 张=1大+3小、**5 张=上排 2 大+下排 3 小**（用户指定），全量展示不再 +N 折叠；4) **视频瓦片**：有 poster_url 显示真实封面+▶+时长角标，无则深色渐变瓦片+▶+时长（duration_seconds 格式化 m:ss）；5) 图片加载失败回退 app-image 默认占位；点击封面区仍进服务者主页。Mock 构造点全量迁移。**后端配合**：MediaAssetSummary 为视频补 `poster_url`（首帧签名地址）已在 `docs/动态视频编码-后端配合说明.md` 第五节登记，前端已预留兼容（有字段即用）。括号平衡、UVue 样式约束扫描、构造点核查和 `git diff --check` 通过。Android 真机待验证：3/4/5 张布局、视频瓦片标识与时长、不足 3 张占位、点击进服务者主页、收藏等既有功能不回退。


首页媒体墙布局按用户反馈修正：5 张布局从“上排 2 大+下排 3 小”改为**左侧 2 大（上下排列）+ 右侧 3 小（上下排列）**；媒体瓦片**去圆角、去间隙**，整块图片区域占满铺满（组件容器 100% 高度贴合卡片媒体区，无内边距）。3/4 张布局保持“左 1 大+右侧 2/3 小竖排”，同样去圆角铺满。括号平衡和 `git diff --check` 通过。Android 真机待验证：5 张左右分栏效果、无圆角无缝铺满、3/4 张布局一致。


首页媒体墙瓦片间加白色分隔线：按用户反馈铺满无缝效果不佳，改为每个瓦片 1px 白色描边——相邻瓦片之间合计 **2px 白色分隔线**（用户要求的“相领媒体之间 2px 白边”），铺满布局不变。括号平衡和 `git diff --check` 通过。Android 真机待验证：3/4/5 张布局瓦片间均有 2px 白线、视觉整齐。


首页媒体墙分隔线改为“仅内部”：用户要求只有相邻瓦片之间有 2px 白线、外边缘不出现白边。实现方式改为**白色容器底 + 瓦片几何留缝**（去掉瓦片描边）——竖排中非最后一张高度减 2px、左列宽度减 2px，缝隙处露出容器白底形成 2px 分隔线；外边缘瓦片完全贴边无白线。括号平衡和 `git diff --check` 通过。Android 真机待验证：3/4/5 张布局内部均有 2px 白线、外边缘无白边。


动态详情滑动切换“弹回当前动态”bug 修复：用户反馈滑到下一条后过一会儿像重新加载，出现切换动画并跳回当前动态。根因——滑到窗口边界时 `loadBoundaryNeighbors` 拉取新三元组后**整体重建数组**（如 [A,B,C]→[B,C,D]），当前动态下标 2→1 变化，swiper 的 `:current` 跟着跳变产生一次切换动画并回到当前动态；随后 `mountCurrentVideo` 又重挂视频，叠加“重新加载”观感。修复——边界加载改为**增量合并**：向后（滑到末条）= 数组末尾**追加**下一条，当前下标不变、swiper 零跳动、视频封面均不重建；向前（滑到首条）= 数组**前插**上一条并下标 +1，用 `:key` **静默重建 swiper**（直接定位当前项，不播切换动画）后再挂载视频。首屏打开仍走原 applyNeighbors 全量窗口逻辑不受影响。括号平衡和 `git diff --check` 通过。Android/iOS 待验证：连续上下滑动无跳动/重载动画、边界加载后仍能继续滑、点赞/评论/视频播放不回退。


发布动态视频封面改为选填（后端自动截取）：后端已支持自动截取视频画面作封面，解除前端强制封面限制——1) 发布页封面区文案改为“视频封面（选填）/不选封面将自动截取视频画面作为封面”，提交校验仅要求视频本体（封面可不传）；2) `provider-moments-api` 去掉“封面缺失即失败”的两处拦截（预上传/保存），未提供封面时 `cover_media_id` 置空交后端自动截取，提供封面仍按原逻辑上传并显式传入；3) 编辑回显不变（有原封面可更换/保留）。括号平衡、UVue 样式约束扫描和 `git diff --check` 通过。Android 真机待验证：不选封面直接发布成功且列表/详情显示后端截取的封面、选封面时使用自定义封面、图文动态不受影响。


视频封面“选填”改造遗留 bug 修复（用户反馈不选封面仍走上传封面流程导致发布失败）：仔细复查证实用户判断正确，封面改参数可选后有两处业务逻辑未同步——1) `resolveCoverMediaId` 在未选封面（coverMediaId/coverMediaPath 均为空）时**仍发起空路径的封面上传请求**，uploadFile 空路径失败导致整条预上传链路中断/卡在“正在上传素材…”，视频动态发布失败；已补空路径守卫：未选封面直接返回空串，**完全不发起封面上传**。2) 请求体 `cover_media_id` 无封面时传了**空字符串**（后端字段 minLength=1 会校验失败），已改为 `null`（后端自动截取封面）。另清理两处调试 console.log。复核发布全链路：校验（仅视频本体必填）→ 预上传（仅视频，封面按需）→ 写回 media_id → 创建/修改（cover_media_id 有则传无则 null），Mock 路径空封面返回空串不拦截。括号平衡和 `git diff --check` 通过。Android 真机待验证：不选封面发布视频动态成功、封面为后端自动截取画面、选封面时用自定义封面、无任何“上传封面”请求发出（日志/抓包确认）。


cover-grid 渐变语法编译警告修复：`linear-gradient(135deg, ...)` 角度写法不被 uni-app x CSS 编译器支持（WARNING: Invalid linear-gradient value: 135deg），改为项目通用的关键字方向写法 `linear-gradient(to bottom right, ...)`；全项目扫描确认无其它角度写法渐变残留。`git diff --check` 通过。Android 待回归编译零警告、视频占位瓦片渐变显示正常。


视频无法播放最终定位（HTTP Range 未实现）：用户给定新域名媒体地址，curl 实测——带 `Range: bytes=0-1023` 返回 **HTTP 200 全量文件**而非 206（响应头 accept-ranges: bytes 声明了但未实现）；其余检查正常（签名有效期剩余 27 分钟、video/mp4、faststart ftyp→moov→mdat 已前置）。结论：iOS AVPlayer 强依赖 206 分段响应，Range 被忽略→永远卡加载（无就绪无报错）；安卓容忍全量下载→能播但慢。此前 iOS 不播与换域名复发同因。已产出后端修复要求（OSS/CDN 或 nginx X-Accel-Redirect 或 Django FileResponse，验收=curl Range 返回 206+content-range）写入 `docs/动态视频编码-后端配合说明.md` 第六节。客户端无需改动，待后端修复后 iOS 恢复且加载提速。


微信/Apple 登录“绑定手机号完成前不计入登录状态”改造：按用户要求，第三方登录返回 requires_phone_binding 时绑定流程未完成不得计入已登录。实现——1) `auth-api.parseLoginResponse` 新增 defer 模式：微信/Apple 登录命中“需绑定手机号”时**不调用 setAuthSession（loggedIn 保持 false、不持久化会话）**，仅把 access/refresh 令牌暂存到内存级 pendingBinding 变量（不落存储，杀进程即失效），置 requiresPhoneBinding 标志并返回 `PHONE_BINDING_REQUIRED` 结果（提示“请先绑定手机号完成登录”）；2) 微信/Apple 登录成功回调对该结果直接返回，**跳过 syncSessionFromApi 身份同步**，页面据标志跳转绑定手机号页（此时仍为游客态）；3) `bindPhoneNumber` 在登录态未建立时使用**暂存临时令牌**调用 /users/me/phone-binding/，绑定响应经 parseLoginResponse 正常落完整登录态（后端返回新令牌）并自动清空暂存；4) 正常登录（验证码/密码/已绑手机号的第三方）不受影响，归因 referral_context 保留到绑定完成时随绑定请求提交后清理。放弃绑定返回上一页=保持未登录，符合“流程不走完不计入登录”。括号平衡、UVue 样式约束扫描和 `git diff --check` 通过。Android 待验证：微信/Apple 新账号登录后未绑定手机号时个人中心为未登录态、绑定成功后才登录、绑定中断/返回仍为游客、已绑定账号直接登录无感。


微信/Apple 登录“授权成功无反应”修复：用户点击 Apple 登录授权成功后页面无任何反应。根因——上一轮“绑定完成前不计入登录态”改造中，`auth-api.parseLoginResponse` 的 defer 分支引用了 `sessionState.requiresPhoneBinding = true`，但 **auth-api 并未导入 `sessionState`**（与项目历史同类问题一致：未定义标识符编译期未拦截、运行时抛 ReferenceError）——登录解析在回调里抛错导致外层 Promise 永不 resolve，页面 then 不执行，表现为“授权成功但无反应”。修复：auth-api 导入 `sessionState`；并在微信/Apple 登录解析后补 `third-party login parsed` 诊断日志（输出结果码与绑定标志），同类问题以后一眼定位。括号平衡和 `git diff --check` 通过。Android/iOS 待验证：Apple/微信登录未绑手机号→提示并进入绑定页、已绑→直接登录，日志出现 third-party login parsed。


强制注销流程调整为“联系客服人工处理”：联调确认后端仅有后台管理员强制注销接口、App 端用户自助强制注销接口不存在（此前探测 404 已预警）。按双方协商结论修改 `pages/account/deletion-check.uvue`——点击“强制注销”不再走任何注销接口，改为弹窗提示“强制注销需联系客服人工处理”（保留注销后果说明），按钮为「联系客服处理 / 暂不注销」，联系客服进入客服帮助页由人工核实处理；移除原二次确认后调用强制注销接口的整段逻辑与临时状态；同步删除 App 端废弃的强制注销接口封装（account-api FORCE_DELETION_PATH/forceConfirmAccountDeletion、container 包装），全项目无残留引用；`docs/账号注销-后端接口需求.md` 追加变更记录（原第 4 节约定作废，后台管理员强制注销不变）。括号平衡、导入清理和 `git diff --check` 通过。Android 待验证：未满足条件页点“强制注销”弹客服引导、联系客服进帮助页、暂不注销关闭弹窗、正常注销流程（条件满足→验证→注销）不受影响。


首次安装启动“网络错误”弹窗定位与修复：用户反馈首次安装打开 App、隐私/协议授权窗口尚未弹出时先弹网络错误。定位——App 首启落在首页 tab，`index.onLoad` 检测到未同意协议会 `reLaunch` 到协议同意页，但 **`index.onShow` 的 `refreshFeed()` 同时已发起首页/类目网络请求**；转场卸载页面中断在途请求 → api-client 按 statusCode=0 映射为“网络连接失败，请稍后重试”→ 首页失败回调以 error 图标弹出（首装无缓存走 `result.message` 分支）→ 表现为“授权弹窗还没出来就先弹网络错误”。二次启动已同意协议、无转场中断、请求正常，故仅首次安装出现。修复：`refreshFeed()` 入口增加协议守卫——`isAgreementAccepted()` 为 false 时直接返回、**不发起任何网络请求**（缓存渲染仍可用）；同意协议后再进入首页正常加载。真实网络故障的错误提示保留不误伤。括号平衡和 `git diff --check` 通过。Android/iOS 待验证：首装启动→协议弹窗前无任何网络错误提示；同意后首页正常加载；断网时仍能看到真实的网络错误提示。


一级 Tab 四页补齐下拉刷新与上拉加载：核查现状——首页有 loadMore 但挂在页面级 onReachBottom（页面内容在内嵌 scroll-view 中滚动，**实际不会触发**，上拉加载等于失效）；动态页已有 scrolltolower 上拉加载 ✓；资讯、消息两页两者皆无。统一改造（scroll-view 原生 refresher 能力已核对 UniApp x 文档支持 refresher-enabled/refresher-triggered/@refresherrefresh）——1) **下拉刷新（四页全加）**：下拉触发 onPullRefresh→重新拉第一页，指示器随数据返回收起（含各页早退路径，防转圈不收）；2) **上拉加载**：首页 scroll-view 增加 @scrolltolower=loadMore（修复失效的上拉）；动态页保持；资讯页新增按页码翻页（满页视为还有更多、追加按 id 去重、切换分类重置）；消息页新增游标翻页（nextCursor/hasMore、追加按 conversationId 去重）；3) 资讯/消息补“加载中/没有更多”底部状态。括号平衡、UVue 样式约束扫描、数组 computed 禁令检查和 `git diff --check` 通过。Android 真机待验证：四页下拉刷新指示与数据更新、首页/资讯/消息上拉加载更多、到底显示“没有更多”、动态页不回退。


“我的”页编辑资料按身份分流：原“编辑资料”按钮固定进入普通用户编辑页。改为按身份进入对应编辑页——服务者（`applicationStatus == 'approved'`，判定与页面“服务者身份”标签一致，贯彻“身份选择不等于服务者权限”）进入 `/pages/provider/profile` 服务者资料编辑页；其余（普通用户/审核中/被拒/未提交）进入 `/pages/profile/edit` 用户资料编辑页。路由常量复用 route-guard 的 PROVIDER_PROFILE_ROUTE/PROFILE_EDIT_ROUTE。括号平衡和 `git diff --check` 通过。Android 待验证：服务者账号点编辑资料进服务者编辑页、普通用户进用户编辑页、审核中/被拒账号进用户编辑页。


服务者编辑页头部文字改接口数据：`pages/provider/profile.uvue` 头部“台球助教 · 泸州江阳区”为硬编码 Mock 文案。改为接口数据——1) 昵称继续用资料接口 `nickname`（已绑定）；2) 类目中文取 `ProviderProfileResponse.categories[].name`（`ProviderProfileData` 新增 `categoryLabel`，`provider-business-api.mapProfile` 映射，多类目用“ / ”连接）；3) 城市取**已生效的公开服务者资料**（`GET /providers/{user_public_id}/` 的 `city`，进入页面随资料一并拉取，加载失败优雅降级），资料接口未返回类目中文时用公开资料 `categoryLabel` 兜底；4) 摘要行改为 `providerMetaText()` 拼装“类目 · 城市”，无数据时显示“完善资料后展示类目与城市”。括号平衡、构造点核查、UVue 样式约束扫描和 `git diff --check` 通过。Android 待验证：编辑页头部显示真实昵称+真实类目+真实城市、无数据时占位提示、昵称/类目修改保存后回显正确。


会员中心图标替换（设计稿 4 枚）：按用户“从上到下”顺序存入 `static/membership/`——1) 会员卡皇冠 ♛ → icon-crown（图标自带金色圆环徽章，原半透明圆形容器改为透明承托避免双圆环）；2) 权益列表字符图标 ♧/券/✦ → 设计稿金色图标（语义映射：客服=耳机、优惠券=百分比券、其他/折扣=星光），benefitIcon 返回图片路径，尺寸 40rpx。括号平衡、UVue 样式约束扫描和 `git diff --check` 通过。Android 待验证：会员卡皇冠徽章显示、三个权益图标按语义显示、深色/浅色背景上清晰。

下单改"开始时间+时长"模式与服务者接单开关（后端排期/下单改造配合）：后端下单从"多时段 slot"改为"开始时间+预约时长"，并新增服务者接单开关，前端三块同步完成——1) **确认订单页交互改造**：时段选择弹层整体移除，改为"开始时间"整点横滑选择（08:00-22:00）+"预约时长"横滑选择（1-6 小时）+时间区间摘要行；选择服务→选开始时间→选时长→下单，价格按"每小时价×小时数"展示。数据层 `BookingDraft` 的 selectedSlotId/selectedSlotVersion 替换为 startAt/durationMinutes，`buildStartAt` 生成带本地时区偏移的 ISO8601 时间。2) **报价/创建订单接口改造**：`POST /orders/quotes/` 改传 service_id+start_at+duration_minutes（60 分钟倍数）+coupon_no?+location_selection_token?，不再传 slot_id；`POST /orders/` 改传 service_id/start_at/duration_minutes/expected_service_version/location_selection_token/coupon_no?/note，去掉 slot_id/expected_slot_version，创建请求携带幂等键防重复提交；报价响应新增 booking_mode/start_at/end_at/duration_minutes 映射，报价成功后以服务端 duration_minutes 校准本地选择。错误文案按后端新错误码映射：PROVIDER_NOT_ACCEPTING_ORDERS→"服务者当前不接受新预约"、ORDER_INVALID(start_at)→"该时间段已有预约"、ORDER_VERSION_CONFLICT→"服务信息已更新，请刷新后重试"。3) **订单详情/列表新旧格式兼容**：schedule_slot 新版含 booking_mode/start_at/end_at/duration_minutes，旧版含 slot_id/slot_ids，`scheduleDurationLabel` 新版取 duration_minutes（整小时显示"N 小时"）旧版回退服务时长，时间显示两种格式均兼容。4) **服务者接单开关**：工作台"服务者资料"卡片下方新增"接受新预约"开关行（开关样式与设置页一致），状态来自 `GET /provider-profile/me/` 的 accept_orders（ProviderProfileData 新增 acceptOrders 字段）；点击开关弹**二次确认弹窗**（文案含"关闭后不影响已有订单，仅新用户无法下单，可随时重新开启"，按钮 暂不开启/暂不关闭+确认），确认后 `PATCH /provider-profile/me/` 携带 expected_version+accept_orders，成功本地刷新开关状态+toast，失败 toast（版本冲突提示"服务信息已更新，请刷新后重试"）并重拉资料校准版本。本期不做项已遵守：不维护小时排期、不选多 slot、不调排期日历接口、availability_mode/availability_overrides 不展示不提交。括号平衡、UVue 样式约束扫描、导入导出交叉检查（slot 相关引用清零核查）、模板标签平衡和 `git diff --check` 通过。Android 真机待验证：确认订单页选开始时间/时长、价格按时长计算、试算加载反馈、下单成功、三条错误文案；订单详情/列表新旧订单时长与时间显示；工作台开关二次确认开/关、关闭后新用户无法下单且已有订单不受影响。

会员中心权益来源改为套餐配置（随套餐切换联动）：原"当前权益"仅取 `GET /membership/` 会员状态里的**已发放权益**，未开通会员时权益区为空。改为展示**所选套餐支持的权益**——1) `GET /membership/plans/` 的 `benefits`（OpenAPI 中项结构未约束）新增 `MembershipPlanBenefitData{code,name,description}` 映射，兼容字符串 code 与对象 `{code,name,title,description,status_text}` 两种形态，`MembershipPlanData` 增加 benefits 字段（Mock 构造点同步补齐）；2) 权益区展示规则：优先所选套餐的 benefits（名称/说明用接口返回值，缺失时按权益代码映射中文：优惠券/优先客服/会员折扣，图标沿用设计稿映射），**切换套餐卡片时权益即时跟随切换**；所选套餐未配置权益时回退会员状态接口的已发放权益（兜底保持原行为）；3) 加载竞态兼容：套餐列表与会员状态异步返回顺序不限，任一到达后都按当前选择重算展示权益。括号平衡、UVue 样式约束扫描、MembershipPlanData 构造点核查、模板标签平衡和 `git diff --check` 通过。Android 真机待验证：未开通会员也能看到套餐权益、切换月/季/年套餐权益随之变化、套餐无权益时回退已发放权益、购买流程与价格显示不受影响。

会员中心底部栏布局优化（支付方式入页滚动+底部安全距离）：用户反馈底部固定栏过高且遮挡内容。调整——1) 「支付方式」区块（标题+余额/微信/支付宝三选项+提示文案）从底部固定栏**移入页面滚动内容**（套餐选择下方），随页面滚动；2) 底部固定栏精简为「已选套餐·时长 / 应付金额 + 开通按钮」两行，按钮高度 92→88rpx、金额字号 42→38rpx，整体明显变矮；3) 底部安全距离：滚动内容底部占位 20→240rpx 并叠加 `uni-safe-area-inset-bottom`，保证滚动到底时最后一屏内容不被固定按钮遮挡（含刘海屏安全区）。括号平衡、UVue 样式约束扫描、模板标签平衡和 `git diff --check` 通过。Android 真机待验证：支付方式在页面内随滚动、底部栏更矮更协调、滚动到底部内容完整可见不被遮挡、支付流程不受影响。

用户/服务者资料新增性别·年龄·身高·职业编辑（共享公开资料 + 服务者入驻同步）：后端将 gender/age/height_cm/occupation 定为用户资料与服务者资料的共享公开字段（gender MALE/FEMALE、age 18-40、height_cm 100-250、occupation ≤50 字），入驻申请改为必填。前端四处同步完成——1) **普通用户编辑资料页**（/users/me/profile/）：原有性别/年龄保留，新增身高（数字输入）与职业（文本输入）字段；保存校验按规则（性别枚举、年龄 18-40、身高 100-250、职业 ≤50），**新建资料（version=0）四项必填、历史资料允许留空不强制补填**；提交层 height_cm/occupation 未填时省略字段（不误传 0/空串），age 未填传 null（修掉旧逻辑恒传 age 的隐患）。2) **服务者资料编辑页**（PATCH /provider-profile/me/）：基础资料新增性别（男女选择）、年龄（18-40 选择）、身高、职业四个编辑项，与用户资料同一份共享资料双向同步；校验与提交语义同上。3) **服务者入驻申请**（POST /provider-applications/、PATCH /provider-applications/me/）：申请表单个人简介后新增 性别（必填）/年龄（必填）/身高（必填）/职业（必填）四项，服务层新增 invalidSharedProfile 校验（创建与重提两条路径都拦截），提交 body 携带 gender/age/height_cm/occupation，申请回显（GET /provider-applications/me/）映射并填充四项（公开资料审核期间也回显）。4) **公开服务者资料展示**：ProviderDetail 新增 gender/heightCm/occupation（age 原有），详情页头部 meta 行展示「男/女 · N 岁 · Ncm · 职业 · 城市」；首页卡片暂不改展示（后端已返回字段，后续需要时直接取用）。Mock 构造点（mock-provider/mock-detail）与 ProviderDetail 快照构造点已全部补齐新字段。接口路由已拉取当日 OpenAPI 核对：申请查询/重提仍为 /provider-applications/me/（后端摘要中的 provider-application-me 为简写），无路由变更。括号平衡、UVue 样式约束扫描、模板标签平衡、类型构造点交叉核查和 `git diff --check` 通过。Android 真机待验证：用户编辑资料四项编辑/校验/保存回显、历史用户留空可保存、服务者资料四项编辑与用户资料同步、入驻申请四项必填校验与提交、被拒重提携带新字段、服务者详情页 meta 展示。
