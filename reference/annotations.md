# Erupt 实体生成规范（速查）

生成实体类时严格遵循本文档。本文档已对照 erupt 发布版实测核实（基线版本统一记录在 SKILL.md「版本基线」；实际生成时版本追 Maven 最新 release，用法向后兼容，若新版编译报错以错误信息为准并查官方文档），JPA 用 `jakarta.persistence.*`。
完整注解字典（@Erupt/@EruptField 所有属性与枚举）见 [erupt-model.md](erupt-model.md)，本文档只覆盖生成时的决策规则与项目约定。

## 实体类骨架（标准模板）

```java
package app.model;

import jakarta.persistence.Entity;
import jakarta.persistence.Table;
import lombok.Getter;
import lombok.Setter;
import xyz.erupt.annotation.Erupt;
import xyz.erupt.annotation.EruptField;
import xyz.erupt.annotation.sub_erupt.Power;
import xyz.erupt.annotation.sub_field.Edit;
import xyz.erupt.annotation.sub_field.EditType;
import xyz.erupt.annotation.sub_field.View;
import xyz.erupt.annotation.sub_field.sub_edit.*;
import xyz.erupt.jpa.model.BaseModel;

@Erupt(name = "图书管理", power = @Power(importable = true))
@Table(name = "t_book")
@Entity
@Getter
@Setter
public class Book extends BaseModel {

    @EruptField(
            views = @View(title = "书名"),
            edit = @Edit(title = "书名", notNull = true, search = @Search)
    )
    private String title;
}
```

要点：
- 继承 `xyz.erupt.jpa.model.BaseModel` 自动获得自增主键 `Long id`，实体里不要再写 id
- 表名统一 `t_` 前缀小写下划线；类名/字段名英文，`@View/@Edit` 的 title 用用户语言（通常中文）

### 基类选择（决定实体自带哪些字段）

按需选基类，**`orderBy`、搜索、展示只能引用实体或其基类里已声明的字段**：

| 基类 | 包 | 额外字段 | 何时用 |
|------|----|---------|--------|
| `BaseModel` | `xyz.erupt.jpa.model` | 仅 `id` | 不需要审计时间的简单实体 |
| `MetaModelUpdateVo` | `xyz.erupt.jpa.model` | `createTime` / `updateTime` / `createBy` / `updateBy`（`@PrePersist/@PreUpdate` 自动填充；`updateBy`/`updateTime` 列表可见且编辑只读，`createBy`/`createTime` 隐藏） | **推荐默认基类**：需要按创建时间排序、且想在列表展示"最后修改人/时间"时 |
| `HyperModelUpdateVo` | `xyz.erupt.upms.helper` | 同上，但把 `createBy`/`updateBy` 换成关联操作人对象 `createUser` / `updateUser`（列表展示用户名） | 需要展示"谁创建/谁修改"的用户对象时 |

> 说明：另有 `MetaModel`（`xyz.erupt.jpa.model`）/ `HyperModel`（`xyz.erupt.upms.model.base`）字段相同但审计列全部 `show=false` 隐藏，一般更推荐用上表的 `*UpdateVo` 变体，修改痕迹默认可见更实用。

**常见坑**：想用 `orderBy = "createTime desc"` 却继承了 `BaseModel` → 启动正常，但打开列表页查询时抛 `PathElementException: Could not resolve attribute 'createTime'`。要么改继承 `MetaModelUpdateVo`，要么把 orderBy 换成 `id desc`。
- 每个业务字段都写 `@EruptField`，`views` 与 `edit` 的 title 保持一致
- 关键字段加 `search = @Search`（列表页可搜索），默认按编辑类型自动推断查询方式；需强制模糊查询时写 `search = @Search(operator = QueryExpression.LIKE)`（import `xyz.erupt.annotation.config.QueryExpression`）
- 必填字段加 `notNull = true`

## @Erupt 类注解常用属性

