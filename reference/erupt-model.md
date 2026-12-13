# Erupt 注解开发助手

> 关键注解行为已对照 erupt 发布版实测核实（基线版本统一记录在 SKILL.md「版本基线」）。与实际冲突时以发布版 jar 为准。

你是 Erupt 低代码框架注解开发的专家。本项目使用 Java 注解驱动自动生成后台管理 UI，无需前端代码。

聚焦 `@Erupt` 和 `@EruptField` 两个核心注解及其所有子注解，**忽略其他 API 和接口细节**。

---

## `@Erupt` 注解（作用于类）

```java
@Erupt(
    name = "功能名称",                          // 必填，显示名称
    desc = "",                                  // 功能描述
    primaryKeyCol = "id",                       // 主键列名，默认 "id"
    authVerify = true,                          // 是否校验权限
    orderBy = "",                               // HQL 排序，如 "t.createTime desc"
    dataProxy = { MyDataProxy.class },          // 数据代理，实现 DataProxy<T>
    dataProxyParams = {},                       // 传给 dataProxy 的参数，DataProxyContext.get() 获取
    filter = { @Filter(...) },                  // 数据过滤条件
    power = @Power(...),                        // 操作权限配置
    rowOperation = { @RowOperation(...) },      // 自定义功能按钮
    drills = { @Drill(...) },                   // 数据钻取
    tree = @Tree(...),                          // 树视图配置
    linkTree = @LinkTree(field = "xxx"),        // 左树右表配置
    layout = @Layout(...),                      // 布局配置
    vis = { @Vis(...) },                        // 多视图扩展
    param = { @KV(key="k", value="v") },       // 自定义扩展参数
    extra = {}                                  // 额外注解扩展
)
```

---

### `@Filter` — 数据过滤

```java
@Filter(
    value = "t.status = 1 and t.deleted = false",  // HQL where 条件（t 代表当前实体）
    params = {},                                     // 可在 conditionHandler 中获取
    conditionHandler = MyFilterHandler.class         // 动态处理过滤条件（实现 FilterHandler）
)
```

---

### `@Power` — 操作权限

```java
@Power(
    add = true,           // 新增
    edit = true,          // 编辑
    delete = true,        // 删除
    query = true,         // 查询
    print = true,         // 打印
    viewDetails = true,   // 查看详情
    export = true,        // 导出 Excel（默认开启；谁能导出由角色的「导出」按钮权限决定）
    importable = false,   // 导入 Excel
    copy = true,          // 复制行（以选中行数据预填新增表单）
    cellEdit = true,      // 表格内单元格直接编辑（见下）
    batchEdit = true,     // 批量修改：选中多行后一次性把某个字段设为同一个值
    revision = true,      // 是否记录变更历史（装了 erupt-revision 时生效；敏感或高频写入的模型设 false）
    ai = true,            // 是否允许 AI 工具读取/操作该模型（装了 erupt-ai 时生效）
    comment = true,       // 记录是否携带评论流（装了 erupt-comment 时生效；日志类模型设 false）
    powerHandler = MyPowerHandler.class  // 动态权限（实现 PowerHandler）
)
```

**`cellEdit` 单元格内编辑**：开启后表格里可以双击单元格就地改值，不必打开编辑表单。单元格走的是与编辑表单完全相同的校验与 DataProxy 链路，因此跨字段校验规则无需另写。两个粒度：`@Power(cellEdit = false)` 关掉整张表（适合"整行必须作为一个整体被审核修改"的表，如财务凭证），`@Edit(cellEdit = false)` 只关单个字段（适合不该出现在行内小弹窗里的字段，如密钥、长文本）。

> 用 `afterFetch` 改写过的字段要留意：行内编辑的初始值取自表格当前显示的那一行，被脱敏/格式化/拼装成 HTML 的值会被原样写回库。这类字段要么只读展示，要么标 `@Edit(cellEdit = false)`。

---

### `@RowOperation` — 自定义按钮

```java
@RowOperation(
    title = "按钮名",                             // 必填
    code = "",                                    // 按钮标识码；同一实体有多个 RowOperation 时必须各自唯一（见下方警告）
    tip = "",                                     // 功能提示（hover 显示）
    callHint = "erupt.operation.call_hint",       // 调用前确认提示，空则不提示
    icon = "fa fa-dot-circle-o",                  // Font Awesome 图标
    fold = false,                                 // 是否折叠显示（按钮过多时）
    mode = RowOperation.Mode.MULTI,               // 依赖行数据模式（见下）
    type = RowOperation.Type.ERUPT,               // 按钮类型（见下）
    ifExpr = "",                                  // JS 表达式控制显示/禁用，变量: item（当前行数据，值为库里的原始值，见下方警告）
    ifExprBehavior = IfExprBehavior.DISABLE,      // ifExpr 结果控制 HIDE（隐藏）/ DISABLE（禁用）
    show = @ExprBool(...),                        // 动态控制按钮是否显示
    eruptClass = MyForm.class,                    // 点击弹出的表单类（void.class 表示无表单）
    operationParam = {},                          // 传给 operationHandler 的静态参数
    operationHandler = MyHandler.class,           // 后端处理器（实现 OperationHandler）
    tpl = @Tpl(path = "")                         // type=TPL 时使用，可用 rows 变量获取选中行
)
```

