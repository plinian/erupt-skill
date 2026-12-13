# 官方文档地图（细节的单一事实源）

本 skill 的本地 reference 只保留**决策规则**和**实测踩过的坑**——这两样官方文档没有。API 全量属性、完整示例、逐字段说明一律以 erupt 官方文档为准（随 erupt 发版更新，不在本地留快照以免漂移）。

## 怎么读官方文档

**官网 https://docs.erupt.xyz 是 VitePress 静态站点（SSG），正文直接在 HTML 里，WebFetch 即可完整抓取**，优先访问官网：

```
基址：https://docs.erupt.xyz/en/<相对路径>
```

注意：语言前缀 `en`/`zh` 必须带（根路径下没有页面），路径末尾**不加 `.html`**。中文版把 `/en/` 换成 `/zh/`。下表给相对路径。

兜底（官网不可达时）：读 GitHub raw markdown 源文件 `https://raw.githubusercontent.com/erupts/erupt-docs/main/en/<相对路径>.md`。

## 相对路径速查

### 核心机制（advanced/）
| 主题 | 相对路径 |
|---|---|
| 自定义数据源 IEruptDataService / EruptBeanDataService | `advanced/custom-datasource` |
| DataProxy 总览与全部钩子 | `advanced/data-proxy` |
| 列表加载 DataProxy（beforeFetch/afterFetch/表格钩子） | `advanced/data-proxy-table` |
| 列表底部合计行 | `advanced/extra-row` |
| Excel 导入导出钩子 | `advanced/data-proxy-excel` |
| CRUD 拦截钩子（含 `EruptModifyGate`：在写入到达表之前接管新增 / 修改 / 删除） | `advanced/data-proxy-crud` |
| 校验钩子（含服务端强制校验声明的限制、一次报告所有不通过字段的 `R.errors`、`EruptFieldException`） | `advanced/data-proxy-validate` |
| FORM 单行表单视图 | `advanced/form-view` |
| 权限与数据权限（含字段级 `FieldPowerHandler` / 行级 `RowPowerHandler` 扩展点） | `advanced/auth` |
| OpenAPI 对外接口 | `advanced/open-api` |
| 自定义 REST 接口挂权限（含批量读取 `POST /data/batch/{erupt}`） | `advanced/rest-api` |
| 附件上传 / 云存储代理 | `advanced/upload` |
| Spring 事件监听 | `advanced/event-listener` |
| WebSocket 前端推送 | `advanced/frontend-notify` |
| 自定义登录页 / SSO | `advanced/custom-login-page` |
| 虚拟字段 | `advanced/virtual-field` |
| 软删除 | `advanced/soft-delete` |
| EruptDao 用法 | `advanced/erupt-dao`、`advanced/erupt-dao-lambda` |

### 注解（annotation/）
`annotation/erupt`、`annotation/erupt-field`、`annotation/edit`、`annotation/view`、`annotation/power`、`annotation/search`、`annotation/filter`、`annotation/tree`、`annotation/link-tree`、`annotation/drill`、`annotation/row-operation`、`annotation/on-change`、`annotation/dynamic`、`annotation/drag-sort`、`annotation/layout`、`annotation/form-steps`（分步表单）、`annotation/order-by`、`annotation/vis`（卡片 / 看板 / 甘特 / 日历 / 时间线 / 地图，含用户自存视图）、`annotation/vis-sheet`（SHEET 表格编辑视图）、`annotation/vis-matrix`（MATRIX 矩阵视图）、`annotation/vis-tpl`、`annotation/erupt-scope`（顶栏范围选择）

### 字段类型（field-types/）
每种 EditType 一页，总览在 `field-types/index`；`field-types/auto`（不写 type 时按 Java 类型推断的完整规则）；具体如 `field-types/choice`（含服务端选项校验、子表行依赖主表单字段的 `ChoiceType.PARENT`）、`field-types/date`、`field-types/tags`（含绑定 `String[]` / `List<String>`）、`field-types/reference-table`、`field-types/attachment`、`field-types/tab-table-add`、`field-types/button`、`field-types/textarea`（含 @提及）、`field-types/auto-complete`、`field-types/boolean`（`@BoolType(type)` 开关 / 单选）、`field-types/icon`（图标选择）、`field-types/key-value`（键值对）、`field-types/transfer`（多对多穿梭框）、`field-types/multi-choice`（含穿梭框模式）等。

### 模块用法（modules/）
每个模块一页，总览在 `modules/index`；常用：`modules/erupt-job`、`modules/erupt-notice`（含借用 SSO 认证源的飞书 / 钉钉 / 企微 / Slack 推送渠道）、`modules/erupt-websocket`、`modules/erupt-http`、`modules/erupt-jdbc`、`modules/erupt-file`、`modules/erupt-upms`、`modules/erupt-upms/user`（登录校验链、MFA、登录锁定、锁屏、`LoginPolicy` 登录策略、重置密码 / MFA 的按钮权限、分级管理员 `UpmsAdminScope`）、`modules/erupt-upms/menu`（模块菜单自动维护、菜单类型、TABS 标签页菜单、菜单值参数 `Model?vis=board`）、`modules/erupt-upms/org-post`（按角色的数据范围、写入时同样校验）、`modules/erupt-upms/site-setting`（站点设置、维护模式、只读模式）、`modules/erupt-sso`（单点登录、供应商预设）、`modules/erupt-comment`（记录评论）、`modules/erupt-revision`（记录历史与回收站）、`modules/erupt-share`（公开链接）、`modules/erupt-webhook`（出站 Webhook）、`modules/erupt-config`（运行时配置）、`modules/erupt-file-center`（文件中心）、`modules/erupt-feedback`（页面反馈）、`modules/erupt-ai-dev`（AI 软件交付）、`modules/cloud-server` / `modules/cloud-node` / `modules/cloud-node-lite`（微服务与 v2 协议）、`modules/erupt-ai-decision`（AI 决策 Java API）、`modules/erupt-s3`（S3 数据源 + `S3AttachmentProxy` 附件上云）、`modules/erupt-dingtalk`（钉钉多维表数据源）、`modules/erupt-airtable`（Airtable 数据源）、`modules/erupt-report/index`、`modules/erupt-print`、`modules/erupt-remote`（VNC/SSH 远程主机 + SFTP）、`modules/erupt-atlas`（模型图谱）、`modules/erupt-generator`（从数据库表导入生成实体类）。商业模块：`modules/pro/erupt-iam/`、`modules/pro/erupt-flow/development`、`modules/pro/erupt-cube/visual-analysis`、`modules/pro/erupt-tenant/upms`。

### 配置 / 上手 / 界面
`guide/configuration`（全部后端配置项）、`guide/config-frontend`（`app.js` 全部前端配置：Logo、favicon、皮肤、菜单模式、登录页布局、表单面板、PWA）、`guide/ui`（界面能力总览：表单面板、登录页布局、皮肤、锁屏、PWA、命令面板、行高密度、页面状态进地址栏）、`guide/pwa`（安装为桌面应用）、`guide/getting-started`、`guide/database`（换数据库）、`guide/upgrade`（各版本升级指南与破坏性变更）、`guide/changelog`（更新日志）。

> 表里没列到的页面，先拉 `modules/index`、`advanced/index`、`annotation/index` 三个目录页找到相对路径，再拉具体页。