| 属性 | 说明 | 示例 |
|------|------|------|
| `name` | 菜单/功能名（必填） | `name = "图书管理"` |
| `power` | 功能开关 | 新增 / 修改 / 删除 / 查询 / 导出 / 批量修改默认都开，**只有导入默认关**，要导入写 `@Power(importable = true)`。**导出默认开启**：不该被导出的模型（含证件号、薪资、密钥等）写 `@Power(export = false)`，只是个别列不该导出写 `@View(export = false)`；`cellEdit = false` 关掉表格内单元格直接编辑（见下文「单元格内编辑」）；`comment = false` 关掉该模型的记录评论（仅引入 erupt-comment 时有意义，日志、流水类模型关掉） |
| `orderBy` | 默认排序（字段须在实体或基类中已声明） | `orderBy = "id desc"`；按创建时间排序须继承 `MetaModelUpdateVo` 才能用 `orderBy = "createTime desc"` |
| `desc` | 功能描述 | `desc = "管理所有图书"` |
| `tree` | 树形展示 | 见下文「树形结构」；业务上有层级上限（组织不超过三级）时加 `maxLevel = 3`，前端不再提供越级「添加子节点」，服务端同步拒绝 |
| `layout` | 布局 | 长文本列、标签列、行操作按钮很多的表加 `layout = @Layout(tableTruncate = false)` 让单元格换行而不是省略号截断（数据量特别大的表保持默认） |

## 字段类型 → EditType 映射决策表

不写 `type` 时为 `EditType.AUTO`，只按字段的 Java 类型推断：String→INPUT、数值→NUMBER、Boolean→BOOLEAN、`Date` / `LocalDate` / `LocalDateTime` / `LocalTime`→DATE、**Java 枚举→CHOICE（选项就是枚举常量）**、`Collection<枚举>`→MULTI_CHOICE、`Map`→KEY_VALUE、`@Erupt` 实体→REFERENCE_TABLE（目标是树形实体则 REFERENCE_TREE）、`Collection<@Erupt 实体>`→TAB_TABLE_ADD（标了 `@ManyToMany` 则 TAB_TABLE_REFER）。简单字段可省略 type；引用和子表为了让读代码的人一眼看懂、也为了选到想要的控件（如 CHECKBOX），仍按下文显式写 type。

**日期的子类型也按 Java 类型推断**（`DateType.Type` 默认 `AUTO`）：`LocalDate`→日期、`LocalDateTime`→日期时间、`LocalTime`→时间；**`java.util.Date` 不带 `@Temporal` 时是日期时间**，带 `@Temporal(TemporalType.DATE)` 才是日期。所以只要日期不要时间时，不能只写 `@DateType`，要么字段用 `LocalDate`，要么显式写 `type = DateType.Type.DATE`。

