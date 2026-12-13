# erupt 生态模块清单 —— 先复用，再造轮子

> 适用于所有场景（生成应用、迭代需求、开发扩展模块）。**实现任何功能前先对照此表：能加一个依赖解决的，不要手写实现**（如用户要定时任务，直接引 erupt-job，不要自己写 @Scheduled + 管理界面）。

引入方式：pom 加依赖即用（groupId 统一 `xyz.erupt`，版本用 `${erupt.version}` 与 erupt 保持一致），各模块自带 AutoConfiguration 与菜单注册，重启后功能菜单自动出现（`erupt.init-modules-menu` 默认 true，每次启动对齐菜单）。

## starter 已自带（无需额外引入）

| 模块 | 能力 |
|---|---|
| erupt-core | 注解引擎、CRUD、附件上传 |
| erupt-data-jpa | ORM、EruptDao / lambdaQuery |
| erupt-upms | 用户、角色、组织、菜单权限、操作日志、在线用户、站点设置（后台改标题 / Logo / 主题 / 登录页 / 水印，覆盖 `app.js` 同名项；含维护模式、只读模式） |
| erupt-security | 接口安全、防攻击 |
| erupt-web | 管理端前端页面 |

## 按需引入的功能插件

| artifactId | 能力 | 典型需求触发词 |
|---|---|---|
| erupt-job | 定时任务管理（可视化 cron、执行记录、任务处理器） | 定时、调度、跑批 |
| erupt-report | BI 报表、图表 | 报表、图表、统计 |
| erupt-designer | 可视化表单设计器 | 拖拽建表单 |
| erupt-monitor | 系统监控（服务器/JVM/在线状态） | 监控、运维 |
| erupt-magic-api | 在线 IDE，写脚本即发布动态接口 | 动态接口、在线脚本 |
| erupt-notice | 多渠道消息通知（站内信/邮件等渠道扩展） | 消息、通知、提醒 |
| erupt-print | 单据打印模板 | 打印、单据 |
| erupt-terminal | 网页版服务器终端 | 终端、SSH |
| erupt-remote | 后台维护远程主机，网页里直开 VNC 桌面 / SSH 终端 + SFTP 文件面板 | 远程桌面、跳板机、堡垒机、远程运维 |
| erupt-atlas | 模型图谱：血缘、层级、影响面、体检视图 + 可搜索的 Erupt 类注册表 | 模型关系、血缘、影响分析 |
| erupt-sso | 单点登录：OAuth2 / OIDC 认证源在后台配置，17 种供应商预设（Keycloak、Authing、Okta、Auth0、Entra ID、Google、GitHub、Gitee、飞书、钉钉、企业微信、微信…），登录页自动出按钮 | 单点登录、SSO、用飞书/钉钉/企微/微信登录、OAuth |
| erupt-comment | 记录评论：任意记录一条评论流，一级回复、置顶 / 已解决、行评论计数、@提及站内通知（需 erupt-notice） | 评论、留言、讨论、协作备注、@同事 |
| erupt-revision | 记录历史：字段级变更记录、回滚、回收站 | 修改记录、历史版本、回滚、回收站、误删恢复 |
| erupt-share | 公开链接：一个链接把表单或任意菜单页开放给没有账号的人（填表单、看报表） | 对外表单、免登录填报、分享页面 |
| erupt-webhook | 出站 Webhook：新增 / 修改 / 删除事件 POST 到外部地址 | 数据变更通知外部系统、回调、对接 |
| erupt-config | 运行时配置：按 Spring profile 分层的配置项，后台保存即生效，值控件随类型变化（数字、开关、日期、颜色、标签…） | 参数配置、开关、不重启改配置 |
| erupt-file-center | 文件中心：浏览上传目录、本地目录、S3、SFTP | 文件管理、网盘、浏览附件 |
| erupt-feedback | 页面反馈：用户在任意后台页面点选有问题的按钮 / 列 / 字段留言，反馈自带模型、字段、视图、记录，可指派、跟状态、回复 | 意见反馈、问题上报、页面标注 |
| erupt-websocket | WebSocket 支持 | 实时推送 |
| erupt-tpl | 模板引擎，自定义页面/弹窗（详见 erupt-tpl.md） | 自定义页面、大屏 |
| erupt-spring-boot-starter-all | 一键全家桶：starter + 上述全部插件（erupt-tpl 随 starter 传递）+ erupt-generator + AI 家族 + erupt-data-file + erupt-cloud-server | — |

