## 新特性
- 新增 Form 的 `clearValidate` 方法，用于清空所有表单项的验证信息，#7623
- 新增 MessageBox 的 `inputType` 属性，用户指定内部输入框的类型，#7651
- Table
  - 支持 `object[key]` 方式的 `prop`
  - 新增 `size` 属性，用于控制表格尺寸
  - 新增 `toggleRowExpanded` 方法，用于手动展开或关闭行
  - 新增 `cell-class-name` 属性，用于指定单元格的类名
  - 新增 `cell-style` 属性，用于指定单元格的样式
  - 新增 `header-row-class-name` 属性，用于指定表头行的类名
  - 新增 `header-row-style` 属性，用于指定表头行的样式
  - 新增 `header-cell-class-name` 属性，用于指定表头单元格的类名
  - 新增 `header-cell-style` 属性，用于指定表头单元格的样式
  - Table Column
    - 新增 `index` 属性，用于自定义索引

## 修复
- Table
  - 修复 `max-height` 变更无法恢复的 Bug
  - 修复 `scrollX` 计算错误的 Bug
  - 修复 `totalFlexWidth` 计算错误的 Bug

## 非兼容性更新
- Autocomplete 移除 `props` 属性，现在使用 `value-key` 属性指定输入建议对象中用于显示的键名

- Table
  - 将 `append slot` 移出 `el-tbody` 以保证其只渲染一次
  - 将 `expand` 事件改为 `expand-change` 以保证 API 的一致性
  - 将 `row-class-name` 和 `row-style` 的函数参数改为对象以保证 API 的一致性