## 新特性
- 新增 Form 的 `clearValidate` 方法，用于清空所有表单项的验证信息，#7623
- 新增 MessageBox 的 `inputType` 属性，用户指定内部输入框的类型，#7651

## 非兼容性更新
- Autocomplete 移除 `props` 属性，现在使用 `value-key` 属性指定输入建议对象中用于显示的键名