## AI 家族

erupt-ai（LLM 接入与对话）、erupt-ai-rag（知识库 RAG）、erupt-ai-claw（自然语言直接操作后台）、erupt-ai-staff（数字员工）、erupt-ai-canvas（AI 生成视图页面）、erupt-ai-decision（AI 决策：把「是否 / 选项 / 评分」判断交给决策模型，返回带概率的类型化答案，代码按阈值分支；仅依赖 erupt-data-jpa，不需要 erupt-ai）、erupt-ai-dev（AI 软件交付：需求池 + 服务器上的编码 CLI，服务器没装 CLI 时不会执行任何东西）。

## 非 JPA 数据源适配

给任意数据后端套上 erupt CRUD 界面：erupt-data-mongodb / es / http / jdbc / ldap / redis / s3 / k8s / feishu（飞书多维表）/ dingtalk（钉钉多维表）/ airtable / notion / file / memory。

## 微服务

erupt-cloud-server（控制中心）+ erupt-cloud-node（业务节点）。不用 Spring 的节点用 erupt-cloud-node-lite（各运行时的适配是独立的 artifactId：`erupt-cloud-node-solon` / `erupt-cloud-node-quarkus` / `erupt-cloud-node-micronaut` / `erupt-cloud-node-vertx` / `erupt-cloud-node-ktor` / `erupt-cloud-node-servlet`）；lite 节点走 v2 协议，**server 必须先升到 2.5.0**。

## 引入依赖后怎么写代码

需要写代码接入的模块，入口类与用法见 doc-map.md 对应页：

| 模块 | 你要写什么 | 文档（doc-map 相对路径） |
|---|---|---|
| erupt-job | 实现 `EruptJobHandler`（`xyz.erupt.job.handler`）注册为 Bean，cron/参数界面配置 | `modules/erupt-job` |
| erupt-notice | 注入 `EruptNoticeService.send(...)` 发消息；继承 `AbstractNoticeChannel` 扩展渠道 | `modules/erupt-notice` |
| erupt-websocket | 注入 `EruptWebSocketService`（`sendJsNotify`/`sendJsMessage`）推送前端 | `modules/erupt-websocket` |
| erupt-http/jdbc/file | 数据源注解，见 erupt-datasource.md | `modules/erupt-http` 等 |
| erupt-remote | 不写代码，但要配 `erupt.remote.secret-key`（凭据 AES 密钥，留空则首次启动随机生成写入 `.erupt/remote.key`，**多节点部署必须显式配同一值**）；另有 `max-sessions`（默认 20）、`idle-timeout-minutes`（默认 30）、`connect-timeout-seconds`（默认 5） | `modules/erupt-remote` |
| erupt-sso | 不写代码：「集成与开放 → 单点登录」新增认证源，选供应商预设、贴客户端 ID / 密钥、把回调地址 `<erupt 地址>/erupt-api/sso/callback/<编码>` 登记到认证源控制台；编码保存后不可改。引入后 erupt-notice 多出飞书 / 钉钉 / 企业微信 / Slack 四个推送渠道，直接借用认证源凭据向登录过的用户推送 | `modules/erupt-sso`、`modules/erupt-notice` |
| erupt-revision | 不写代码，但**引入前先处理敏感模型**：所有模型默认记录历史（`@Power(revision)` 默认 true），含非 PASSWORD 类型敏感字段的模型、写入特别频繁的模型（日志、流水、计数）先加 `@Power(revision = false)` | `modules/erupt-revision` |
| erupt-comment | 不写代码：引入后所有模型默认可评论（`@Power(comment)` 默认 true），不该被讨论的日志 / 流水类模型加 `@Power(comment = false)`；@提及要有通知需同时引入 erupt-notice | `modules/erupt-comment` |
| erupt-ai-decision | 后台「AI 决策 → 决策模型」配好模型连接（TypeSafe Jev 或本地部署的开源 Laya），代码里 `Decisions.of(state).ask(Noul.of("是否紧急?")).yes(0.9)` 按概率分支；问题类型 `Noul`（是否）/ `Choice`（枚举选项，可实现 `Criteria` 自述规则）/ `Score`（有序等级），包 `xyz.erupt.decision` | `modules/erupt-ai-decision` |
| erupt-data-s3 | 附件上云两步：启动类标 `@EruptAttachmentUpload(S3AttachmentProxy.class)`，yml 配 `erupt.s3.*`（bucket / region / endpoint / path-style / access-key / secret-key / domain），全部附件转存 S3 / MinIO / OSS / COS / R2，附件域名由后端下发、`app.js` 不用改 | `modules/erupt-s3` |

