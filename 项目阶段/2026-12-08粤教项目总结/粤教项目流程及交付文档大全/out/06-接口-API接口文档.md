# API 接口文档

## 1. 入口与身份

本地工作台为 `http://127.0.0.1:8018/`，OpenAPI 位于 `/docs`。下表路径含完整前缀。JSON 请求按请求模型校验，文件使用 multipart。受保护入口使用 Bearer 令牌。登录 JWT 有效 8 小时，员工/学生和管理角色从账号表读取。访客令牌有效 2 小时，学生服务令牌有效 600 秒。学生本人接口拒绝与令牌身份不同的学生 ID。

| 方法与路径 | 权限 | 输入与结果 |
|---|---|---|
| `POST /api/login` | 公开 | JSON `username, password` → `token, user` |
| `GET /api/me` | 登录 | 当前账号的 ID、姓名、身份、角色、部门与状态 |
| `POST /api/assessment` | 员工 | multipart `text` 或 `file`，两者均填时有效附件优先。返回 `answer, structured, conversation_id, message_id, file_name, file_id`。结构化字段为 `recommendation, singapore, germany, matched_points, missing_info, follow_up_questions` |

## 2. 客服与活动

| 方法与路径 | 权限 | 输入与结果 |
|---|---|---|
| `GET /api/courses` | 公开 | 可选查询参数 `keyword`，返回 `total, items`，含学费、学制 |
| `GET /api/events` | 公开 | 列出活动、余位、满员与过期标记 |
| `GET /api/events/{event_id}` | 公开 | 单个活动，找不到返回 404 |
| `POST /api/events/{event_id}/register` | **当前公开** | 查询参数 `customer_id` 必填。成功 `CREATED`，同一客户重复报名 `DUPLICATED`，满员 409 |
| `GET /api/registrations` | **当前公开** | 查询参数 `customer_id`，返回报名记录列表 |
| `POST /api/visitor/session` | 公开，按 IP 限流 | 创建匿名线索，返回 `token, token_type, expires_in, lead_id`。找不到可用负责人时 503 |
| `POST /api/chat` | 员工或访客 | JSON `text, conversation_id?, customer_id?`。首次会话 ID 可留空。访客的客户 ID 由服务端覆盖为其线索。返回 `answer, conversation_id, message_id, references`，可附 `choices, registration, degraded, degraded_reason` |

直接报名与列表的 `customer_id` 当前未绑定 JWT，直接报名事务也未检查活动时间。对话报名只匹配未开始活动。工作台活动卡片使用该直接入口，按访客会话返回的 ID 查询和报名。上线前应补身份绑定与过期校验。

## 3. 企业助手

| 方法与路径 | 权限 | 输入与结果 |
|---|---|---|
| `POST /api/employee/dify` | 员工 | JSON `query, conversation_id?`。Dify 用户由服务端账号推导。返回 `answer, conversation_id` |
| `POST /api/employee/NL2SQL` | 员工，按操作二次校验 | JSON `question?` 或 `command?`，`confirmed` 默认 false。普通写入先返回 `need_confirm` 和 `command`，确认时带原命令与 `confirmed:true`。多条候选可能返回 `need_selection`。查询参数 `reports_only=true` 只允许日报且日报写入可直接执行 |
| `GET /api/employee/insert` | 员工 | 查询参数 `question`、兼容参数 `inputs`，客户新增预览 |
| `GET /api/employee/directory` | 员工 | 查询参数 `name`，返回姓名、部门、联系方式 |
| `GET /api/employee/organization` | 员工 | 按部门分组的人员、角色和联系方式 |
| `GET /api/employee/pending-reminder` | 员工 | 通知服务的最新消息，加数据库中的当前待办记录与数量 |
| `GET /api/employee/execute_customer`、`/api/employee/execute_student`、`/api/employee/service_student`、`/api/employee/feedback_student` | 领导或管理员 | 兼容入口，查询参数 `question`，复用受控 NL2SQL 和相应表范围 |
| `GET /api/employee/daily-reports` | 页面公开，数据调用需员工 JWT | 日报页面，复用首页登录态及 `reports_only=true` |

`command` 的 `table` 只能选 `crm_lead, employee_daily_report, student_admin_service, student_feedback_ticket, student_score`，`action` 为 `SELECT, INSERT, UPDATE, DELETE`，实际允许的组合取决于角色和表。按角色生成参数化 SQL。企业聊天新增客户属于直接写入分支。

## 4. 学生与员工处理

