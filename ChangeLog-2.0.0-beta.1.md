## 新特性
- 综合
  - 重绘了全部图标，并新增了部分图标
  - 为部分非兼容性更新增加控制台警告，方便迁移项目。当你在项目中使用了被移除或更名了的属性或事件时，控制台会出现一条警告，例如：
    ```
    [Element Migrating][ElSwitch][Attribute]: on-color is renamed to active-color.
    ```
  - 新增了一系列基于断点的工具类，用于当视口尺寸满足一定条件时隐藏元素
- Layout
  - 新增断点 `xl`，适用于宽度大于 1920px 的视口
- Table
  - 新增 `span-method`，用于合并行或列
  - 新增 `clearSort`，用于清空排序状态
  - 新增 `clearFilter`，用于清空过滤状态
  - 对于展开行增加了 `expanded` 类
- Select
  - 新增 `reserve-keyword` 属性，用于在选择某个选项后保留当前的搜索关键词

## 修复
- Table
  - 修复 `table-column` 中，`header-align` 失效的 Bug
  - 修复 Table 在父元素从 `display: none` 变成其他状态时隐藏的 Bug
  - 修复 Table 在父元素为 `display: flex` 时可能出现的宽度变大的『动画』
  - 修复 `append` slot 和 `fixed` 并存时，动态获取 `data` 数据会导致 `fixed` 列消失的 Bug
  - 修复 `expand-row-keys` 初始化无效的 Bug
  - 修复 `data` 改变时过滤条件失效的 Bug
  - 修复多级表头时固定列隐藏情况计算错误的 Bug

## 非兼容性更新
- Switch
  - 由于 `on-*` 属性在 JSX 中会被识别为事件，导致 Switch 所有 `on-*` 属性在 JSX 中无法正常工作，所以 `on-*` 属性更名为 `active-*`，对应地，`off-*` 属性更名为 `inactive-*`。受到影响的属性有：`on-icon-class`、`off-icon-class`、`on-text`、`off-text`、`on-color`、`off-color`、`on-value`、`off-value`
- Table
  - `sort-method` 现在和 `Array#sort` 保持一致的逻辑。