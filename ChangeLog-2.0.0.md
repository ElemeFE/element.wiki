新特性：
- Button
  - 新增 `round` 属性，用于圆角按钮 #6643
  - `size` 属性现在可以赋值为 `medium` #6643
- TimeSelect
  - 可以用 `Up`、`Down` 导航，用 `Enter` 选中时间 #6023
- TimePicker
  - 可以用方向键导航，用 `Enter` 选中时间 #6050
- Tree
  - 子节点在首次被展开之前不进行渲染 #6257
  - 新增 `check-descendants` 属性，设置 `lazy` 模式下勾选节点时，是否完全展开整个子树 #6235
- Datepicker
  - type `datetimerange` 可以使用 `timeFormat` 格式化时间选择器 #6052
- MessageBox
  - 新增 `closeOnHashChange` 属性 #6043
  - 新增 `center` 属性，提供居中布局
  - 新增 `roundButton` 属性，使得内部按钮为圆角按钮
  - 新增 `dangerouslyUseHTMLString` 属性，使得 `message` 支持传入 HTML 字符串<sup>*</sup> #6043
- Dialog
  - 新增 `width`、`fullscreen`、`append-to-body` 属性，支持嵌套使用
  - 新增 `center` 属性，提供居中布局
  - 新增 `focus-after-closed`、`focus-after-open`属性，支持无障碍访问 #6511
- ColorPicker
  - 增加手动输入色值的支持 #6167
- Message
  - 图标部分使用 icon 代替图片，从而支持通过 CSS 修改图标背景色 #6207
  - 新增 `dangerouslyUseHTMLString` 属性，使得 `message` 属性支持传入 HTML 字符串<sup>*</sup> #6207
- Notification
  - 新增 `position` 属性，用来配置 Notification 出现的位置 #6231
  - 新增 `dangerouslyUseHTMLString` 属性，使得 `message` 属性支持传入 HTML 字符串<sup>*</sup> #6231
- Rate
  - 新增 `show-score` 属性，控制是否在右侧显示当前分数，#6295
- Tabs
  - 新增 `tab-position` 属性，控制选项面板内容显示的上、下、左、右四个方向，#6096
- Radio
  - 增加无障碍访问支持 #6101
  - 增加 `border` 属性和 `size` 属性 #6690
- Checkbox
  - 增加 `border` 属性和 `size` 属性 #6690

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
- Select
  - 提升性能，修复组件销毁时可能导致 Vue dev-tool 卡死的问题 #6151

非兼容性更新：
- Button
  - `size` 属性不再接受 `large` 值，可接受 `medium`、`small` 和 `mini`
- Dialog
  - 移除 `size` 属性。现在 Dialog 的尺寸由 `width` 和 `fullscreen` 控制
  - 移除通过 `v-model` 控制 Dialog 的显示和隐藏
- Slider
  - `change` 事件现在仅响应用户交互
- Select
  - `change` 事件现在仅响应用户交互
- Rate
  - `text-template` 更名为 `score-template`
  - `change` 事件现在仅响应用户交互
- Dropdown
  - `menu-align` 属性变更为 `placement`，增加更多方位属性
- Radio
  - RadioGroup 的 `size` 属性不再接受 `large` 值，可接受 `medium`、`small` 和 `mini`
- Checkbox
  - CheckboxGroup 的 `size` 属性不再接受 `large` 值，可接受 `medium`、`small` 和 `mini`

##
<sup>*</sup> 在网站上动态渲染任意 HTML 是非常危险的，因为容易导致 [XSS 攻击](https://en.wikipedia.org/wiki/Cross-site_scripting)。因此请在 `dangerouslyUseHTMLString` 打开的情况下，确保 `message` 的内容是可信的，**永远不要**将用户提交的内容赋值给 `message` 属性。