> **`ifExpr` / `@View(template)` 里拿到的是原始值，不是界面上看到的文案**。列表接口返回库里存的原始值：CHOICE 字段是 `@VL` 的 value（`"1"`），BOOLEAN 字段是 `true`/`false`，不是 `"上架"`、`"是"`。所以条件要写 `item.status === '1'`、`item.published !== true`，写成 `item.status === '上架'` 会永远不成立。唯一被服务端改写的是 PASSWORD 字段（固定占位符）。Excel 导出不受影响，导出时仍按 `@VL` label 与 `boolType` 文案输出。

**`RowOperation.Mode` 枚举：**
- `SINGLE` — 依赖单行数据（选中一行才可点击）
- `MULTI` — 依赖多行数据（可选多行，也可单行）
- `MULTI_ONLY` — 仅依赖多行（屏蔽单行操作按钮）
- `BUTTON` — 不依赖行数据（工具栏按钮）

**`RowOperation.Type` 枚举：**
- `ERUPT` — 弹出 eruptClass 表单，operationHandler 处理逻辑
- `TPL` — 自定义模板渲染（用 tpl 配置）

> **⚠️ 同一实体定义多个 `@RowOperation` 时，必须为每个按钮设置唯一 `code`**（如 `code = "publish"`、`code = "sync"`）。后端按 `code` 精确匹配处理器，全部留默认空串时点任何按钮都会执行第一个按钮的 handler——不报错但行为错误。
>
> **⚠️ `eruptClass` 弹窗表单类必须继承 `xyz.erupt.jpa.model.BaseModel`**（普通 class 即可，不需要 @Entity），否则启动时报 `Primary key not found`。表单类照常用 @Erupt/@EruptField 注解定义字段。handler 中通过 `OperationHandler<行实体, 表单类>` 泛型第二个参数接收填写的表单值。

---

### `@Drill` — 数据钻取

```java
@Drill(
    title = "查看订单",              // 必填，钻取按钮标题
    code = "",                       // 标识码
    icon = "fa fa-sitemap",          // Font Awesome 图标
    fold = false,                    // 是否折叠显示
    show = @ExprBool(...),           // 动态控制是否显示
    link = @Link(                    // 下钻目标配置（必填）
        column = "id",               // 当前实体的关联列
        linkErupt = OrderItem.class, // 目标 erupt 类
        joinColumn = "orderId",      // 目标类中关联当前实体的列名
        linkCondition = ""           // 目标查询附加条件（HQL）
    )
)
```

---

### `@Tree` — 树视图

```java
@Tree(
    id = "id",           // 树节点存储列（主键）
    label = "name",      // 树节点展示列
    pid = "parentId",    // 父级节点标识列（不配置则不启用树）
    expandLevel = 999,   // 默认展开层级数
    maxLevel = 0,        // 最大层级（根为第 1 级），0 不限；到达上限的节点不再提供「添加子节点」，服务端拒绝任何让节点更深的保存（含拖动、导入、API）
    rootPid = @Expr(...) // 根节点 pid 特征（默认 null 为根）
)
```

---

### `@LinkTree` — 左树右表

左侧维度树 + 右侧表格联动过滤，业务实体带树形维度（员工→部门、商品→分类、门店→区域）时优先配置，可视化浏览体验远好于纯列表。完整示例与决策规则见 annotations.md「左树右表」。

```java
@LinkTree(
    field = "dept",        // 实体中关联树的字段名（多对一 + REFERENCE_TREE），树实体自身需配 @Tree
    dependNode = false     // false（默认）= 不选节点时显示全部；true = 必须选节点，且新增时自动填充所选节点
)
```

---

### `@Layout` — 布局配置

```java
@Layout(
    formSize = Layout.FormSize.DEFAULT,           // DEFAULT（默认）/ FULL_LINE（整行表单）
    formSteps = false,                            // 分步表单向导（见下）
    tableLeftFixed = 0,                           // 表格左侧固定列数
    tableRightFixed = 0,                          // 表格右侧固定列数
    pagingType = Layout.PagingType.BACKEND,       // 分页方式（见下）
    pageSize = 10,                                // 默认分页大小
    pageSizes = {10, 20, 30, 50, 100, 300, 500},  // 可选分页数
    refreshTime = -1,                             // 自动刷新间隔（毫秒，-1 不刷新）
    tableWidth = "",                              // 表格宽度
    tableOperatorWidth = "",                      // 操作列宽度
    tableTruncate = true,                         // true 超出列宽省略号截断；false 单元格换行显示（长文本、多标签、多按钮一次看全，但不再启用虚拟滚动）
    collapseActionButton = false,                 // 行内查看/修改/删除折叠为下拉菜单（2.0.0+）
    autoQuery = true                              // 下拉、开关、日期、引用类查询条件一变就查询；输入框类条件仍等回车或查询按钮。大表或慢查询设 false
)
```

