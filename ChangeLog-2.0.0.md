新特性：
- TimeSelect
  - 可以用 `Up`、`Down` 和 `Enter` 选中时间 #6023
- TimePicker
  - 可以用方向键和 `Enter` 选中时间 #6050
- Datepicker
  - type `datetimerange` 可以使用 `timeFormat` 格式化时间选择器 #6052
- MessageBox
  - 新增 `closeOnHashChange` 属性 #6043
- Dialog
  - 新增 `width`、`fullscreen`、`append-to-body` 属性，支持嵌套使用
- ColorPicker
  - 增加手动输入色值的支持

修复：
- DatePicker
  - 选择周数时，`v-model` 结果返回该周第二天 #6038
  - 在 `daterange` 类型中，第一次的输入会被清空 #6021
- DateTimePicker
  - 和 TimePicker 的相互影响 #6090
  - 选择时间小时和秒可超出限制 #6076
- TimePicker
  - 失去焦点时正确改变 `v-model` 的值 #6023
- Dialog
  - 当含有下拉框时，下拉框的打开和关闭会造成文字虚晃的问题 #6088
- Cascader
  - 在 `expand-trigger` 为 `hover`，选择时快速移动会选到父级元素 #6189

非兼容性更新：
- Dialog
  - 移除 `size` 属性。现在 Dialog 的尺寸由 `width` 和 `fullscreen` 控制
  - 移除通过 `v-model` 控制 Dialog 的显示和隐藏。