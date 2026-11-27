# Apple 登录（iOS）· 客户端实现与联调说明

> 客户端已按 OpenAPI `POST /api/v1/auth/apple/login/` 完成 iOS 端 Apple 登录接入（2026-11-23）。本文记录实现契约、已知限制与联调配合事项。

## 一、客户端已实现的流程

1. 登录页「通过 Apple 登录」仅在 iOS 展示（Android/其它端隐藏；后端接口亦仅支持 iOS App）。
2. 调用 uni-app x 内置 OAuth（`uni.login({ provider: 'apple' })`，manifest `app-ios` 已启用 `uni-oauth.apple`）拉起系统 Apple 授权，取得 `identity_token`（必填）、`authorization_code`（可选，仅审计）、`user`（Apple 用户唯一标识，仅首次授权返回）。
3. 每次登录前生成一次性 `nonce`，提交后端：
   POST /api/v1/auth/apple/login/
   Body: {"identity_token":"...","nonce":"faceto-apple-...","authorization_code":"...","referral_context":{...}}
4. 按 `TokenPairResponse` 建立会话；`requires_phone_binding=true` 时进入绑定手机号页（与微信登录一致），随后同步身份/申请状态进入首页。

## 二、⚠ nonce 校验限制（需后端配合确认）

uni-app x 内置 Apple 登录（uni-oauth 模块）**不支持向 Apple SDK 传入自定义 nonce，也不会返回 nonce**；因此 Apple 签发的 `identity_token` 中**不含客户端提交的 nonce 声明**。客户端只能把生成的 nonce 放在请求体里。

请后端在验证时选择其一：
1. **推荐（当前可联调）**：`nonce` 改为可选或仅做审计留痕；安全性依赖对 identity_token 的签名、`iss=apple`、`aud=Bundle ID`、`exp`、`sub` 的标准校验（后端本就验证 identity_token 与 Bundle ID，不信任客户端身份）；
2. 若要求严格 nonce 防重放：前端需要自研 UTS 原生模块（AuthenticationServices，支持传入 nonce 并回传），需重新制作 iOS 自定义基座/云打包，开发成本更高，确认后可做。

如后端坚持校验 nonce 声明，当前链路登录会失败（token 无 nonce claim），请优先按方案 1 调整。

## 三、Apple 开发者与打包配置（用户侧操作清单）

1. Apple Developer 后台：App ID 开启 **Sign in with Apple** 能力；更新/重签描述文件（Provisioning Profile 需包含该能力）。
2. Bundle ID 与后端校验的 audience 保持一致（后端验证 identity_token 的 aud = App Bundle ID）。
3. HBuilderX 云打包或自定义调试基座需勾选「登录鉴权 → Apple 登录」（manifest `app-ios.distribute.modules.uni-oauth.apple` 已配置）；**改动模块后需重新制作自定义基座/重新云打包**（iOS 端）。
4. 真机需登录有效 Apple ID；首次授权系统弹窗可返回姓名/邮箱（仅首次），本客户端当前不采集，仅用 identity_token 建会话。

## 四、验收清单（iOS 真机，当前全部“未验证”）

| 场景 | 预期 |
|---|---|
| iOS 登录页 | 显示「通过 Apple 登录」按钮；Android 不显示 |
| 点击 Apple 登录 | 拉起系统 Apple 授权弹窗 |
| 取消授权 | 提示授权失败/取消，停留在登录页 |
| 授权成功（老用户） | 直接登录进入首页 |
| 授权成功（新用户，未绑手机号） | 进入绑定手机号页，绑定后登录成功 |
| 授权成功（新用户，已选身份逻辑） | 按 requires_identity_selection 走既有流程 |
| 后端 nonce 校验 | 按第二节方案 1 放宽后可成功；严格校验会失败 |
| Android 端点击 | 不显示入口（若旧包仍显示，点击提示仅支持 iOS） |