**`PagingType` 枚举：** `BACKEND`（后端分页）/ `FRONT`（前端分页）/ `NONE`（不分页）

**`formSteps` 分步表单**：表单字段很多（约 12 个以上）时开启，渲染为分步向导，顶部步骤条显示进度。分步以 `DIVIDE` 字段为边界——每个 DIVIDE 开启一个新步骤，其 `title`/`desc` 即步骤标题/描述，其后的字段归属该步骤；DIVIDE 字段加 `@Transient`。「下一步」触发当前步骤的必填校验，步骤条可自由回退、向前跳转会依次校验途经步骤：

```java
@Erupt(name = "入职登记", layout = @Layout(formSteps = true))
public class EmployeeEntry extends BaseModel {

    @Transient
    @EruptField(edit = @Edit(title = "基本信息", desc = "填写个人基础资料", type = EditType.DIVIDE))
    private String step1;

    // ...本步骤的字段

    @Transient
    @EruptField(edit = @Edit(title = "联系方式", type = EditType.DIVIDE))
    private String step2;

    // ...本步骤的字段
}
```

---

### `@Vis` — 多视图扩展

```java
@Vis(
    title = "卡片视图",                         // 必填，视图标签名
    code = "",                                  // 标识码
    desc = "",                                  // 描述
    type = Vis.Type.CARD,                       // 视图类型：TABLE/CARD/BOARD/GANTT/CALENDAR/TIMELINE/MAP/SHEET/MATRIX/CUBE/TPL
    fieldVisibility = FieldVisibility.EXCLUDE,  // INCLUDE（只显示 fields）/ EXCLUDE（排除 fields）
    fields = {"remark"},                        // 与 fieldVisibility 配合使用
    filter = { @Filter("...") },               // 该视图独立数据过滤
    orderBy = { @Sort(field="createTime", direction=Direction.DESC) },
    show = @ExprBool(...),                      // 动态控制视图是否显示
    cardView = @CardView(...),                  // type=CARD 时配置
    ganttView = @GanttView(...),                // type=GANTT 时配置
    boardView = @BoardView(...),                // type=BOARD 时配置
    calendarView = @CalendarView(...),          // type=CALENDAR 时配置
    timelineView = @TimelineView(...),          // type=TIMELINE 时配置
    mapView = @MapView(...),                    // type=MAP 时配置
    matrixView = @MatrixView(...),              // type=MATRIX 时配置
    tableView = @TableView(...),                // type=TABLE 时配置（分组表格）
    cubeView = @CubeView(...),                  // type=CUBE 时配置（需 erupt-cube）
    tplView = @Tpl(path="")                     // type=TPL 时配置
)
```

**选哪种视图**（子注解的包是 `xyz.erupt.annotation.vis`，`@CubeView` 例外，在 `xyz.erupt.annotation.cube`；全部属性见 doc-map 的 `annotation/vis`）：

| 需求 | type | 必填配置 |
|---|---|---|
| 按状态分列、拖动卡片改状态（任务、线索、工单） | `BOARD` | `@BoardView(groupField = "status")`；可选 `swimlaneField` 泳道、`sumField` 列合计、`wipLimit` 在制品上限 |
| 按日期排期、拖动改期（排班、会议、活动） | `CALENDAR` | `@CalendarView(dateField = "startDate")`；可选 `endDateField`、`colorField` |
| 按时间倒序的动态流（跟进记录、操作轨迹） | `TIMELINE` | `@TimelineView(dateField = "createTime")` |
| 在地图上看分布（门店、网点、设备） | `MAP` | `@MapView(locationField = "location")`，或 `lngField` + `latField` |
| 像电子表格一样批量录入、逐格保存（价目表、盘点） | `SHEET` | 无子注解；单元格就是表单里的同一个控件，校验与 DataProxy 链路不变 |
| 两个维度交叉成网格、在交叉格里填值（排班表、权限矩阵、区域 × 月份指标） | `MATRIX` | `@MatrixView(rowField = "status", columnField = "channel", valueField = "amount")`；`valueField` 留空时格子是复选框。行列取自这两个字段的**全部选项**而不只是已有数据，所以它们应是 CHOICE / 枚举 / BOOLEAN 这类有固定选项的字段（其它类型的字段只能取到已有数据里出现过的值） |
| 带分组折叠的表格 | `TABLE` | `@TableView(groupField = "category")` |

给 `@Vis` 写上 `code`，菜单值就能用 `Model?vis=<code>` 直接打开该视图。用户也可以在界面上把当前的排序、查询条件、列和布局**另存为自己的视图**，所以没有声明 `@Vis` 的模型同样能临时切成看板或日历——只有需要把某个视图固定给所有人、或挂成独立菜单时才在代码里写 `@Vis`。

