# Framework 样式指南

以 `base.scss` 为准。页面加载的是它编译出的 `base.css`。这里只写这个文件里实际存在的类和规则。

动效类在 `motion.scss`，不在这里。

工具类多数带 `!important`。要覆盖某个效果，就不要挂对应的类。

没有这些写法：`font-medium`、`hover:*`、`md:*`、`text-on-surface-60`、`tracking-*`、`leading-*`、`uppercase`、`italic`。

## 基础规则

`base.scss` 会重置常见元素的 margin、padding。标题自带字号和下边距：

| 元素 | 字号 |
| --- | --- |
| `h1` | 2rem |
| `h2` | 1.5rem |
| `h3` | 1.25rem |
| `h4` | 1rem |
| `h5` | 0.875rem |
| `h6` | 0.75rem |

`h1`、`h2` 是粗体。`h3` 到 `h6` 不额外加粗。

字体变量：

- `--font-sans-serif`：正文
- `--font-serif`：衬线
- `--font-mono`：等宽

`fieldset` 和 `legend` 有默认外观。`fieldset` 使用 `surface-container-low` 背景。

未注册的自定义元素会被藏起来：

```css
:not(:defined) { display: none !important; }
```

## 容器

```html
<div class="container">定宽内容</div>
<div class="container-fluid">拉满宽度</div>
```

两者都有左右 `15px` 内边距。`.container` 的最大宽度：

| 视口 | `.container` 最大宽度 |
| --- | --- |
| 小于 840px | 不限制 |
| 840px 起 | `--mdui-breakpoint-md`，即 840px |
| 1080px 起 | `--mdui-breakpoint-lg`，即 1080px |
| 1440px 起 | `--mdui-breakpoint-xl`，即 1440px |

1920px 这一档不再加大 `.container`。

## 栅格

12 列，浮动布局。列放在 `.row` 里。

```html
<div class="row col-space16">
    <div class="col-xs12 col-sm6">左</div>
    <div class="col-xs12 col-sm6">右</div>
</div>
```

宽度类没有中间的连字符：`col-sm6` 有效，`col-sm-6` 无效。偏移类有连字符：`col-sm-offset2`。

`class` 必须以 `col-` 开头，`[class^="col-"]` 才会给这一列加上 `position`、`display` 和 `box-sizing`。`class="mb-3 col-sm6"` 对不上这个选择器。

| 前缀 | 生效宽度 |
| --- | --- |
| `xs` | 始终生效 |
| `sm` | 840px 起 |
| `md` | 1080px 起 |
| `lg` | 1440px 起 |
| `xl` | 1920px 起 |

每一档都有 `col-{档}1` 到 `col-{档}12`，以及 `col-{档}-offset1` 到 `col-{档}-offset12`。小于该档宽度时，`sm` 及以上的列宽不生效，需要同时写 `col-xs12` 这类小屏宽度。

`.col-spaceN` 写在 `.row` 上。它给行加负 margin，给直接子元素加 padding。可用的 N：

`1` `2` `4` `5` `6` `8` `10` `12` `14` `15` `16` `18` `20` `22` `24` `25` `26` `28` `30` `32`

对应间距是 `N / 32` rem。`col-space16` 是 `0.5rem`，`col-space32` 是 `1rem`。行外的外边距写在包住 `.row` 的元素上。

显示和隐藏：

| 类 | 效果 |
| --- | --- |
| `hide-xs` | 始终 `display: none` |
| `show-xs-block` | 始终 `display: block` |
| `hide-sm` `hide-md` `hide-lg` `hide-xl` | 视口达到该档宽度后隐藏 |
| `show-sm-block` `show-md-block` `show-lg-block` `show-xl-block` | 视口达到该档宽度后变成 `display: block` |

`hide-sm` 是在 840px 及以上隐藏，不是在小屏隐藏。

## 间距

数字 `0` 到 `5`：

| 数字 | 大小 |
| --- | --- |
| 0 | 0 |
| 1 | 0.25rem |
| 2 | 0.5rem |
| 3 | 1rem |
| 4 | 2rem |
| 5 | 3rem |

方向：

- `m-*` `mt-*` `mr-*` `mb-*` `ml-*` `mx-*` `my-*`
- `p-*` `pt-*` `pr-*` `pb-*` `pl-*` `px-*` `py-*`

自动外边距：`m-auto` `mx-auto` `my-auto` `mt-auto` `mr-auto` `mb-auto` `ml-auto`。

`gap-*` 是另一套刻度，见下面的 Grid。`gap-3` 是 `0.75rem`，`p-3` 是 `1rem`。

## 排版

字号、行高、字距和默认字重来自 MDUI typescale：

`display-large` `display-medium` `display-small`

`headline-large` `headline-medium` `headline-small`

`title-large` `title-medium` `title-small`

`body-large` `body-medium` `body-small`

`label-large` `label-medium` `label-small`

字重只有两档：

```html
<p class="font-semibold">半粗，600</p>
<p class="font-bold">粗体，700</p>
```

## 颜色

文本类是 `text-{色名}`，背景类是 `bg-{色名}`。色名：

`primary` `on-primary` `primary-container` `on-primary-container`

`secondary` `on-secondary` `secondary-container` `on-secondary-container`

`tertiary` `on-tertiary` `tertiary-container` `on-tertiary-container`

`error` `on-error` `error-container` `on-error-container`

`background` `on-background`

`surface` `on-surface` `surface-variant` `on-surface-variant`

`surface-container` `surface-container-low` `surface-container-high` `surface-container-highest`

`outline` `outline-variant`

没有 `surface-container-lowest`，也没有 `text-on-surface-60` 这种透明度后缀。次要文字用 `text-on-surface-variant`。

