# Agent 详细设计文档

FastAPI 接收浏览器请求，完成鉴权，再根据模块使用对应的 Dify 应用密钥。模型负责理解或生成，报名、业务写入、权限判定及报表指标由后端执行。当前检出的应用 DSL 只有智能报告。研判、客服、企业、学生的应用配置需在目标 Dify 工作区核验。

## 1. 应用与调用契约

| 应用 | 业务入口 | 实际调用与返回 | 首选密钥变量 |
|---|---|---|---|
| 客户研判 | `POST /api/assessment` | `files/upload` 后调用 `chat-messages`，从六段文本提取展示字段 | `EDU_DIFY_ASSESSMENT_KEY` |
| 客服 Agent | `POST /api/chat` | `chat-messages`，透传会话 ID，返回回答、引用及本地报名回执 | `EDU_DIFY_CUSTOMER_KEY` |
| 企业智能助手 | `POST /api/employee/dify` | `chat-messages` 加会话变量读取，处理 `business_route` | `EDU_DIFY_EMPLOYEE_KEY` |
| 学生智能助手 | `POST /api/student/chat` | 当前代码使用 `chat-messages`，部署应用需要兼容 Chatflow 接口 | `EDU_DIFY_STUDENT_KEY` |
| 智能报告 | `GET /api/reports/{kind}` | `workflows/run`，校验 `data.outputs.result`，报告摘要与本地指标合并 | `EDU_DIFY_REPORT_KEY` |

五个应用共用 `EDU_DIFY_BASE_URL`。旧环境变量仍有回退，其中客服和企业都兼容 `DIFY_API_KEY`。联调时逐项验证密钥对应应用。Dify 的 `user` 由服务端生成，登录用户为 `account-用户ID`，访客使用会话标识。

## 2. 客户研判

员工提供文本或附件，文本包装为 UTF-8 `customer_info.txt`。同一员工标识用于上传和对话。Chatflow 需配置文件输入 `file`，后端发送固定研判问题，解析「推荐结论、新加坡项目、中德项目、命中要点、缺失信息、建议追问」六段。标签缺失时对应字段为空，完整回答仍返回。两次上游调用均采用连接 5 秒、读取 120 秒的配置。研判规则根据项目材料配置为 Prompt，仓库未实现本地评分引擎、OCR 或研判结果自动转线索。员工在展示页查看资料缺口并人工决定跟进。

## 3. 客服

访客会话先创建匿名线索，咨询记录及首次匹配到的联系方式归入该线索。FastAPI 查询课程、活动，将内容序列化为 `course_data`、`event_data` 注入客服 Chatflow。项目配置列出企业信息、政策指南、新加坡、中德和 FAQ 资料，实际 Dataset 绑定及分段参数需要在发布环境核验。

报名关键词先由后端识别，咨询「怎么报名」与取消表达不触发报名。按编号、全名、关键词匹配尚未开始的活动。不能唯一定位时返回可选场次，确定场次后由数据库事务处理，回执以报名记录为准。普通咨询的 Dify 连接/读取超时为 5/30 秒，捕获上游 HTTP 异常后改用实时目录和本地规则，附 `degraded` 和原因。

## 4. 企业助手

两个固定待办问题直接查库。其余问题发送 `routing_request_id`，业务占位回答出现后读取会话变量 `business_route`。变量的 `request_id` 必须匹配本轮，再按 `clarify`、`lookup_contact`、`nl2sql` 分支处理。新人指南按项目配置仅绑定企业应用的入职问答。企业 Chatflow 的读取超时为 90 秒，独立 NL2SQL 可调用 DeepSeek 生成结构化命令，客户端超时设为 30 秒。

`SQLCommand` 把模型输出限定成业务表、动作与字段，`dao/company_sql.py` 按账号构造参数化 SQL。独立 NL2SQL 页面普通写操作先预览再确认。企业对话中的新增客户可直接写入，其余写入引导到可核对的业务操作。日报专用模式在通过权限检查后可直接执行写入。

## 5. 学生助手

学生登录发起对话。FastAPI 从账号推导 `student_id, student_name, country`，并输入 `channel`、有效 10 分钟的 `auth_token`。Dify HTTP 节点将后者作为 Bearer 发往 `host.docker.internal:8018`。学生可用工具由接口依赖决定，包括本人画像、请假、情绪、反馈、教务、进度、生活问答、升学意向与退订。请假审批、查看预警、反馈处理属于员工接口。学生 ID 的最终决定权在 FastAPI，Chatflow 变量无法覆盖。

生活问答当前由本地文案提供，外部进度/教务失败可回退本地表。情绪上报命中程序内危机规则或模型给出高风险时进入预警路径，教师作后续判断。升学推荐是独立接口，其 DAO 当前未根据心理预警或历史退订自动拦截。

## 6. 智能报告

FastAPI 先计算 `start, end_exclusive, metrics`，作为 `context_json` 传给报告 Workflow。仓库 DSL 按 `action` 分五个 LLM 分支，经代码节点规范化、变量聚合后返回 `result`。模型只生成文本摘要。Dify 缺配置、不可达或回包不符时仍返回已算出的指标，并显示摘要降级。定时或手工执行 worker 才写历史快照。

## 7. 工具结果与排障

调用需区分三层结果：Dify 节点执行、FastAPI HTTP 状态、业务回执或数据库状态。请假核对 `service_id` 和待审批记录，报名核对 `registration.code` 与名单，通知核对 `notified`。工具超时后先查现有记录再决定是否重复提交。当前客服有本地应答，学生工作台可直达业务表单，报告指标可独立返回。各应用统一的端到端追踪和能力评测尚未实现。