| 业务语义 | Java 类型 | 写法 |
|---------|-----------|------|
| 短文本（名称、编号） | String | `@Edit(title = "x", notNull = true, search = @Search(operator = QueryExpression.LIKE))` |
| 长文本（备注、简介） | String | `@Edit(title = "x", type = EditType.TEXTAREA)`；要控制行高/长度加 `textareaType = @TextareaType(minRows = 5, maxRows = 20, length = 2000)` |
| 带 @提及 的长文本（评论、工单跟进） | String | `@Edit(title = "x", type = EditType.TEXTAREA, textareaType = @TextareaType(mentionPrefix = "@", mentions = {"张三", "李四"}))`；候选要动态取时改用 `mentionFetchHandler` |
| 富文本（详情、内容） | String | `@Lob @Edit(title = "x", type = EditType.HTML_EDITOR)` 配 `views = @View(title = "x", type = ViewType.HTML)` |
| 数字（数量、库存） | Integer | `@Edit(title = "x", numberType = @NumberType(min = 0))` |
| 金额（价格、费用） | Double / BigDecimal | `@Edit(title = "x", numberType = @NumberType(min = 0))` |
| 是/否开关 | Boolean | `@Edit(title = "x", boolType = @BoolType(trueText = "是", falseText = "否"))`；控件默认 `AUTO`：`notNull = true` 渲染为开关、否则为可保持「未选」的单选。启用/停用这类必有值的状态位写 `notNull = true` 并给字段默认值（`= true`），或显式 `@BoolType(type = BoolType.Type.SWITCH)` |
| 日期 | java.time.LocalDate（或 java.util.Date） | `LocalDate` 字段直接 `@Edit(title = "x")`；`java.util.Date` 字段必须写 `dateType = @DateType(type = DateType.Type.DATE)`，否则按日期时间处理 |
| 日期时间 | java.time.LocalDateTime（或 java.util.Date） | `@Edit(title = "x")`；想显式就写 `dateType = @DateType(type = DateType.Type.DATE_TIME)` |
| 固定选项且代码里要按值分支（订单状态、单据类型） | Java 枚举 | `@Edit(title = "x", search = @Search)`：选项自动取枚举常量，界面文字默认就是常量名（类上标了 `@EruptI18n` 才走 i18n 翻译）。字段上加 `@Enumerated(EnumType.STRING)` 让库里存常量名——不加则 JPA 默认存序号，以后在枚举中间插入常量会让旧数据错位。界面要直接显示中文、又不想配 i18n 时仍用下一行的 `@VL` 写法 |
| 固定选项（状态、分类） | Integer / String | `@Edit(title = "x", type = EditType.CHOICE, search = @Search, choiceType = @ChoiceType(vl = {@VL(value = "1", label = "上架"), @VL(value = "2", label = "下架")}))` |
| 手机号 | String | `@Edit(title = "x", inputType = @InputType(regex = "^1[3-9]\\d{9}$"))` |
| 邮箱 | String | `@Edit(title = "x", inputType = @InputType(regex = "^\\w+@\\w+\\.\\w+$"))` |
| 密码 | String | `@Edit(title = "x", type = EditType.PASSWORD)` |
| 图片上传 | String | `@Edit(title = "x", type = EditType.ATTACHMENT, attachmentType = @AttachmentType(type = AttachmentType.Type.IMAGE))` 配 `views = @View(title = "x", type = ViewType.IMAGE)` |
| 附件上传 | String | `@Edit(title = "x", type = EditType.ATTACHMENT)` 配 `views = @View(title = "x", type = ViewType.DOWNLOAD)` |
| 评分 | Integer | `@Edit(title = "x", type = EditType.RATE)` |
| 滑块/百分比 | Integer | `@Edit(title = "x", type = EditType.SLIDER, sliderType = @SliderType(max = 100))` |
| 颜色 | String | `@Edit(title = "x", type = EditType.COLOR)` |
| 图标（菜单/分类/状态图标） | String | `@Edit(title = "x", type = EditType.ICON)`：从 Font Awesome 全库检索选取，存 `fa fa-house` 这样的类名，表格自动渲染成图标；无专属子注解 |
| 键值对（请求头、环境变量、扩展参数等结构不固定的配置） | Map<String, String> | `@JdbcTypeCode(SqlTypes.JSON) @Edit(title = "x", type = EditType.KEY_VALUE, keyValueType = @KeyValueType(keys = {"timeout", "retry"}, max = 20))`；也可用 `String` 字段存 JSON 文本（此时**不要**加 `@JdbcTypeCode`，否则二次编码）。不参与 Excel 导入导出 |
| 标签 | String | `@Edit(title = "x", type = EditType.TAGS, tagsType = @TagsType)` |
| Markdown | String | `@Lob @Edit(title = "x", type = EditType.MARKDOWN)` |
| 代码 | String | `@Lob @Edit(title = "x", type = EditType.CODE_EDITOR, codeEditType = @CodeEditorType(language = "sql"))` |

注意：`type = EditType.CHOICE` 等需要子注解的类型必须同时写子注解；带子注解属性（boolType、dateType、numberType 等）时 type 可省略（AUTO 会识别）。

**多级表头**：语义上成组的相邻列（单价 / 数量 / 合计，省 / 市 / 区）给 `@View(group = "金额")` 相同的 group 值，表格合并成一个上级表头；组内只有一列或被固定的列不分组。

**表单组织（字段多时主动用，提升录入体验）**：

- 字段很多（约 12 个以上）→ `@Erupt` 加 `layout = @Layout(formSteps = true)` 开启**分步表单向导**，用 `DIVIDE` 字段（加 `@Transient`）做分步边界，其 title/desc 即步骤标题/描述
- 非核心字段（备注、扩展信息等）→ `GROUP` 折叠面板收纳：`@Transient` 容器字段 + `groupType = @GroupType(fields = {"remark", "tag"}, collapsed = true)`
- 表单顶部要放填写说明 → `CALLOUT`：`@Transient` 字段 + `calloutType = @CalloutType(value = "带 <b>*</b> 为必填", style = CalloutType.Style.INFO)`

