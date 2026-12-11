# API 接口文档

> 基址 `http://127.0.0.1:18881`。字段以 `/docs` 为准。Web 开发打 `/api/...` 由 Vite 转到本端口。

## 1. 鉴权

| 谁 | 怎么过门 | 范围 |
|----|----------|------|
| 访客 | 无 JWT | `/public/*`、`POST /login`、`POST /refresh-token` |
| 学生/员工/管理员 | `Authorization: Bearer` | 业务前缀 |
| Dify 工具 | `X-Dify-Service-Key` | 仅工具白名单路径；通过后跳过权限码 |
| 刷新 | `POST /refresh-token` | 公开 |

登录：`POST /login` `{username,password}` → `accessToken`（默认约 120 分钟）。  
Admin 菜单：`GET /get-async-routes`。  
学生一批 `/ops/leaves|tickets|psych|assistant|...` 已登录即可（不卡细权限码），但本人数据隔离仍在。  
传他人 `student_id` → 403。

演示：`admin/admin123`、`emp_demo/emp1234`、`stu_demo_01/demo1234`。

## 2. 账号组织 `/system`

用户/角色/权限 CRUD；`GET /system/organizations` 支持 `as_tree`、`keyword`（Dify 可只读组织）。

## 3. 研判与 CRM `/crm`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET/POST | `/crm/rules` | 规则 |
| GET | `/crm/profiles` | 分页，可筛 match_result |
| POST | `/crm/profiles/evaluate` | 文本研判落库；text 最长约 20000 字；JWT 或工具 Key |
| POST | `/crm/attachments/extract` | txt/pdf，**3MB**；multipart `file` 或 JSON base64 |
| GET/POST | `/crm/leads` | 列表/新建；GET/POST 可进工具面 |
| POST | `/crm/leads/from-profile` | `{profile_id, owner_employee_id}` |
| PUT | `/crm/leads/{id}/status` | 改状态（非工具面删除/乱改） |
| GET/POST | `/crm/leads/{id}/follow-ups` | 跟进 |

evaluate 结论三态由服务端引擎产生，不是模型改枚举。

## 4. 客服 `/cs` 与公开 `/public`

Admin：知识/课程/活动/报名/会话 CRUD。`GET /cs/events` 可进工具面。

公开（无 JWT）：

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/public/knowledge/search` | 检索 |
| GET | `/public/chat/hints` | 常见问法提示 |
| GET | `/public/events` | 即将开始的活动 |
| POST | `/public/events/{eid}/register` | 报名 |
| POST | `/public/sessions` | 开访客会话 |
| POST | `/public/sessions/{id}/messages` | 访客对话，可 `?stream=true` SSE |

## 5. 综管学生 `/ops`

| 能力 | 路径 | 备注 |
|------|------|------|
| 日报 | GET/POST `/ops/daily-reports` | POST 可工具 |
| 待办 | GET `/ops/todos`；PUT `.../status` | GET 可工具 |
| 请假 | GET/POST `/ops/leaves`；PUT `.../approve` | 学生仅本人；创建/列表/审批可工具 |
| 成绩 | GET/POST `/ops/scores` | 学生只读本人 |
| 工单 | GET/POST `/ops/tickets`；PUT `/{id}` | **POST 不在 Dify 工具白名单** |
| 学生 | GET `/ops/students/me`；GET `/ops/students` | me=当前绑定；列表给员工 |
| 预警 | GET/POST `/ops/psych/alerts`；PUT `/{id}` | POST 危机落库 |
| 画像 | GET `/ops/psych/profiles/{student_id}` | days 默认 14，1–90 |
| 打卡 | POST `/ops/psych/checkins` | 不写预警 |
| 进度/DDL/海外/通知 | GET `/ops/progress` `/deadlines` `/overseas` `/notifications` | 学生范围本人 |
| 入职 | GET `/ops/onboarding` | |
| 学生对话桥 | POST `/ops/assistant/sessions/{id}/messages` | 注入 inputs；可 SSE |

## 6. 报告 `/report`

| 方法 | 路径 | 工具面 |
|------|------|--------|
| POST | `/report/generate` | 是 |
| GET | `/report/generations`、`/{id}` | 是 |
| GET | `/report/schedules` | **否** |

类型概念：customer_ops / daily_summary / weekly_summary / psych_weekly / complaint_weekly。

## 7. 员工助手 `/ops/employee-assistant`

JWT 员工。`assistant`：judge / enterprise / report。  
开会话、推消息（可 SSE）、历史、关闭、软删。数据 `employee_chat_*`，id 前缀 `emp_`。

## 8. 上传

`POST /upload` JWT，默认最大 **10MB**（与研判 3MB 不是同一条限制）。

## 9. Dify 工具白名单（机器钥匙能打的）

evaluate、extract、from-profile、leads GET/POST、daily-reports POST、todos GET、leaves GET/POST、leaves approve、tickets **仅 GET**、students GET、psych alerts GET/POST、psych profile GET、checkins POST、cs events GET、organizations GET、report generate/list/get。

公开检索/报名/访客会话不需要 Service Key（本来就公开）。  
不要把删除线索、报告定时配置当成工具。

## 10. 联调注意

- 401：先分 JWT 丢了还是 Key 错；Dify 可能把 401 说成 SSRF  
- 学生写操作再校验本人  
- 附件超限以后端 3MB 为准  
- 学生对话 `user` 为 `student:{username}`；访客为 `web:{session_id}`  
