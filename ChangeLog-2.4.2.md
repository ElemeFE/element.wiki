- 修复 Table 的 `class-name` 和 `label-class-name` 属性无法动态响应的问题，#11626
- 修复 Table 在 `highlight-current-row` 为`false`时点击行也会触发高亮的问题，#11691 #11563
- 修复 Menu 的 `collapse` 属性变化后无法使用 `open` 方法的问题，#11646
- 新增 Tabs 的 `before-leave` 钩子添加了 `activeName` 和 `oldActiveName` 参数，#11713
- 修复 Cascader 关闭后的聚焦问题，#11588
- 修复 Cascader 在 `changeOnSelect` 状态下点击选项不关闭的问题，#11623
- 修复 Select 的 value 改变后不触发表单校验的问题，#11672 @wacky6

##

- Fixed Table's `class-name` and `label-class-name` is not reactive issue, #11626
- Fixed Table still highlight clicked row although `highlight-current-row` is `false`, #11646
- Fixed Menu's `open` method error when `collapse` is changed, #11646
- Added `activeName` and `oldActiveName` parameters to `before-leave` hook for Tabs, #11713
- Fixed Cascader focused after outside clicked, #11588
- Fixed Cascader not close when option clicked in `changeOnSelect` mode, #11623
- Fixed Select not trigger form validation when value changes, #11672 @wacky6
