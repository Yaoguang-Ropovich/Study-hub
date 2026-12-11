# Agent 详细设计文档

> 五个助手：**谁用、进哪、调哪些工具、知识从哪来、失败怎么说**。Prompt 全文不在这里重复。

## 1. 总原则

```text
前端 → FastAPI 会话桥 → Dify App
              │              ↓
              └──────── 工具 HTTP → 同一套业务 API → MySQL
```

- Dify 不存请假/报名/研判的权威行  
- 工具：`X-Dify-Service-Key`  
- 人的身份：JWT；学生写操作另注入 `inputs.student_id`  
- 工具失败不许谎称已办理  
- 容器打 API：`http://host.docker.internal:18881`  

## 2. 助手一览

| 编号 | 名称 | 主端 | 现网入口 | Dify 用户标识 |
|------|------|------|----------|----------------|
| 8.1 | 留学咨询客服 | Web 未登录 | `/chat` → `/public/sessions/*/messages` | `web:{session_id}`，inputs 空 |
| 8.2 | 客户研判 | Admin | `#/ai/chat` assistant=judge | 员工 JWT 会话桥 |
| 8.3 | 企业助手 | Admin | `#/ai/chat` enterprise | 同上 |
| 8.4 | 学生统一助手 | Web 登录 | `/chat` → `/ops/assistant/sessions/*/messages` | `student:{username}`，inputs 含 student_id |
| 8.5 | 智能报告 | Admin | `#/ai/chat` report | 员工 JWT 会话桥 |

员工三个助手共用 `#/ai/chat`，表 `employee_chat_*`。  
访客 8.1 用 `chat_session`。`#/cs/chat` 是访客运营账，不是 Dify Console。

本机 App Key 环境变量（只放 .env）：客服 / 学生 / 研判 / 企业 / 报告 各一把，外加 Service Key。

## 3. 8.1 客服

**意图**：公司、业务、政策、课程推荐、活动报名、FAQ、闲聊。  
**工具**：公开知识检索、活动列表/报名、会话；可留资建线索。  
**知识**：库内检索 + 可选 Dataset（不同步）。  
**失败**：不编学费/录取；报名失败说清。

## 4. 8.2 研判

**路径**：收资料 → 需要文件则 extract（txt/pdf ≤3MB）→ evaluate。  
**真相**：三态和分数在 FastAPI 引擎。≥80 无缺口 matched；高分缺经济等 → partial；低分或德国+初中 → not_matched。  
**口径**：每次发送新评价一行。  
**失败**：抽不出文本要说扫描件无字，不能硬匹配。

## 5. 8.3 企业

**写**：日报；请假审批（工具白名单含 approve）。  
**读**：待办、请假、工单列表、学生列表、活动、预警、组织、线索。都是现网 GET，不另起 AI 库。  
**不做**：NL2SQL；删除客户；把心理档案全表扔给模型（无 id 的 profiles 列表不进工具）。

## 6. 8.4 学生（含心理）

**身份**：`inputs.student_id` 由会话桥写入字符串，禁止听用户改学号，禁止默认 id=1。Console 手工聊必须声明该 Input 并发布，否则写工具应失败。  
**写工具**：请假创建/查询、预警创建、打卡、温和增值 `crm/leads`（`source_channel` 可标学生转化）。  
**不写**：`POST /ops/tickets` → 引导学生中心表单。  
**心理**：非危机可打卡；自伤/自杀意图必须先建预警再关怀；不诊断、不编急救电话；危机关增值。  
**失败**：任何写工具失败不得说已请假/已预警入库。

## 7. 8.5 报告

**工具**：generate / list / get。内容来自业务表汇总，不是空喊「本周很好」。定时配置不当工具。

## 8. 和 CRUD 项目差在哪（答辩一句）

页面负责展示和降级；Agent 负责用自然语言触发**同一批白名单 API**。要写清：每个意图对应哪条工具、失败如何降级、身份谁注入。
