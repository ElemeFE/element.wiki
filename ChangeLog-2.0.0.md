新特性：
- TimeSelect
  - 可以用 `Up`、`Down` 和 `Enter` 选中时间 #6023
- MessageBox
  - 新增 `closeOnHashChange` 属性 #6043
- Dialog
  - 新增 `width`、`fullscreen`、`append-to-body` 属性，支持嵌套使用

修复：
- DatePicker
  - 选择周数时，`v-model` 结果返回该周第二天 #6038
  - 在 `daterange` 类型中，第一次的输入会被清空 #6021

非兼容性更新：
- Dialog
  - 移除 `size` 属性。现在 Dialog 的尺寸由 `width` 和 `fullscreen` 控制
  - 移除通过 `v-model` 控制 Dialog 的显示和隐藏。