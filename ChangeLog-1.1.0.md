新特性：
- 新增 Carousel、Collapse 组件
- 支持 SSR
- 组件内的滚动条样式优化
- Table 支持通过 [Scoped Slots](http://vuejs.org/v2/guide/components.html#Scoped-Slots) 传入模板；原来的 `inline-template` 仍然兼容，但是不再推荐使用，未来可能会被移除
- Table 支持展开行功能(Expandable rows)
- DatePicker 支持指定周起始日(first day of week)
- TimeSelect 支持设置 maxTime, #1826

修复：


非兼容性更新：
- 最低兼容 Vue 2.1.6
- Form 表单验证回调的参数，#1855
- DatePicker 输入框样式改成 `display: block` 与 `el-input` 的默认样式一致
- Alert 取消了 render-content 属性，现在自定义模板需要通过默认 slot 传入