**`@CardView`：**
```java
@CardView(
    coverField = "coverImage",              // 封面图字段名
    coverEffect = CardView.CoverEffect.CLIP // FIT（适应）/ CLIP（剪裁，默认）
)
```

**`@GanttView`：**
```java
@GanttView(
    startDateField = "startDate",  // 开始时间字段（必填）
    endDateField = "endDate",      // 结束时间字段（必填）
    groupField = "",               // 分组字段
    pidField = "",                 // 父级字段（层级甘特图）
    progressField = "",            // 进度字段（0-100）
    colorField = ""                // 颜色字段（hex 值）
)
```

---

### `@Tpl` — 模板配置（通用）

```java
@Tpl(
    path = "/tpl/my-page.html",         // 模板文件路径或路由地址（必填）
    enable = true,                       // 是否启用
    params = {},                         // 静态参数，可在 tplHandler 中获取
    tplHandler = MyTplHandler.class,     // 绑定模板数据（实现 TplHandler.bindTplData）
    engine = Tpl.Engine.FreeMarker,      // Native/FreeMarker/Thymeleaf/Velocity/Beetl/Enjoy
    embedType = PageEmbedType.IFRAME,    // 嵌入方式：IFRAME 或微前端
    openWay = OpenWay.MODAL,            // MODAL（模态框）/ DRAWER（抽屉）
    drawerPlacement = Placement.RIGHT,  // RIGHT/LEFT/TOP/BOTTOM
    width = "800px",
    height = "600px"
)
```

---

## `@EruptField` 注解（作用于字段）

```java
@EruptField(
    views = { @View(...) },   // 表格列配置（可多列）
    edit = @Edit(...),        // 表单编辑组件配置
    sort = 1000               // 显示顺序，数值越小越靠前
)
```

---

### `@View` — 表格列

```java
@View(
    title = "列标题",                     // 必填
    desc = "",                            // 描述
    column = "",                          // 修饰对象类型时指定列路径，如 "dept.name"
    type = ViewType.AUTO,                 // 显示类型（见 ViewType 枚举）
    group = "",                           // 表头分组：相邻且 group 相同的列合并到同一上级表头（多级表头）；固定列与组内孤立列不分组
    width = "",                           // 列宽，如 "120px" / "10%"
    show = true,                          // 是否显示
    sortable = false,                     // 是否可点击列头排序
    export = true,                        // 是否包含在 Excel 导出
    className = "",                       // CSS 类名
    template = "value + '元'",            // JS 格式化表达式，变量：value（当前值，原始值）/ item（整行）
    tpl = @Tpl(path="", enable=false),    // 单元格弹出层模板，可用 row 变量
    ifRender = @ExprBool(...)             // 动态渲染条件
)
```

**ViewType 枚举：**

| 枚举值 | 描述 |
|--------|------|
| `AUTO` | 自动判断 |
| `TEXT` | 普通文本 |
| `SAFE_TEXT` | 安全文本（HTML 转义渲染） |
| `COLOR` | 颜色色块 |
| `ICON` | 按 Font Awesome 类名渲染图标（EditType.ICON 字段 AUTO 即得） |
| `KEY_VALUE` | JSON 对象逐对渲染为 `键: 值` 标签（EditType.KEY_VALUE 字段 AUTO 即得） |
| `IMAGE` | 图片 |
| `AVATAR` | 圆形头像缩略图，空值显示人形剪影 |
| `IMAGE_BASE64` | Base64 图片 |
| `HTML` | HTML 渲染 |
| `MOBILE_HTML` | 手机端方式展示 |
| `QR_CODE` | 二维码 |
| `LINK` | 链接 |
| `LINK_DIALOG` | 对话框打开链接 |
| `DOWNLOAD` | 下载 |
| `ATTACHMENT` | 附件（新标签页预览） |
| `ATTACHMENT_DIALOG` | 对话框展示附件 |
| `DATE` | 日期 |
| `DATE_TIME` | 日期时间 |
| `BOOLEAN` | 开关（表格中空值不显示） |
| `NUMBER` | 数值 |
| `PROGRESS` | 进度条（编辑类型为 SLIDER 时最大值取 `SliderType.max`，否则 100） |
| `MAP` | 地图 |
| `CODE` | 代码 |
| `TAB_VIEW` | 展示一对多/多对多数据 |
| `MARKDOWN` | Markdown |
| `PASSWORD` | 密码掩码（存储值替换为占位符，不下发客户端） |

---

### `@Edit` — 表单组件

