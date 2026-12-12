# dindin-fi点）
Worker 当前是基础实现，未做生产级请求限流、验证码、邮箱验证、密码重置流程、会话设备列表/单设备撤销、管理员控制台、案件审核/恢复管理 API。
D1 的题目额度预留存在并发竞争窗口，需要独立压力测试与原子扣减复审；不要把当前版本视作已经证明可抵抗并发超额请求。
心跳是简化有效时长模型；扩展侧在面板打开、页面可见且近期有操作时发送心跳。后端通过较早活跃会话优先计时来减少跨端重复计时，但仍需多端并发测试。
浏览器端使用 localStorage 保存会话令牌，正式生产版应评估更安全的会话策略与 XSS 风险。
当前网站还没有隐私政策、服务条款、注销账号/导出数据、邮件验证和找回密码功能。
申诉记录可以提交，但管理员处理流程还未实现；不能声称已具备自动调查或自动恢复能力。
Worker 的 CORS 只允许 ALLOWED_ORIGIN 精确匹配的 Origin。请勿设置为 *。
当前 question/reserve 只预留额度，不调用 AI、不返回答案；AI 请求仍走 V1.18.4 原有扩展设置。
需由独立复审人员检查密码哈希、CORS、会话生命周期、D1 SQL、并发额度、隐私与安全策略后才能公开上线。
既有 D1 数据库迁移提示
如果之前已经执行过旧版 schema（question_requests 表尚无 status 列），需先对远端 D1 执行一次：

ALTER TABLE question_requests ADD COLUMN status TEXT NOT NULL DEFAULT 'completed' CHECK(status IN ('reserved','completed','cancelled'));
全新数据库只需执行更新后的 schema.sql，不要重复执行上面的 ALTER。迁移前请备份数据。

DeepSeek server-side proxy (V1.20.4)
Deploy the Worker and D1 first; do not put a real provider key in wrangler.toml, source code, screenshots, or the ZIP.
In the backend/ directory, run npx wrangler secret put DEEPSEEK_API_KEY and paste the key only into the Wrangler prompt. The default model is deepseek-chat; if you need another model, set DEEPSEEK_MODEL as a Worker secret or variable.
The extension must be logged in to the account API for /api/v1/ai/chat to be used. With a valid account API URL and token, the learning tools prefer this proxy and do not send the provider key from the extension.
The proxy validates input, reserves one daily question, enforces a best-effort per-account burst limit, and completes or attempts to cancel the reservation after the provider call. Upstream errors are intentionally not echoed to clients.
Until the Worker is deployed and the secret is configured, the proxy returns 503 AI_NOT_CONFIGURED. Local direct-key mode remains available for personal testing but does not enforce server-side quotas and must not be described as production VIP enforcement.
Before public launch, add production-grade distributed rate limiting, email verification/password reset/account deletion, privacy policy/terms, and live D1/Edge end-to-end tests. The included tests are local smoke tests only.sh-Study-helper-APP
Study helper
