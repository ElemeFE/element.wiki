## 新特性
- 综合
  - 重绘了全部图标，并新增了部分图标
  - 为部分非兼容性更新增加控制台警告，方便迁移项目。当你在项目中使用了被移除或更名了的属性或事件时，控制台会出现一条警告，格式如下：
    ```
    [Element Migrating][ElSwitch][Attribute]: on-color is renamed to active-color.
    ```
  - 新增了一系列基于断点的工具类，用于当视口尺寸满足一定条件时隐藏元素
- Layout
  - 新增断点 `xl`，适用于宽度大于 1920px 的视口
- Table
- Select
  - 新增 `reserve-keyword` 属性，用于在选择某个选项后保留当前的搜索关键词

## 修复
- Table

## 非兼容性更新
- Switch
  - 由于 `on-*` 属性在 JSX 中会被识别为事件，导致 Switch 所有 `on-*` 属性在 JSX 中无法正常工作，所以 `on-*` 属性更名为 `active-*`，对应地，`off-*` 属性更名为 `inactive-*`。受到影响的属性有：`on-icon-class`、`off-icon-class`、`on-text`、`off-text`、`on-color`、`off-color`、`on-value`、`off-value`