背景图：

- `bg-cover` `bg-contain`
- `bg-center`
- `bg-no-repeat` `bg-repeat`

## 标签

```html
<span class="tag tag-success">成功</span>
<span class="tag tag-sm tag-outline tag-warning">警告</span>
<span class="badge badge-error">3</span>
<div class="tags">
    <span class="tag tag-info">信息</span>
    <span class="tag tag-neutral">普通</span>
</div>
```

`badge` 和 `tag` 是同一套外观。`badge-sm` 与 `tag-sm` 都是小号。颜色可以写在 `tag-` 或 `badge-` 后面：

- MDUI 色：`primary` `secondary` `tertiary` `error` `neutral`
- 业务色：`success` `warning` `info` `gold` `stone`

`tag-outline` 降低背景强度。`.tags` 把一组标签排成可换行的一行。`a.tag`、`button.tag`、`a.badge`、`button.badge` 可点。

业务色变量是 `--tag-success-bg` / `--tag-success-fg`，其余业务色同理。深色主题会换一套值。

## Flex

```html
<div class="d-flex flex-wrap items-center justify-between gap-3">
    <div class="flex-1 min-w-0">...</div>
    <button type="button" class="flex-none">保存</button>
</div>
```

- 显示：`d-flex` `d-inline-flex`
- 方向：`flex-row` `flex-col`
- 换行：`flex-wrap` `flex-nowrap`
- 主轴：`justify-start` `justify-center` `justify-end` `justify-between` `justify-around`
- 交叉轴：`items-start` `items-center` `items-end` `items-stretch`
- 伸缩：`flex-1` `flex-auto` `flex-none`

`center-vertical` 垂直居中，`center-both` 水平垂直居中。这两个类不带 `!important`。

## Grid

- `d-grid`
- `grid-cols-1` 到 `grid-cols-12`
- `col-span-1` 到 `col-span-12`
- `gap-1` 到 `gap-6`：`0.25rem` `0.5rem` `0.75rem` `1rem` `1.25rem` `1.5rem`

列宽是 `minmax(0, 1fr)`，长内容可以收缩。

## 显示、定位、溢出

- `d-none` `d-block` `d-inline` `d-inline-block`
- `position-relative` `position-absolute` `position-fixed` `position-sticky`
- `inset-0` `top-0` `right-0` `bottom-0` `left-0`
- `overflow-auto` `overflow-hidden` `overflow-scroll`
- `visible` `invisible`
- `z-0` `z-1` `z-10` `z-20` `z-50` `z-100` `z-200` `z-500` `z-1000` `z-2000` `z-3000`

MDUI 下拉大约在 2100，弹窗大约在 2300。页面里的 `z-2000` 盖不住它们。

## 尺寸

`w-0`、`w-5` 直到 `w-100`，以及同样数字的 `h-*`，都是百分比。`w-50` 是宽度的 50%，不是 50px。步长是 5。

- `w-auto` `w-full` `w-screen`
- `h-auto` `h-full` `h-screen`
- `min-w-0` `min-w-full` `max-w-full` `max-w-screen`
- `min-h-0` `min-h-full` `min-h-screen` `max-h-full` `max-h-screen`
- `max-w-xs` 600px，`max-w-sm` 840px，`max-w-md` 1080px，`max-w-lg` 1440px，`max-w-xl` 1920px

会截断的 flex 子项加 `min-w-0`。

视口高度用变量，不要自己再写一套：

- `--vh`：`100vh` 减去 `--vh-offset`
- `--10vh` 到 `--100vh`：步长 10
- `--vh-offset` 默认 `0px`

`h-screen` 用的是 `100vh`，没有减 `--vh-offset`。

## 文本

- 对齐：`text-left` `text-center` `text-right`
- `text-ellipsis`：单行省略
- `ellipsis-max-sm` `ellipsis-max-md` `ellipsis-max-lg` `ellipsis-max-full`：和 `text-ellipsis` 一起用，最大宽度分别是 `10rem` `14rem` `20rem` `100%`
- `line-clamp-2` `line-clamp-3` `line-clamp-4`
- `whitespace-nowrap` `break-words`
- `underline` `no-underline`

`break-words` 是 `overflow-wrap: break-word`。

## 边框、圆角、阴影、透明度、光标

- `border`：1px，颜色是 12% 的 `outline`
- `border-0`
- `rounded-sm` 0.125rem，`rounded` 0.25rem，`rounded-lg` 0.5rem，`rounded-full` 胶囊
- `shadow-none`，`shadow-sm` 对应 elevation 1，`shadow` 对应 elevation 2，`shadow-lg` 对应 elevation 3
- `opacity-0` `opacity-25` `opacity-50` `opacity-75` `opacity-100`
- `cursor-default` `cursor-pointer` `cursor-not-allowed`

## 过渡

```html
<div class="transition duration-300">...</div>
```

- `transition`：`all`，150ms
- `duration-150` `duration-300`：只改时长

这两个时长类不负责声明过渡属性。单独挂 `duration-300` 不会产生过渡。

## 搜索框

页面搜索用独立组件 `SearchInput`。胶囊样式在组件里。安装、属性和事件见组件自己的 README。

```bash
php nova.phar ui add searchInput
```

```html
<mdui-search-input variant="search-box" clearable label="搜索名称" placeholder="搜索名称"></mdui-search-input>
```


## 使用建议

1. 颜色用上面的语义色类，或者 `rgb(var(--mdui-color-primary))`。不要写死色值。
2. 次要文字用 `text-on-surface-variant`。
3. 要改工具类已经定死的值，去掉那个类，再写自己的规则。
4. 栅格列的 `class` 以 `col-` 开头，并写上小屏宽度。