以下「本人」接受学生 JWT 或绑定本人的短时学生服务令牌。可选 `student_id` 省略时使用当前身份。学生发起新一轮 Chatflow 需学生登录 JWT。

| 方法与路径 | 权限 | 输入与结果 |
|---|---|---|
| `POST /api/student/chat` | 学生登录 | JSON `message, conversation_id?` → `answer, conversation_id` |
| `GET /api/students/{student_id}/context` | 本人或员工 | 画像、风险、待办、下一节点、情绪趋势 |
| `POST /api/leave/apply` | 本人 | `start_time, end_time, reason, service_type?` → `service_id, status, approver_id, notified` |
| `GET /api/leave/mine` | 本人 | `student_id?, limit?`，默认 5，范围 1–20 |
| `POST /api/leave/{service_id}/approve` | 员工 | JSON `decision` 为已通过或已驳回，`comment?`。审批人取 JWT，返回状态、`op_id, student_notified` |
| `POST /api/psych/report` | 本人 | `message, emotion_tag?, emotion_score?, model_risk?` → `risk_level, alert_id, teacher_notified, crisis` |
| `GET /api/psych/alerts` | 员工 | 可选 `status, risk_level, limit`，默认 50，上限 200。高风险优先 |
| `POST /api/feedback/submit` | 本人 | `content, detail?, category?` → `ticket_id, status, op_id` |
| `GET /api/feedback/mine` | 本人 | `student_id?, limit?`，默认 5，范围 1–20 |
| `POST /api/feedback/{ticket_id}/resolve` | 员工 | 查询参数 `solution` 必填，`notify_student` 默认 true，`satisfaction?` 为 1–5，返回处理状态与通知结果 |
| `GET /api/academic/deadlines` | 本人 | `student_id?, days?`，默认 60，范围 1–365，返回节点与数据来源 |
| `POST /api/academic/reminders` | 本人 | JSON `item_name, due_at, advance_days?, student_id?`，页面提供常用提前天数，DAO 校验 0–30，接口默认 3（数值 0 也按默认值处理），返回提醒 ID 与触发时间 |
| `GET /api/progress` | 本人 | 文书、院校、签证分阶段进度，返回 `source`，本地回退可附 `fallback_reason` |
| `POST /api/life/ask` | 本人 | JSON `question, country?, top_k?`，国家枚举 SG/DE/CN，当前返回本地答复及 `fallback` |
| `POST /api/upsell/recommend` | 本人 | `message, intent?` → 意向、置信度、推荐、`should_push` |
| `POST /api/upsell/intent` | 本人 | `intent?, confidence?, message?, should_push?` → 意向记录 ID |
| `GET /api/upsell/optout` | 本人 | 写入退订记录，返回 `intent_id, should_push:false` |

## 5. 报告与语音

| 方法与路径 | 权限 | 输入与结果 |
|---|---|---|
| `GET /api/reports/{kind}` | 领导/管理员 | `kind` 为 `customers, daily, weekly, mood_weekly, feedback_weekly`。可选 `anchor=YYYY-MM-DD`，返回周期、指标、摘要和 `summary_status` |
| `GET /api/reports/history` | 领导/管理员 | `kind?`、`limit?`，默认 30，范围 1–100，返回已落库快照 |
| `GET /api/voice/capabilities` | 公开 | STT 可用状态、HTTPS 配置、音频上限 |
| `GET /api/voice/cert`、`/api/voice/cert/status` | 公开 | 本地根证书公有文件、生成状态和证书信息 |
| `GET /api/voice/demo` | 页面公开 | 兼容语音演示页 |
| `POST /api/voice/transcribe` | **当前公开** | multipart `file`，需要已配置 STT，文件上限 10 MiB，返回文字 |
| `POST /api/voice/process` | 员工 | JSON `text, mode?, conversation_id?`，模式为 `dify, daily, insert`，处理识别后的文字 |

通知服务独立监听 18781。它提供 `POST /api/pending/check`、`POST /api/pending/publish`、`GET /api/pending/latest`。仅前两个入口在设置 `PENDING_TOKEN` 时校验 `X-Notice-Token`，`latest` 当前无认证。

## 6. 常见错误与业务回执

401 表示需要登录或令牌已失效，403 表示身份或权限不符，422 表示字段约束不符。访客限流返回 429。Dify 调用失败或超时通常映射 502/504，缺配置可返回 503。客服一般问答可回退并返回 `degraded:true`。对话报名失败可能仍是 HTTP 200，验收以 `registration` 和业务回执为准。报告摘要失败时仍可能返回指标和 `summary_status:degraded`。