以上写法细节与坑见 erupt-model.md「EditType 枚举 · 新组件要点」与「@Layout」。

## 关联关系

### 多对一（下拉表格选择，最常用）
```java
@ManyToOne
@EruptField(
        views = @View(title = "所属分类", column = "name"),
        edit = @Edit(title = "所属分类", type = EditType.REFERENCE_TABLE,
                referenceTableType = @ReferenceTableType(label = "name"))
)
private Category category;
```
要点：`views` 必须写 `column = "name"`（引用对象的展示字段），否则列表显示对象地址。

### 多对一（树形选择，引用对象是树时）
```java
@ManyToOne
@EruptField(
        views = @View(title = "所属部门", column = "name"),
        edit = @Edit(title = "所属部门", type = EditType.REFERENCE_TREE,
                referenceTreeType = @ReferenceTreeType(label = "name", pid = "parent.id"))
)
private Department department;
```

### 一对多（主表内联编辑子表）
```java
@OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)
@JoinColumn(name = "order_id")
@EruptField(
        edit = @Edit(title = "订单明细", type = EditType.TAB_TABLE_ADD)
)
private List<OrderItem> items;
```
要点：子表实体也要有 @Erupt 注解但可以不需要独立菜单；TAB_TABLE_ADD 不写 views。子表**字段多、行数少**（如收货地址、联系人）时改用 `type = EditType.MULTI_FORM`：用法完全相同，子记录渲染为内联表单块直接编辑，比表格行+弹窗更直观。两者的子表实体都不要用 Lombok `@Data`（Set 的 equals/hashCode 会导致去重异常）。

### 多对多（复选框）
```java
@ManyToMany
@JoinTable(name = "t_book_tag",
        joinColumns = @JoinColumn(name = "book_id"),
        inverseJoinColumns = @JoinColumn(name = "tag_id"))
@EruptField(
        edit = @Edit(title = "标签", type = EditType.CHECKBOX,
                checkboxType = @CheckboxType(label = "name"))
)
private Set<Tag> tags;
```

选项很多（几十个以上，如角色→权限、用户→标签库）时把 `type` 换成 `EditType.TRANSFER`、子注解换成 `transferType = @TransferType(label = "name", remark = "description")`：渲染为可搜索的双列穿梭框，`remark` 列作为每项的 tooltip；JPA 映射与存储和 CHECKBOX 完全一致，两者可随时互换。值列表（非实体）的多选同理：`@MultiChoiceType(type = MultiChoiceType.Type.TRANSFER)`。

## 树形结构（分类、部门、区域等）

```java
@Erupt(name = "分类管理", tree = @Tree(id = "id", label = "name", pid = "parent.id"))
@Table(name = "t_category")
@Entity
@Getter
@Setter
public class Category extends BaseModel {

    @EruptField(
            views = @View(title = "名称"),
            edit = @Edit(title = "名称", notNull = true)
    )
    private String name;

    @ManyToOne
    @EruptField(
            edit = @Edit(title = "上级分类", type = EditType.REFERENCE_TREE,
                    referenceTreeType = @ReferenceTreeType(pid = "parent.id"))
    )
    private Category parent;
}
```
需要 import `xyz.erupt.annotation.sub_erupt.Tree`。层级有业务上限时加 `maxLevel`（根为第 1 级，`maxLevel = 3` 即最深三级，默认 0 不限）。

## 左树右表（@LinkTree，业务表带树形维度时优先用）

业务实体有一个树形维度（员工→部门、商品→分类、门店→区域）时，在 @Erupt 上加 `linkTree`：页面左侧渲染维度树，点击节点右侧表格自动过滤，数据可视化浏览体验远好于让用户在搜索栏里手选。**生成时识别到"业务表 + 树形维度"组合就主动配置，不要等用户提。**

```java
@Erupt(name = "员工管理", linkTree = @LinkTree(field = "dept"))
@Table(name = "t_employee")
@Entity
@Getter
@Setter
public class Employee extends BaseModel {

    @ManyToOne
    @EruptField(
            views = @View(title = "所属部门", column = "name"),
            edit = @Edit(title = "所属部门", type = EditType.REFERENCE_TREE,
                    referenceTreeType = @ReferenceTreeType(pid = "parent.id"))
    )
    private Department dept;   // linkTree.field 指向的就是这个字段名

    // ...其他业务字段
}
```