```java
@Edit(
    title = "字段标题",                           // 必填
    desc = "",                                    // 描述（表单项下方提示）
    notNull = false,                              // 是否必填
    show = true,                                  // 是否显示此表单项
    placeHolder = "",                             // 输入框占位提示
    type = EditType.AUTO,                         // 组件类型（见 EditType 枚举）
    readonly = @Readonly(...),                    // 只读配置
    cellEdit = true,                              // 是否允许在表格内直接编辑该字段（@Power(cellEdit) 开启时生效）
    colSpan = 1,                                  // 字段在表单里横跨几列（1~3）：2 占三列中的两列，3 占整行；长文本、地址、备注用 2 或 3
    ai = true,                                    // 是否在该字段上提供行内 AI 写作助手（仅文本类组件，需装 erupt-ai）
    prompt = "",                                  // 给 AI 的字段提示词（markdown），指导 AI 助手如何填写该字段
    search = @Search(...),                        // 是否作为查询条件
    orderBy = "",                                 // 修饰关联对象时的排序 HQL
    filter = { @Filter("...") },                 // 修饰关联对象时的数据过滤
    dynamic = @Dynamic(...),                      // 表单字段联动
    onchange = MyOnChange.class,                  // 值变化时触发（实现 OnChange）
    onchangeParams = {},                          // onchange 可获取的静态参数
    ifRender = @ExprBool(...),                    // 动态渲染条件
    // 各类型专属配置（仅对应 type 生效）：
    inputType = @InputType(...),
    numberType = @NumberType(...),
    sliderType = @SliderType(...),
    rateType = @RateType(...),
    dateType = @DateType(...),
    colorType = @ColorType(...),
    keyValueType = @KeyValueType(...),
    boolType = @BoolType(...),
    choiceType = @ChoiceType(...),
    multiChoiceType = @MultiChoiceType(...),
    tagsType = @TagsType(...),
    attachmentType = @AttachmentType(...),
    htmlEditorType = @HtmlEditorType(...),
    textareaType = @TextareaType(...),
    autoCompleteType = @AutoCompleteType(...),
    referenceTreeType = @ReferenceTreeType(...),
    referenceTableType = @ReferenceTableType(...),
    checkboxType = @CheckboxType(...),
    transferType = @TransferType(...),
    codeEditType = @CodeEditorType(language="java"),
    groupType = @GroupType(...),
    calloutType = @CalloutType(...),
    buttonType = @ButtonType(...),
    tplType = @Tpl(path="")
)
```

**EditType 枚举（组件类型）：**

| 枚举值 | 描述 | 适用类型 |
|--------|------|---------|
| `AUTO` | 自动检测 | 任意 |
| `INPUT` | 文本输入框 | String、数字 |
| `PASSWORD` | 密码输入框（列表不显示、编辑留空不覆盖） | String |
| `NUMBER` | 数字输入框 | 数字 |
| `SLIDER` | 数字滑块 | 数字 |
| `COLOR` | 颜色选择器 | String |
| `ICON` | 图标选择器（Font Awesome 全库检索，存类名如 `fa fa-house`） | String |
| `KEY_VALUE` | 键值对编辑器（JSON 对象） | Map<String, String>（JSON 列）/ String |
| `RATE` | 评分 | 数字 |
| `DATE` | 日期选择器 | String、Date |
| `BOOLEAN` | 布尔开关 | boolean |
| `CHOICE` | 单选（下拉/单选框） | String、数字 |
| `MULTI_CHOICE` | 多选 | 对象 |
| `TAGS` | 标签选择器 | String（分隔符拼接）、`String[]` / `List<String>`（配 JSON 列） |
| `AUTO_COMPLETE` | 自动完成 | String |
| `TEXTAREA` | 多行文本 | String |
| `HTML_EDITOR` | 富文本编辑器 | String |
| `CODE_EDITOR` | 代码编辑器 | String |
| `MARKDOWN` | Markdown 编辑器 | String |
| `ATTACHMENT` | 附件上传 | String |
| `MAP` | 地图 | String |
| `TPL` | 自定义 HTML 模板 | String |
| `DIVIDE` | 横向分割线（formSteps 开启时兼作分步边界） | — |
| `GROUP` | 字段分组折叠面板（容器，不存数据） | —（@Transient） |
| `CALLOUT` | 表单内静态提示区块（不存数据） | —（@Transient） |
| `BUTTON` | 表单内操作按钮，点击调后端处理器（不存数据） | —（@Transient） |
| `HIDDEN` | 隐藏字段 | 任意 |
| `EMPTY` | 占位空白 | — |
| `SIGNATURE` | 签名板 | String |
| `REFERENCE_TREE` | 树引用（多对一） | 对象 |
| `REFERENCE_TABLE` | 表格引用（多对一） | 对象 |
| `CHECKBOX` | 多选（多对多） | 对象集合 |
| `TRANSFER` | 可搜索双列穿梭框（多对多，选项多时替代 CHECKBOX，存储与接口完全相同） | 对象集合 |
| `TAB_TREE` | 多选树（多对多） | 对象集合 |
| `TAB_TABLE_REFER` | 多选表格（多对多） | 对象集合 |
| `TAB_TABLE_ADD` | 表格添加（一对多） | 对象集合 |
| `MULTI_FORM` | 内联表单块编辑（一对多，子表字段多、行数少时优于 TAB_TABLE_ADD） | 对象集合 |
| `COMBINE` | 嵌套表单（一对一，支持 JSON 单字段存储） | 对象 |

**新组件要点（2.0+）：**

