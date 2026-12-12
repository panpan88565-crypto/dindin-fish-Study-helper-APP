# 更新日志

## V1.20.5 — 错误分类与追踪增强版
- 顶层请求处理为每次请求生成 `X-Request-ID`，便于定位客户端报告的问题。
- 输入解析异常统一返回 HTTP 400，并提供稳定错误码 `INVALID_REQUEST`；未预期服务端异常返回通用 HTTP 500 与 `INTERNAL_ERROR`。
- 服务端仅记录请求追踪 ID 和异常类型，不向客户端返回堆栈、SQL 错误、密钥或原始异常内容，也不把请求正文写入日志。
- 增加错误边界回归静态检查。
- 注意：此改动不代表 Worker 已部署，也不代表 D1 schema 已与现有数据库完成迁移；部署前仍须按部署文档核对数据库结构。

## V1.20.3 — 审查后续修复版
- 网页端结束学习会话时清理心跳定时器，避免退出/切后台后定时器继续空转。
- 网页端在连续 90 秒无操作后结束学习会话；恢复操作时可重新启动会话，避免把较长空闲时间计入有效学习时长。
- 网页端与扩展弹窗在 VIP 日卡题目额度无限制时，统一显示“无限制”，不再显示 `null`。
- 后端拒绝数组、字符串、数字、`null` 等非 JSON 对象请求体，减少异常输入导致的内部错误。
- 删除弹窗中没有对应 HTML 容器的孤儿 CSS 选择器。
- 新增回归检查；版本号更新至 1.20.3。

**仍未解决/尚未验证：** AI 请求仍直接使用扩展本地保存的服务商密钥；没有 Cloudflare Worker AI 代理或服务端 VIP 功能授权。未执行真实 Edge 实机测试、Cloudflare D1 并发集成测试、登录/注册压力测试或微软上架审核。当前自动化测试仅为 Node.js 单元/静态烟雾测试。

## V1.20.1 — 安全与额度修复预备版
- 题目额度预留改为数据库原子条件更新，避免并发请求越过题目数量上限；并修正 reserve 路由未传入 env 的问题。
- 学习心跳增加前端防重入与服务端时间戳 compare-and-swap，重复心跳不再重复计时。
- 请求 JSON 读取同时检查声明长度和实际读取后的 UTF-8 字节数。
- 管理接口 CORS 预检允许 `X-Admin-Key` 请求头（实际管理员密钥仍必须保密，不建议从公开网页直接调用）。
- 申诉接口增加待处理案件检查和 24 小时重复提交冷却。
- 日卡无限制额度在扩展弹窗、内容面板和网页控制台中显示为“无限制”。
- 每日演示额度日期统一使用 UTC；重置时间返回标准 ISO 8601。
- 移除学习工具箱仅靠前端 DOM 禁用选项的 VIP 假限制，并明确标注服务端 VIP 权限代理尚未实现。
- 检查并修正测试对异步额度计算的调用方式。

**限制说明：** 该版本尚未接入服务端 AI 代理；因此不能宣称已实现服务端 VIP 强制授权。Cloudflare D1 并发/事务行为仍需在真实部署环境中做集成测试。

# 更新日志

## V1.19.0（统一账号基础接入版，微软 Edge/Chromium 扩展）
- 版本号升级至 1.19.0；保留 V1.18.4 原有 Q 版猫娘鱼互动和 AI 设置。
- 扩展弹窗新增统一账号注册/登录、退出、额度刷新与等级/会员/每日额度展示。
- 扩展保存账号 API 地址与会话令牌到 `chrome.storage.local`；请求账号 API 时按需申请指定域名权限。
- AI 图片识题在已配置账号服务时，必须登录并由后端预留题目额度；AI 成功后确认任务，失败时尝试取消预留。
- 学习面板打开且页面可见、有近期操作时，扩展通过 service worker 与后端同步学习会话和每日有效时长。
- 后端新增题目额度预留、完成、取消状态；失败任务取消时回退预留题目数。
- 保留 website/ 与 backend/，用于统一账号网页端、Cloudflare Worker 和 D1 数据库的后续部署。

## V1.18.4
- Q 版猫娘鱼细节优化；保留原有动画与 AI 图片识题功能。

## 注意
- 统一账号功能需要先部署 `backend/`、创建并初始化 D1 数据库，再在 Edge 扩展弹窗填写 Worker API 地址并注册/登录。
- 本 ZIP 不代表后端已部署或账号服务已上线；未完成 Edge 实机端到端测试、并发额度压力测试和安全审查。

## V1.19.1
- 首次成功注册自动赠送一张24小时VIP体验日卡。
- 服务端D1以user_id主键限制每个账号仅一张；注册、发卡和审计日志同批写入。
- 账号状态返回日卡状态、到期时间和剩余秒数；到期按服务器时间自动失效。
- VIP期间跳过普通每日时长与题目额度限制，仍受安全、速率和成本保护。
- 发布前需完成隐私政策、用户数据披露、权限审查、服务端部署和端到端测试。


## V1.20.0（学习工具箱预备版；支付链路暂缓）
- 新增独立学习工具箱页面：导入 TXT/Markdown、粘贴材料、生成课堂笔记/要点总结/复习提纲/知识闪卡/练习题草稿。
- 若用户已在设置中配置兼容 Chat Completions 的 AI 服务，则可调用该服务；否则提供明确标注的本地基础文本整理，不冒充深度 AI 总结。
- 支持本机保存最近 100 条学习结果、复制和导出 TXT。
- 暂未接入充值、订单、自动续费或支付 API；会员权益显示仅作提示，VIP功能的强制授权必须由服务端再次校验后才能正式开放。
- 上传材料目前仅支持 TXT/Markdown，不支持直接解析 PDF/Word，也不自动录制网页音视频。


## V1.20.2（审查尾项修复）
- 将 content.js 的 `panel` 声明提前，避免异步会话回调在面板引用初始化前访问变量。
- 明确提示未登录本地演示额度与登录后服务器额度可能不同。
- 确认 `icons/16.png`、`icons/48.png`、`icons/128.png` 存在，且 `tests/quota.test.mjs` 与 `backend/worker.js` 的相对路径匹配。
- 仍未接入服务端 AI 代理；AI 密钥仍保存在扩展本地存储中，会员权限尚未由服务端强制校验。

## V1.20.4
- Added authenticated Cloudflare Worker `/api/v1/ai/chat` proxy using the `DEEPSEEK_API_KEY` Worker secret; provider keys and arbitrary upstream URLs are not accepted from clients.
- Proxy validates text/mode, applies a per-account burst guard, reserves one daily question, and completes or attempts to cancel the reservation after the upstream result.
- Learning tools prefer server proxy when an account API URL and login token are present; direct local-key mode remains an explicitly non-production fallback.
- Added deployment instructions and smoke tests. Live deployment and real DeepSeek requests remain unverified.
