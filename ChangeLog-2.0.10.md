- 修复了 Notification 组件没有 `message` 时的样式问题，#8983 (by @Leopoldthecoder)
- 修复了 Table 在固定列和 Table Footer 并存时的高度计算错误的问题, #9026 (by @liril-net)
- 修复了 Table 样式 scss 文件错误编译的问题, #9026
- 现在 DatePicker 只会在 `value` 真正改变的时候触发 , #9029 (by @remizovvv)
- 现在 Input 支持 `tabindex` 的设置, #9041 (by @dicklwm)

##

- Fixed notification style when message prop is omitted, #8983 (by @Leopoldthecoder)
- Fixed wrong max-height of fixed table with table footer, #9026 (by @liril-net)
- Fixed uncompiled color of empty text in Table, #9026
- Now DatePicker will only emit `change` event when value changed, #9029 (by @remizovvv)
- Now Input can set `tabindex` if needed, #9041 (by @dicklwm)