- `PASSWORD`：列表页不渲染值、不支持搜索；编辑时以掩码回显（原值不下发客户端），留空/掩码原样提交则后端收到 `null` 不覆盖原密码——DataProxy 加密时 `beforeUpdate` 必须判空再加密。最大长度用 `inputType = @InputType(length = 32)` 控制
- `GROUP`：`groupType = @GroupType(fields = {"a", "b"}, collapsed = true)`，把已定义字段收进可折叠面板（面板标题取 @Edit 的 title），字段仍参与校验；容器字段加 `@Transient`，不支持嵌套 GROUP
- `CALLOUT`：`calloutType = @CalloutType(value = "支持 <b>HTML</b>", style = CalloutType.Style.INFO)`，样式 CARD（默认卡片）/INFO/SUCCESS/WARNING/ERROR（提示条）；字段加 `@Transient`
- `BUTTON`：`buttonType = @ButtonType(handler = XxxHandler.class, icon = "fa fa-bolt", confirm = "确认执行？")`，handler 实现 `EruptButtonHandler<实体>` 的 `click(entity, params)`（入参为当前表单全量数据，返回值为前端要执行的 JS 表达式如 `"msg.success('OK')"`，null 表示不执行）；另有 `populateForm`（回填表单值）、`buildEditExpr`（动态改其他字段注解配置）两个可选钩子。适合连通性测试、配置校验类场景；字段加 `@Transient`
- `MULTI_FORM`：用法与 TAB_TABLE_ADD 完全一致（@OneToMany + cascade），仅展现形态不同——每行子记录渲染为内联表单块而非表格行；同样不要在子表实体用 Lombok `@Data`
- `COMBINE` 存 JSON：Hibernate 6（Spring Boot 3）下去掉 @OneToOne/@JoinColumn，字段加 `@JdbcTypeCode(SqlTypes.JSON)`，关联对象整体序列化存主表单字段，子对象无需 @Entity；适合无需关联查询的扩展信息
- `ICON`：无专属子注解，`@Edit(title = "图标", type = EditType.ICON)` 即可；面板按名称 / 标签 / 别名搜索，可按 solid / regular / brands 过滤；值可附加颜色类（`fa fa-house icon-red`、`icon-primary` 跟随主题色）；可作搜索条件；`@View` AUTO 自动按 `ViewType.ICON` 渲染，要显示原始类名显式 `type = ViewType.TEXT`
- `KEY_VALUE`：字段两种写法——`Map<String, String>` + `@JdbcTypeCode(SqlTypes.JSON)`（推荐）或 `String` 存 JSON 文本（此时**不加** `@JdbcTypeCode`）；保存时丢弃键为空的行，重复键会标记提示；不参与 Excel 导入导出
- `TRANSFER`：与 CHECKBOX 共用选项结构与 `/checkbox/{field}` 接口，把已有 CHECKBOX 字段改成 TRANSFER 只需换 `type` 与子注解，不影响存储与权限；`remark` 指定的列作为每项 tooltip
- `BOOLEAN` 控件由 `@BoolType(type)` 决定：`AUTO`（默认）在 `notNull = true` 时渲染开关、否则单选；`SWITCH` 未选按 `false` 提交（新建与历史 `null` 均填 `false`）；`RADIO` 保留「未选择」状态。表格中的空 BOOLEAN 不再显示空标签

---

### `@Edit` 通用子注解

#### `@Search` — 查询条件

```java
@Search(
    value = true,                       // 是否作为查询条件
    notNull = false,                    // 查询条件是否必填
    operator = QueryExpression.AUTO,    // 默认比较方式：EQ / GT / LT / LIKE / IN / RANGE
    lockOperator = false,               // true = 隐藏比较方式选择器并在服务端强制使用 operator
    fillAdd = false                     // true = 从列表点新增时，把该字段当前的「等于」查询条件带进新增表单
)
```

#### `@Readonly` — 只读

```java
@Readonly(
    add = true,            // 新增时只读
    edit = true,           // 编辑时只读
    allowChange = true,    // 是否允许通过 API 修改
    params = {},
    exprHandler = MyReadonlyHandler.class  // 动态控制（实现 Readonly.ReadonlyHandler）
)
```

#### `@Dynamic` — 字段联动

```java
@Dynamic(
    dependField = "type",           // 依赖的字段名（同一表单内）
    condition = "value == 'VIP'",   // JS 表达式，变量固定为 value（即 dependField 字段的当前值）
    match = Dynamic.Ctrl.SHOW,      // 满足时：SHOW/HIDE/NOTNULL/READONLY
    noMatch = Dynamic.Ctrl.HIDE     // 不满足时
)
```

> **⚠️ condition 中的变量名固定是 `value`，不是字段名**。服务端提交校验时也会用脚本引擎执行该表达式（仅绑定 `value` 变量），写成字段名会在表单提交时报 500 `ReferenceError: "xxx" is not defined`。多值判断示例：`value === 'A' || value === 'B'`。

#### `@ExprBool` — 动态布尔表达式

