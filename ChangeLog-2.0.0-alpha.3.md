- Loading 配置对象新增 `spinner` 和 `background` 字段，支持自定义加载图标和背景色，#7390
- Autocomplete 新增 `debounce` 属性，#7413
- Upload 新增 `limit` 和 `on-exceed` 属性，支持对上传文件的个数进行限制，#7405
- Menu 新增 `open` 和 `close` 方法，支持手动打开和关闭 SubMenu，#7412
- DatePicker 新增 `value-format` 属性，支持对绑定值的格式进行自定义，#7367
- Form 和 Form-item 新增 size 属性，用于控制表单内组件的尺寸 #7428
- Form `validate` 方法在不传入 callback 的情况下返回 promise #7405
- TimePicker 新增 `arrow-control` 属性，提供另一种交互形式 #7438
- DateTimePicker 新增 `time-arrow-control` 属性，用于开启时间选择器的 `arrow-control`，#7438

非兼容性更新：
- DatePicker 的 `change` 事件参数现在为组件的绑定值，格式由 `value-format` 控制
- Input 组件的 `change` 事件现在仅在输入框失去焦点或用户按下回车时触发，与原生 input 元素一致。如果需要实时响应用户的输入，可以使用 `input` 事件