要点：
1. `field` 指向实体中的树引用字段（多对一 + REFERENCE_TREE）；树实体本身（如 Department）按上节「树形结构」配好 `@Tree` 即可
2. `dependNode = false`（默认）：左树带"全部"入口，不选节点时右表显示全部数据——常规场景用这个
3. `dependNode = true`：右表数据必须先选树节点才加载，且**新增记录时自动填充当前选中节点**（此时该字段可以不声明 @EruptField，表单里不出现，由树选择隐式决定归属）
4. 左树只做导航过滤，维度本身的增删改仍在树实体自己的菜单里维护

需要 import `xyz.erupt.annotation.sub_erupt.LinkTree`。

## 单行数据表单管理（FORM 视图，适合系统设置/参数配置）

只有一条记录的实体（如系统设置、站点配置、全局参数）不要用列表页，用 **FORM 菜单类型**：页面直接渲染成一张表单，打开即编辑、保存即生效。

FORM 视图**不自动读写数据库**，加载与保存全部由 DataProxy 钩子完成：

```java
// 1. 实体：正常写 @EruptField，并挂上 dataProxy
@Erupt(name = "系统设置", dataProxy = SiteConfigProxy.class)
@Table(name = "t_site_config")
@Entity
@Getter
@Setter
public class SiteConfig extends BaseModel {

    @EruptField(edit = @Edit(title = "网站名称", notNull = true))
    private String siteName;

    @EruptField(edit = @Edit(title = "客服电话"))
    private String servicePhone;
}
```

```java
// 2. DataProxy：formViewBehavior 加载唯一记录，formSave 新增或更新
package app.proxy;

import jakarta.annotation.Resource;
import org.springframework.beans.BeanUtils;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import xyz.erupt.annotation.fun.DataProxy;
import xyz.erupt.jpa.dao.EruptDao;
import app.model.SiteConfig;

@Service
public class SiteConfigProxy implements DataProxy<SiteConfig> {

    @Resource
    private EruptDao eruptDao;

    @Override
    public void formViewBehavior(SiteConfig model) {
        SiteConfig db = eruptDao.lambdaQuery(SiteConfig.class).one();
        if (db != null) BeanUtils.copyProperties(db, model);
    }

    @Override
    @Transactional
    public void formSave(SiteConfig model) {
        SiteConfig db = eruptDao.lambdaQuery(SiteConfig.class).one();
        if (db == null) {
            eruptDao.persist(model);
        } else {
            model.setId(db.getId());
            eruptDao.merge(model);
        }
    }
}
```

```java
// 3. 菜单注册：FORM 类型（ADD/EDIT 权限按钮与 TABLE/TREE 一样按 @Power 自动生成）
menus.add(MetaMenu.createEruptClassMenu(SiteConfig.class, menus.get(0), 30, MenuTypeEnum.FORM));
```

要点：
- FORM 视图字段只需写 `edit`，不需要 `views`（没有列表页）
- 不要用 `authVerify = false` 绕权限：它会整个跳过权限校验，任何登录用户（无论角色）都能访问该功能，脱离 RBAC 管控
- 数据来源不限于数据库：`formViewBehavior`/`formSave` 里也可以读写文件、调外部 API
- 保存前会正常执行字段校验（notNull、正则等）；`formSave` 里抛 `xyz.erupt.annotation.exception.EruptException` 可中止保存并向用户提示

## 单元格内编辑（默认开启，注意关掉不该改的字段）

列表页的单元格可以双击就地改值并保存，不必打开编辑表单。默认对所有可编辑字段开启，走的是与编辑表单完全相同的校验与 DataProxy 链路，不需要额外写代码。生成实体时按下面两条决定要不要关：

```java
// 整表关闭：整行必须作为一个整体被审核修改的表（财务凭证、审批单、对账记录）
@Erupt(name = "凭证", power = @Power(cellEdit = false))

// 单字段关闭：不该出现在行内小弹窗里的字段，或被 afterFetch 改写过显示值的字段
@EruptField(edit = @Edit(title = "密钥", type = EditType.INPUT, cellEdit = false))
```