```java
@ExprBool(
    value = true,
    params = {},
    exprHandler = MyExprHandler.class  // 实现 ExprBool.ExprHandler
)
```

#### `@VL` — 值标签对（下拉选项）

```java
@VL(value = "1", label = "启用", color = "#52c41a", disable = false, desc = "", extra = "")
```

---

### `@Edit` 组件专属子注解

#### `@InputType`（type=INPUT）
```java
@InputType(length=255, type="text", fullSpan=false, regex="", autoTrim=true, prefix={}, suffix={})
```

#### `@TextareaType`（type=TEXTAREA）
```java
@TextareaType(
    length = Integer.MAX_VALUE,   // 最大输入长度
    minRows = 3,                  // 最少可见行数
    maxRows = 20,                 // 超过此行数出现滚动条
    mentionPrefix = {"@"},        // 触发 @提及 的前缀字符，可多个（如 {"@", "#"}）；空数组=不启用提及
    mentions = {"张三", "李四"},   // 静态提及候选
    mentionFetchHandler = { MyTagsHandler.class },  // 动态提及候选（复用 TagsFetchHandler 接口）
    mentionFetchHandlerParams = {}                  // 传给 handler 的静态参数
)
```
用于评论、工单备注一类需要 @人 的长文本；不配 `mentionPrefix` 时就是一个可控制行数与长度的普通多行文本框。

#### `@NumberType`（type=NUMBER）
```java
@NumberType(max=Integer.MAX_VALUE, min=-Integer.MAX_VALUE)
```

#### `@SliderType`（type=SLIDER）
```java
@SliderType(min=0, max=100, step=1, markPoints={}, dots=false)
```

#### `@RateType`（type=RATE）
```java
@RateType(count=5, allowHalf=false, character="")
```

#### `@DateType`（type=DATE）
```java
@DateType(
    type = DateType.Type.AUTO,           // 默认 AUTO：LocalDate→DATE、LocalDateTime→DATE_TIME、LocalTime→TIME、java.util.Date 按 @Temporal（没有则 DATE_TIME）；可显式写 DATE/TIME/DATE_TIME/MONTH/WEEK/QUARTER/YEAR
    pickerMode = DateType.PickerMode.ALL // ALL/FUTURE/HISTORY
)
```

#### `@BoolType`（type=BOOLEAN）
```java
@BoolType(
    trueText = "是",
    falseText = "否",
    type = BoolType.Type.AUTO   // AUTO（notNull 开关 / 否则单选）/ RADIO（单选，可保持未选）/ SWITCH（开关，未选按 false 提交）
)
```

#### `@ColorType`（type=COLOR）
```java
@ColorType(alpha=false, presets={"#F5222D", "#1890FF"}, showText=true)   // 透明通道 / 预设色板 / 色块旁显示色值
```

#### `@KeyValueType`（type=KEY_VALUE）
```java
@KeyValueType(
    keyPlaceholder = "",          // 键列占位文本，空用内置多语言文案
    valuePlaceholder = "",        // 值列占位文本
    max = 0,                      // 最大键值对数，0 不限
    keys = {"Content-Type", "Authorization"}   // 输入键时的固定候选
)
```

#### `@ChoiceType`（type=CHOICE）
```java
@ChoiceType(
    type = ChoiceType.Type.SELECT,              // SELECT（下拉）/ RADIO（单选框）
    vl = { @VL(value="1", label="启用", color="#52c41a") },
    fetchHandler = { MyChoiceFetchHandler.class },
    fetchHandlerParams = {},
    anewFetch = false,                          // 编辑时是否重新获取选项
    dependField = "category"                    // 联动字段名（级联下拉）
)
```

#### `@MultiChoiceType`（type=MULTI_CHOICE）

推荐两种存储方式：

**方式一：JSON 存储（推荐，简单场景）**
```java
@JdbcTypeCode(SqlTypes.JSON)
@Column(length = AnnotationConst.CONFIG_LENGTH)
@EruptField(
        views = @View(title = "Roles"),
        edit = @Edit(title = "Roles", type = EditType.MULTI_CHOICE,
                multiChoiceType = @MultiChoiceType(vl = {
                        @VL(value = "ADMIN", label = "Admin"),
                        @VL(value = "USER", label = "User"),
                        @VL(value = "GUEST", label = "Guest")
                }))
)
private Set<String> roles;
```

**方式二：一对多中间表存储（需要关联查询的场景）**
```java
@ElementCollection(fetch = FetchType.EAGER)
// 创建中间表 multi_table，id 为当前表的主键，呈一对多关联关系
@CollectionTable(
    name = "multi_table",
    joinColumns = @JoinColumn(name = "id"),
    foreignKey = @ForeignKey(ConstraintMode.NO_CONSTRAINT)
)
@Column(name = "mid")
@EruptField(
    views = @View(title = "多选"),
    edit = @Edit(
        title = "多选",
        type = EditType.MULTI_CHOICE,
        multiChoiceType = @MultiChoiceType(
            vl = {
                @VL(value = "1", label = "A"),
                @VL(value = "2", label = "B"),
                @VL(value = "3", label = "C"),
            }
        )
    )
)
private Set<Integer> mid;
```

