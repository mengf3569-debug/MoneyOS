# fliter

来源：Pixso 组件集「Fliter」。结构树里的拼写是 fliter。组件属性 `Icon` 的关闭值写作 `Falus`。

筛选器是一枚高 32 的标签。圆角 4，对应 `corner_radius_1`。水平内边距 14。图标与文字间距 4。横向排列，高度居中。

## 变体

| 属性 | 取值 |
| --- | --- |
| Status | Selected、Normal |
| Icon | True、Falus |

| Status | Icon | 尺寸 | 底色 | 文字 |
| --- | --- | --- | --- | --- |
| Selected | True | 74 × 32 | `#D549D5` | 「全部」，`#FFFFFF`，13 / 19，SemiBold |
| Selected | Falus | 56 × 32 | `#D549D5` | 「全部」，`#FFFFFF`，13 / 19，SemiBold |
| Normal | True | 74 × 32 | `#FFFFFF` | 「支出」，`#181614`，13 / 19，Regular |
| Normal | Falus | 56 × 32 | `#FFFFFF` | 「支出」，`#181614`，13 / 19，Regular |

图标槽 14 × 14，内部图形约 7 × 4，是一枚向下的标记。无图标时宽度少 18。

## 用法

- 选中态用品牌色底，文字用白色。未选中用白底和前景色。
- 字号系统里，筛选器文本对应 Body_M（14）。当前组件画稿使用 13 / 19，以组件画稿为准。
- 同一行里一次只标出当前生效的筛选项。未选中项保持 Regular。