**必须关闭的两种字段**：
- 密钥、密码、证件号一类敏感字段——行内弹窗改值比表单更容易误操作，也更容易被旁人看到
- 被 `DataProxy.afterFetch` 脱敏/拼接/包成 HTML 的字段——单元格编辑器的初始值取自表格当前显示的那一行，`138****0000` 会被原样写回库（行编辑表单不受影响，它按主键单独取原始记录）

## 菜单注册（必做，否则实体不会出现在后台）

@Erupt 实体**不会**自动出现在菜单，必须在启动类 `Application.initMenus()` 中注册（模板已带 EruptModule 骨架，取消注释并补齐即可）：

```java
@Override
public List<MetaMenu> initMenus() {
    List<MetaMenu> menus = new ArrayList<>();
    menus.add(MetaMenu.createRootMenu("$app", "业务管理", "fa fa-th-large", 10));
    menus.add(MetaMenu.createEruptClassMenu(Book.class, menus.get(0), 10));
    // 树形实体（@Erupt 带 tree 配置）必须指定 TREE 类型：
    menus.add(MetaMenu.createEruptClassMenu(Category.class, menus.get(0), 20, MenuTypeEnum.TREE));
    return menus;
}
```

- import：`xyz.erupt.core.constant.MenuTypeEnum`、`xyz.erupt.core.module.*`、实体类
- erupt 每次启动都会把菜单表与 `initMenus()` 对齐（`erupt.init-modules-menu` 默认 true，模板已写明）：新增实体加一行重启即生效；管理员在后台改过的名称 / 排序 / 图标保留；**代码里删掉的那一行，对应菜单会变成禁用而不是被删除**，再加回来即恢复。管理员在后台手工删除的菜单只在该模块的 `initMenus()` 没变时保持删除，一旦改了 `initMenus()`（比如新增一个实体）再重启就会被重新建出来，想去掉菜单应禁用而不是删除
- 菜单类型除 TABLE / TREE / FORM 外还有两种常用的：`MenuTypeEnum.SHEET`（把模型直接以电子表格方式打开，逐格保存，适合价目表、排班、批量录入）和 `MenuTypeEnum.TABS`（标签页菜单，见下）
- **一组相关的表放在一个页面里用 TABS**：`MetaMenu tabs = MetaMenu.createSimpleMenu("order-center", "订单中心", null, 上级菜单, 30, MenuTypeEnum.TABS.getCode());`，再把各个实体菜单的上级设为 `tabs`，每个下级菜单成为一个标签，按各自菜单单独授权
- 菜单值可以带参数：`MetaMenu.createSimpleMenu("order-board", "订单看板", "Order?vis=board", 上级, 30, MenuTypeEnum.TABLE.getCode())` 打开 Order 并切到 `code = "board"` 的 `@Vis` 视图，同一个模型因此可以挂多个菜单；`?` 前面才是模型名
- 仅作为子表内联（TAB_TABLE_ADD）的实体无需注册菜单
- 一级分组用 `createRootMenu`，code 以 `$` 开头避免与实体类名冲突；sort 数值越小越靠前

## 常见坑（务必避免）