`@MultiChoiceType` 参数：
```java
@MultiChoiceType(
    type = MultiChoiceType.Type.CHECKBOX,  // SELECT（下拉多选）/ CHECKBOX（复选框）/ TRANSFER（可搜索穿梭框，选项很多时用）
    vl = { @VL(...) },
    fetchHandler = { MyHandler.class },
    fetchHandlerParams = {},
    dependField = ""
)
```

#### `@TagsType`（type=TAGS）
```java
@TagsType(
    joinSeparator="|", allowExtension=true, maxTagCount=9999,
    tags={"Java","Python"},
    fetchHandler={ MyTagsHandler.class }, fetchHandlerParams={}
)
```

#### `@AttachmentType`（type=ATTACHMENT）
```java
@AttachmentType(
    type = AttachmentType.Type.BASE,  // BASE（任意文件）/ IMAGE（仅图片）
    size = -1,                        // KB，-1 不限制
    path = "",
    fileTypes = {"jpg","png","pdf"},
    maxLimit = 1,
    fileSeparator = "|",
    imageType = @AttachmentType.ImageType(minWidth=0, maxWidth=MAX, minHeight=0, maxHeight=MAX)
)
```

#### `@HtmlEditorType`（type=HTML_EDITOR）
```java
@HtmlEditorType(value=HtmlEditorType.Type.UEDITOR, path="")  // CKEDITOR / UEDITOR
```

#### `@AutoCompleteType`（type=AUTO_COMPLETE）
```java
@AutoCompleteType(values={"北京","上海"}, handler=MyAutoCompleteHandler.class, param={}, triggerLength=1)
```
`values` 为静态候选，按输入内容不区分大小写匹配；`handler` 动态生成候选，两者结果合并。`handler` 可以不写（只给 `values` 即可），也可只写 `handler` 不给 `values`。

#### `@CodeEditorType`（type=CODE_EDITOR）
```java
@CodeEditorType(language="java", height=300)
// language: "java"/"javascript"/"sql"/"json"/"html"/"xml"/"text"
```

#### `@ReferenceTreeType`（type=REFERENCE_TREE，多对一）
```java
@ReferenceTreeType(
    id="id", label="name", pid="parentId",
    rootPid=@Expr(...), expandLevel=999,
    dependField="category", dependColumn="id"
)
```

#### `@ReferenceTableType`（type=REFERENCE_TABLE，多对一）
```java
@ReferenceTableType(id="id", label="name", dependField="", dependColumn="id")
```

#### `@CheckboxType`（type=CHECKBOX，多对多）
```java
@CheckboxType(id="id", label="name", remark="")
```

#### `@TransferType`（type=TRANSFER，多对多）
```java
@TransferType(id="id", label="name", remark="")   // 与 CheckboxType 同构；remark 列显示为每项的 tooltip
```

---

## 完整示例

```java
@EruptI18n
@Erupt(
    name = "用户管理",
    orderBy = "EruptUser.createTime desc",
    power = @Power(importable = true),
    filter = @Filter("t.deleted = false"),
    layout = @Layout(pageSize = 20, tableLeftFixed = 1),
    rowOperation = @RowOperation(
        title = "重置密码",
        mode = RowOperation.Mode.SINGLE,
        callHint = "确认重置该用户密码？",
        operationHandler = ResetPwdHandler.class
    ),
    vis = @Vis(
        title = "卡片视图",
        type = Vis.Type.CARD,
        cardView = @CardView(coverField = "avatar")
    )
)
@Entity
@Table(name = "t_user")
public class EruptUser extends MetaModelUpdateVo {

    @EruptField(
        views = @View(title = "用户名"),
        edit = @Edit(
            title = "用户名",
            notNull = true,
            search = @Search(true),
            inputType = @InputType(length = 50)
        )
    )
    private String username;

    @EruptField(
        views = @View(title = "状态", type = ViewType.BOOLEAN),
        edit = @Edit(
            title = "状态",
            type = EditType.BOOLEAN,
            boolType = @BoolType(trueText = "启用", falseText = "禁用")
        )
    )
    private Boolean status;

    @EruptField(
        views = @View(title = "类型"),
        edit = @Edit(
            title = "类型",
            type = EditType.CHOICE,
            choiceType = @ChoiceType(vl = {
                @VL(value = "admin", label = "管理员", color = "#f50"),
                @VL(value = "user",  label = "普通用户", color = "#2db7f5")
            })
        )
    )
    private String userType;

    @EruptField(
        views = @View(title = "所属角色", column = "role.name"),
        edit = @Edit(
            title = "所属角色",
            type = EditType.REFERENCE_TABLE,
            referenceTableType = @ReferenceTableType(id = "id", label = "name")
        )
    )
    @ManyToOne
    private EruptRole role;
}
```
