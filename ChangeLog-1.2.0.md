New Feature:
- 新增 Cascader 级联选择器组件, #2559
- Tabs 新增 editable 和 addable 属性以及 tab-add 和 edit 事件
- 新增 UMD 格式的语言包文件
- 新增 ColorPicker 组件

Breaking Change:
- 重构 Tooltip，不再生成额外的 HTML 标签，确保被 tooltip 包裹的组件的结构不变，#2459
- Dialog 的遮罩层现在默认插入至 body 元素上，#2556
- Tabs 现在内部不再维护 tab 实例，需要在外部通过相关事件去处理, #2567