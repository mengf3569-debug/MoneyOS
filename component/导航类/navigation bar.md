# Navigation bar

来源：Pixso 组件集「Navigation bar」。基准宽度 375。浅色测量值如下，深色沿用色彩系统的语义映射。

## 变体

| 属性 | 取值 |
| --- | --- |
| Type | Large、Small Center、Small Leading、Search、CapsuleTabs |
| Subtitle | True、False |

| Type | Subtitle | 高度 | 内容 |
| --- | --- | --- | --- |
| Large | True | 72 | 大标题 + 副标题。可带 48 圆形头像 |
| Small Center | False | 48 | 居中标题。可带搜索、更多，或右侧文字操作 |
| Small Leading | True | 48 | 左对齐标题 + 副标题 + 右侧文字操作 |
| Search | False | 48 | 返回、搜索槽、右侧「搜索」 |
| CapsuleTabs | False | 48 | 返回、胶囊分段、右侧文字操作 |

## 文字

| 角色 | 字号 / 行高 | 字重 | 颜色 |
| --- | --- | --- | --- |
| Large 大标题 | 26 / 34 | Bold | `#181614` |
| Large 副标题 | 12 / 16 | Regular | `#181614` 55% |
| Small Center 标题 | 17 / 25 | SemiBold | `#181614` |
| Small Leading 标题 | 16 / 22 | SemiBold | `#181614` |
| Small Leading 副标题 | 11 / 15 | Regular | `#181614` 55% |
| 右侧文字操作 | 15 / 21 | Regular | `#D549D5` |
| 搜索占位 | 13 / 18 | Regular | `#181614` 45% |
| 胶囊选中标签 | 13 / 18 | SemiBold | `#181614` |
| 胶囊未选中标签 | 13 / 18 | Regular | `#181614` 60% |

大标题示例为「页面大标题」。Large 副标题示例为「一级模块总览描述 · Large Flexible」。

## 结构

- 返回箭头为 16 的控件，箭头图形约 6 × 11，颜色 `#181614`。
- Small Center 的搜索与更多图标为 18。
- 搜索槽高 32、宽约 281、圆角 16，底色 `#181614` 5%。槽内搜索图标 16。
- 胶囊轨道高 28、圆角 14，底色 `#181614` 约 6%。选中项高 22、圆角 11、底色 `#FFFFFF`。
- Large 带头像时，头像为 48 的圆，底色 `#D549D5` 40%。

## 同页相关组件集

结构树只保留一个 navigation bar 节点。同一页上还有四套导航栏，变体轴如下，规格另页展开前先留在这里。

| 组件集 | 变体轴 |
| --- | --- |
| Navigation Bar / Small | Alignment、State、Subtitle、Theme、Trailing。高度 48，带副标题时 56 |
| Navigation Bar / Flexible | Size、Subtitle、Theme。Medium 96–112，Large 136 |
| Navigation Bar / Search | Action、State、Style。高度 56，带筛选芯片且滚动时 96 |
| Navigation Bar / Ant Navigation | Pattern、Theme。分段 48，下划线页签 88，面包屑 78，步骤 92 |