1. **@ManyToOne / @ManyToMany 必须显式写 EditType**（REFERENCE_TABLE / REFERENCE_TREE / CHECKBOX），AUTO 无法推断
2. **引用字段的 @View 必须带 `column`**，指向对象的展示属性
3. 树形 pid 是对象路径写法 `pid = "parent.id"`，不是外键列名
4. UI 辅助字段（DIVIDE 分割线等）必须加 `@Transient`（jakarta 的）
5. 富文本/长文本超过 255 字符要加 `@Lob`，否则 H2/MySQL 建列为 varchar(255)
6. 日期字段优先用 `java.time.LocalDate`（只要日期）和 `java.time.LocalDateTime`（日期时间），控件按类型自动选对；用 `java.util.Date` 时不带 `@Temporal` 一律是日期时间，只要日期必须显式写 `@DateType(type = DateType.Type.DATE)`
7. 实体类都放在 `app.model` 包下，启动类 `@EruptScan`/`@EntityScan` 默认扫描 `app` 包
8. 枚举选项值用 @VL 的 value 是字符串（存库时按字段 Java 类型转换）
9. 每个实体必须有 `@Entity` + `@Table` + `@Erupt` + `@Getter` + `@Setter` 五件套
9b. **`primaryKeyCol` 指向的字段必须标注 `@EruptField`**（不想显示就 `views = @View(title = "ID", show = false)`），纯 Java 字段会启动报 `Primary key not found`；继承 BaseModel 的实体主键已内置无需关心，自定义主键（如非 JPA 动态数据源模型）才会遇到
10. **@Search 没有 `vague` 属性**（那是 erupt 1.x 的旧 API），模糊查询写 `@Search(operator = QueryExpression.LIKE)` 并 import `xyz.erupt.annotation.config.QueryExpression`
11. **`QueryExpression` 只有 `EQ / GT / LT / LIKE / IN / RANGE`**，没有 `GE / LE / NE / BETWEEN`；范围查询用 `RANGE`
12. **`orderBy`/搜索/展示引用的字段必须真实存在**：`createTime`/`updateTime` 仅 `MetaModelUpdateVo`/`HyperModelUpdateVo`（非 `BaseModel`）才有，否则查询时抛 `PathElementException`（见上文「基类选择」）
13. **`ifExpr` / `@View(template)` 里拿到的是原始值**：CHOICE 是 `@VL` 的 value（`"1"`）、BOOLEAN 是 `true`/`false`，不是界面上的 `"上架"`/`"是"`。写 `item.status === '上架'` 永远不成立，要写 `item.status === '1'`
14. **`notNull = true` 的多值字段提交空数组会被判为未填**：`MULTI_CHOICE`/`CHECKBOX`/`TAB_TABLE_ADD`/`MULTI_FORM`/`TAB_TREE` 这类字段，空集合等同于空值。非必填的多值字段不要加 `notNull = true`
15. **菜单图标用 Font Awesome 7 命名**（如 `fa fa-diagram-project`、`fa fa-wand-magic-sparkles`）；FA4 旧名靠内置兼容层仍可用，但新写的代码统一用新名
16. **`KEY_VALUE` 用 `String` 存 JSON 文本时不要加 `@JdbcTypeCode(SqlTypes.JSON)`**，否则 Hibernate 会把 JSON 文本再编码一次；推荐直接用 `Map<String, String>` + JSON 列
17. **BOOLEAN 字段 `notNull = true` 会渲染成开关**，未选择按 `false` 提交；需要保留「未填」语义（如问卷里的是否同意）就不要加 `notNull`，或显式 `@BoolType(type = BoolType.Type.RADIO)`
18. **CHOICE / MULTI_CHOICE 的值不在选项里会被服务端拒绝**（新增、修改、单元格编辑、Excel 导入都校验）：在 DataProxy 里给这类字段赋值、或写导入模板时，值必须是 `@VL` 的 value 或枚举常量名。确实要存选项之外的值（历史数据、外部系统同步过来的码值）才写 `@ChoiceType(validate = false)`（多选字段写 `@MultiChoiceType(validate = false)`，两个注解各管各的）
19. **`@Edit` 上声明的限制服务端同样强制**：INPUT 的 length、NUMBER 与 SLIDER 的 min / max、RATE 的上下限、TAGS 的数量与可选值、DATE 的 FUTURE / HISTORY，以及子表每一行的规则。绕过界面直接调接口写入越界值会被拒绝，写初始化数据和对接脚本时按声明的范围给值
20. **查询条件里的下拉、开关、日期、引用一变就会自动查询**（`@Layout(autoQuery)` 默认 true，输入框类条件仍等回车或点查询）。单表数据量很大或查询很慢的模型写 `layout = @Layout(autoQuery = false)`
21. **校验要指明是哪个字段时抛 `EruptFieldException`**：`throw EruptFieldException.of(Order::getAmount, "金额不能为负")`（`xyz.erupt.core.exception`），表单会把错误标在该字段上。注解声明的字段规则（必填、选项、长度等）不通过时会一次全部返回；DataProxy 里抛的 `EruptFieldException` 在这些规则都通过后才执行，一次只报一个字段。跨字段、说不清归属的规则仍抛 `EruptException`
22. **列名不用再躲 H2 保留字**：模板开着 `globally_quoted_identifiers`，字段叫 `value` 这样的保留字也能正常建表（实测）；换到别的数据库时保留字问题由该库自己的规则决定
