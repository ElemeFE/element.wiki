## 新特性
- 综合
  - 重绘了全部图标，并新增了部分图标
  - 为部分非兼容性更新增加控制台警告，方便迁移项目
- Table

## 修复
- Table

## 非兼容性更新
- Switch
  - 由于 `on-*` 属性在 JSX 中会被识别为事件，导致 Switch 所有 `on-*` 属性在 JSX 中无法正常工作，所以 `on-*` 属性更名为 `true-*`，对应地，`off-*` 属性更名为 `false-*`。受到影响的属性有：`on-icon-class`、`off-icon-class`、`on-text`、`off-text`、`on-color`、`off-color`、`on-value`、`off-value`