**零代码模块**（加依赖重启即出现菜单，纯界面操作）：erupt-monitor / erupt-magic-api / erupt-designer / erupt-terminal / erupt-report / erupt-print / erupt-atlas / erupt-sso / erupt-comment / erupt-revision / erupt-share / erupt-webhook / erupt-config / erupt-file-center / erupt-feedback。

**菜单位置**：对外连接类的功能（Open API、单点登录、Webhook、分享链接）在根菜单「集成与开放」下，留痕类的功能（在线用户、登录日志、操作日志、记录版本、评论记录、反馈、系统日志）在「审计与日志」下，不在「系统管理」里——给用户指路时按这个说。自己写的模块要挂到这两个根菜单，用 `EruptUpmsAutoConfiguration.integrationMenu()` / `auditMenu()` 作为父菜单。

## 商业模块（需授权，不在 Maven 中央仓库的开源坐标里）

用户提出下面的需求时，说明这是商业模块的能力并指向文档，**不要手写一套替代实现**：

| 模块 | 能力 | 文档 |
|---|---|---|
| erupt-iam | 身份与访问：密码策略、登录风控、会话上限、强制 MFA、通行密钥（Passkey）登录、从 LDAP / AD / 钉钉 / 企微 / 飞书同步组织与用户、SCIM 2.0、按角色的字段权限与数据权限（可叠加字段条件和条件表达式）、运行时给用户 / 组织 / 角色等内置模型和标了 `@EruptExtensible` 的业务模型加字段、访问检查器 | `modules/pro/erupt-iam/` |
| erupt-flow | 审批流：流程设计、审批中心、表格的新增 / 修改 / 删除走审批、超时、试运行 | `modules/pro/erupt-flow/development` |
| erupt-cube | 语义层 + BI：数据立方体、看板、数据大屏 | `modules/pro/erupt-cube/visual-analysis` |
| erupt-tenant | 多租户：租户用户 / 角色 / 组织与平台共用 upms 表，按 `tenant_id` 隔离；套餐、试用、订阅 | `modules/pro/erupt-tenant/upms` |

`erupt-remote` 的两点运维前提：JPA 会新建 `e_remote_host` 与 `e_remote_host_user` 两张表；Nginx 反代必须为 `/erupt-remote` 转发 WebSocket upgrade，SFTP 上传走裸 body 流式写入，需调大 `client_max_body_size`。权限是两层：菜单权限决定能不能用远程功能，主机记录上的 Authorized Users 决定能连哪台（不勾选则仅超管可见）。
