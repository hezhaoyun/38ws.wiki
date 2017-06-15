---
typora-copy-images-to: ipic
---
[TOC]
##### 

### 1. CSS常识

#### CSS结构

CSS由两部分组成，**Selector** 和 **Declaration** (Property/Value pairs)，如下图所示：

![img](http://www.runoob.com/images/selector.gif)

#### CSS的定义方式

CSS **Declaration**总是以分号(;)结束，声明组以大括号({})括起来:

```css
p {
  color:red;
  text-align:center;
}
```

### 2. CSS选择器

#### Id 选择器

可以为标有特定 id 的 HTML 元素指定特定的样式。

CSS 中 id 选择器以 "#" 来定义，以下的样式规则应用于元素属性 id="para1":

```css
#para1 {
  text-align:center;
  color:red;
}
```
#### Class 选择器

用于描述一组元素的样式，class 选择器在HTML中以class属性表示, 在 CSS 中以一个点"."号显示：

在以下的例子中，所有拥有 center 类的 HTML 元素均为居中：

```css
.center {
  text-align:center;
}
```

#### 结合使用Id和Class选择器

在以下实例中, 所有的 p 元素使用 class="center" 让该元素的文本居中:

```css
p.center {
  text-align:center;
}
```

### 3. CSS的定义

#### 外部样式表

每个页面使用 <link> 标签链接到样式表。 <link> 标签在（文档的）头部：

```html
<head>
<link rel="stylesheet" type="text/css" href="mystyle.css">
</head>
```

浏览器会从文件 mystyle.css 中读到样式声明，并根据它来格式文档。

> 文件不能包含任何的 html 标签。

#### 内部样式表

你可以使用 <style> 标签在文档头部定义内部样式表，就像这样:

```Html
<head>
<style>
hr {
  color:sienna;
}
p {
  margin-left:20px;
}
body {
  background-image:url("images/back40.gif");
}
</style>
</head>
```

#### 内联样式

当样式仅需要在一个元素上应用一次时，可以使用内联样式。

>  请慎用这种方法，由于要将表现和内容混杂在一起，内联样式会损失掉样式表的许多优势。

要使用内联样式，你需要在相关的标签内使用样式（style）属性。Style 属性可以包含任何 CSS 属性。本例展示如何改变段落的颜色和左外边距：

```Html
<p style="color:sienna;margin-left:20px">This is a paragraph.</p>
```

#### 多重样式

如果某些属性在不同的样式表中被同样的选择器定义，那么属性值将从更具体的样式表中被继承过来。 

例如，外部样式表拥有针对 h3 选择器的三个属性：

```css
h3 {
  color:red;
  text-align:left;
  font-size:8pt;
}
```

而内部样式表拥有针对 h3 选择器的两个属性：

```css
h3 {
  text-align:right;
  font-size:20pt;
}
```

假如拥有内部样式表的这个页面同时与外部样式表链接，那么 h3 得到的样式是：

```css
color:red;
text-align:right;
font-size:20pt;
```

即颜色属性将被继承于外部样式表，而文字排列（text-alignment）和字体尺寸（font-size）会被内部样式表中的规则取代。

#### 层叠次序

当同一个 HTML 元素被不止一个样式定义时，会使用哪个样式呢？

一般而言，所有的样式会根据下面的规则层叠于一个新的虚拟样式表中，其中数字 4 拥有最高的优先权。

1. 浏览器缺省设置
2. 外部样式表
3. 内部样式表（位于 <head> 标签内部）
4. 内联样式（在 HTML 元素内部）

因此，内联样式（在 HTML 元素内部）拥有最高的优先权。

### 4. CSS背景

CSS 背景属性用于定义HTML元素的背景：

- background-color
- background-image
- background-repeat
- background-attachment
- background-position

#### 背景颜色

background-color 属性定义了元素的背景颜色。

CSS 中，颜色值通常以以下方式定义:

- 十六进制 - 如："#ff0000" / "#f00"
- RGB - 如："rgb(255,0,0)"
- 颜色名称 - 如："red"

示例：

```css
h1 {
  background-color:#6495ed;
}
h1 {
  background-color:#666;
}
p {
  background-color:#rgb(255,0,0);
}
div {
  background-color:red;
}
```

#### 背景图像

background-image 属性描述了元素的背景图像。页面背景图片设置实例：

```Css
body {background-image:url('paper.gif');}
```

##### 水平或垂直平铺

默认情况下 background-image 属性会在页面的水平或者垂直方向平铺。

可以控制图像只在水平方向平铺 (repeat-x)或垂直方向平铺(repeat-y)，如以下实例：

```css
body {
  background-image:url('gradient2.png');
  background-repeat:repeat-x;
}
```

##### 设置定位与不平铺

如果你不想让图像平铺，你可以使用 background-repeat 属性，实例如下：

```css
body {
  background-image:url('img_tree.png');
  background-repeat:no-repeat;
}
```

为了让页面排版更加合理，不影响文本的阅读，我们可以利用 background-position 属性改变图像在背景中的位置，示例如下：

```Css
body {
  background-image:url('img_tree.png');
  background-repeat:no-repeat;
  background-position:right top;
}
```

#### 简写属性

在以上实例中我们可以看到页面的背景颜色通过了很多的属性来控制。为了简化这些属性的代码，我们可以将这些属性合并在同一个属性中。背景颜色的简写属性为 "background"，以下是示例：

```Css
body {
  background:#ffffff url('img_tree.png') no-repeat right top;
}
```

当使用简写属性时，属性值的顺序为：

- background-color
- background-image
- background-repeat
- background-attachment
- background-position

> 以上属性无需全部使用，你可以按照页面的实际需要使用。

#### 全部背景属性

| Property                                 | 描述                     |
| ---------------------------------------- | ---------------------- |
| [background](http://www.runoob.com/cssref/css3-pr-background.html) | 简写属性，作用是将背景属性设置在一个声明中。 |
| [background-attachment](http://www.runoob.com/cssref/pr-background-attachment.html) | 背景图像是否固定或者随着页面的其余部分滚动。 |
| [background-color](http://www.runoob.com/cssref/pr-background-color.html) | 设置元素的背景颜色。             |
| [background-image](http://www.runoob.com/cssref/pr-background-image.html) | 把图像设置为背景。              |
| [background-position](http://www.runoob.com/cssref/pr-background-position.html) | 设置背景图像的起始位置。           |
| [background-repeat](http://www.runoob.com/cssref/pr-background-repeat.html) | 设置背景图像是否及如何重复。         |

### 5. CSS 文本格式

#### 文本颜色

颜色属性被用来设置文字的颜色:

- 十六进制值 - 如: **＃FF0000**/**#f00**
- 一个RGB值 - 如: **RGB(255,0,0)**
- 颜色的名称 - 如: **red**

一个网页的背景颜色是指在主体内的选择，示例如下：

```Css
body {
  color:red;
}
h1 {
  color:#00ff00;
}
h2 {
  color:rgb(255,0,0);
}
```

参阅 [CSS 颜色值](http://www.runoob.com/cssref/css-colors-legal.html) 查看完整的颜色值。

参阅 [CSS预定义颜色名称](http://www.runoob.com/cssref/css-colornames.html) 表。

#### 文本的对齐方式

文本排列属性是用来设置文本的水平对齐方式。文本可居中或对齐到左或右，两端对齐。

当 text-align 设置为两端对齐 ("justify")时，每一行被展开为宽度相等，左，右外边距是对齐（如杂志和报纸）。示例如下：

```css
h1 {
  text-align:center;
}
p.date {
  text-align:right;
}
p.main {
  text-align:justify;
}
```

#### 文本修饰

text-decoration 属性用来设置或删除文本的装饰。可以这样装饰文字：

```Css
h1 {
  text-decoration:overline;
}
h2 {
  text-decoration:line-through;
}
h3 {
  text-decoration:underline;
}
a {
  /*删除链接的下划线*/
  text-decoration:none;
}
```

#### 文本转换

文本转换属性是用来指定在一个文本中的大写和小写字母。可用于所有字句变成大写或小写字母，或每个单词的首字母大写。

示例：

```css
p.uppercase {
  text-transform:uppercase;
}
p.lowercase {
  text-transform:lowercase;
}
p.capitalize {
  text-transform:capitalize;
}
```

#### 文本缩进

文本缩进属性是用来指定文本的第一行的缩进。示例如下：

```css
p {
  text-indent:50px;
}
```

#### 所有CSS文本属性。

| 属性                                       | 描述           |
| ---------------------------------------- | ------------ |
| [color](http://www.runoob.com/cssref/pr-text-color.html) | 设置文本颜色       |
| [direction](http://www.runoob.com/cssref/pr-text-direction.html) | 设置文本方向。      |
| [letter-spacing](http://www.runoob.com/cssref/pr-text-letter-spacing.html) | 设置字符间距       |
| [line-height](http://www.runoob.com/cssref/pr-dim-line-height.html) | 设置行高         |
| [text-align](http://www.runoob.com/cssref/pr-text-text-align.html) | 对齐元素中的文本     |
| [text-decoration](http://www.runoob.com/cssref/pr-text-text-decoration.html) | 向文本添加修饰      |
| [text-indent](http://www.runoob.com/cssref/pr-text-text-indent.html) | 缩进元素中文本的首行   |
| [text-shadow](http://www.runoob.com/cssref/css3-pr-text-shadow.html) | 设置文本阴影       |
| [text-transform](http://www.runoob.com/cssref/pr-text-text-transform.html) | 控制元素中的字母     |
| [unicode-bidi](http://www.runoob.com/cssref/pr-text-unicode-bidi.html) | 设置或返回文本是否被重写 |
| [vertical-align](http://www.runoob.com/cssref/pr-pos-vertical-align.html) | 设置元素的垂直对齐    |
| [white-space](http://www.runoob.com/cssref/pr-text-white-space.html) | 设置元素中空白的处理方式 |
| [word-spacing](http://www.runoob.com/cssref/pr-text-word-spacing.html) | 设置字间距        |

### 6. CSS 字体

CSS字体属性定义字体，加粗，大小，文字样式。

#### 字体系列

font-family 属性设置文本的字体系列。

多个字体名称作为一种"后备"机制，如果浏览器不支持第一种字体，他将尝试下一种字体。

有两种**类型**的字体名称：

- 指定字体名称，如："times"、"courier"、"arial"。
- 通用字体类族名称，如："serif"、"sans-serif"、"cursive"、"fantasy"、"monospace"

> 使用逗号分割每个值，并始终提供一个类族名称作为最后的选择。

示例：

```css
p {
  font-family:"Times New Roman", Times, serif;
}
```

#### Serif 和 Sans-serif 字体之间的区别

![Serif vs. Sans-serif](http://www.runoob.com/images/serif.gif)

> 在计算机屏幕上，sans-serif 字体被认为是比 serif 字体容易阅读

对于较常用的字体组合，看看我们的 [Web安全字体组合](http://www.runoob.com/cssref/css-websafe-fonts.html)。

#### 字体样式

font-style 主要是用于指定斜体文字的字体样式属性，这个属性有三个值：

- 正常 - 正常显示文本
- 斜体 - 以斜体字显示的文字
- 倾斜的文字 - 文字向一边倾斜（和斜体非常类似，但不太支持）

示例如下：

```css
p.normal {
  font-style:normal;
}
p.italic {
  font-style:italic;
}
p.oblique {
  font-style:oblique;
}
```

#### 字体大小

font-size 属性设置文本的大小。字体大小的值可以是绝对或相对的大小。

> 你不能通过调整字体大小使段落看上去像标题，或者使标题看上去像段落。
>
> 请使用正确的HTML标签，就<h1> - <h6>表示标题和<p>表示段落： 

* 绝对大小（确定了输出的物理尺寸时很有用）：
  * 设置一个指定大小的文本
  * 不允许用户在所有浏览器中改变文本大小
* 相对大小：
  * 相对于周围的元素来设置大小
  * 允许用户在浏览器中改变文字大小

> 如果你不指定字体的大小，其默认大小和普通文本段落一样，是16像素（16px=1em）。

##### 设置字体像素大小

设置文字的大小与像素，示例如下：

```css
h1 {
  font-size:40px;
}
h2 {
  font-size:30px;
}
p {
  font-size:14px;
}
```

> 上面的例子可以在 Internet Explorer 9, Firefox, Chrome, Opera, 和 Safari 中通过缩放浏览器调整文本大小。虽然可以通过浏览器的缩放工具调整文本大小，但是，这种调整是整个页面，而不仅仅是文本。

##### 设置字体em大小

em 是W3C建议的字体尺寸单位。1 em 和当前浏览器设置的字体大小相等。在浏览器中默认的文字大小是16px。

为了避免 Internet Explorer 中无法调整文本的问题，许多开发者使用 em 单位代替像素。

可以通过下面这个公式将像素转换为 em：px / 16 = em，示例如下：

```css
h1 {
  /* 40px / 16 = 2.5em */
  font-size:2.5em;
}
h2 {
  /* 30px / 16 = 1.875em */
  font-size:1.875em;
}
p {
  /* 14px / 16 = 0.875em */
  font-size:0.875em;
}
```

> 如果使用 em 单位，则可以在所有浏览器中调整文本大小。
>
> 不幸的是，仍然是IE浏览器的问题。调整文本的大小时，会比正常的尺寸更大或更小。

#### 使用百分比

使用百分比，设置字体的大小与浏览器中的字体大小的关系，例如下例 — 设置 <body>元素的字体大小为24px（浏览器默认16px)： 

```css
body {
  font-size:150%;
}
```

> 代码在所有浏览器中有效，可以显示相同的文本大小，并允许所有浏览器缩放文本的大小。

#### 所有CSS字体属性

| Property                                 | 描述                                       |
| ---------------------------------------- | ---------------------------------------- |
| [font](http://www.runoob.com/cssref/pr-font-font.html) | 在一个声明中设置所有的字体属性。顺序： "font-style font-variant font-weight font-size/line-height font-family"，其中 font-size和font-family的值是必需的。 |
| [font-family](http://www.runoob.com/cssref/pr-font-font-family.html) | 指定文本的字体系列                                |
| [font-size](http://www.runoob.com/cssref/pr-font-font-size.html) | 指定文本的字体大小                                |
| [font-style](http://www.runoob.com/cssref/pr-font-font-style.html) | 指定文本的字体样式                                |
| [font-variant](http://www.runoob.com/cssref/pr-font-font-variant.html) | 以小型大写字体或者正常字体显示文本。                       |
| [font-weight](http://www.runoob.com/cssref/pr-font-weight.html) | 指定字体的粗细。                                 |

### 7. CSS 链接

#### 链接样式

链接的样式，可以用任何CSS属性（如颜色，字体，背景等）。

特别的链接，可以有不同的样式，这取决于他们是什么状态。这四个链接状态是： 

- a:link - 正常，未访问过的链接
- a:visited - 用户已访问过的链接
- a:hover - 当用户鼠标放在链接上时
- a:active - 链接被点击的那一刻

示例：

```css
a:link {
  color:#000000;
}
a:visited {
  color:#00FF00;
}
a:hover {
  color:#FF00FF;
}
a:active {
  color:#0000FF;
}
```

当设置为若干链路状态的样式，也有一些顺序规则：

- a:hover 必须跟在 a:link 和 a:visited 后面
- a:active 必须跟在 a:hover 后面

#### 常见的链接样式

text-decoration 属性主要用于删除链接中的下划线：

```css
a:link {
  text-decoration:none;
}
a:visited {
  text-decoration:none;
}
a:hover {
  text-decoration:underline;
}
a:active {
  text-decoration:underline;
}
```

背景颜色属性指定链接背景色：

```css
a:link {
  background-color:#B2FF99;
}
a:visited {
  background-color:#FFFF85;
}
a:hover {
  background-color:#FF704D;
}
a:active {
  background-color:#FF704D;
}
```

### 8. CSS 列表

CSS列表属性作用如下：

- 设置不同的列表项标记为有序列表
- 设置不同的列表项标记为无序列表
- 设置列表项标记为图像

#### 列表类型

在HTML中，有两种类型的列表：

- 无序列表 - 列表项标记用特殊图形（如小黑点、小方框等）
- 有序列表 - 列表项的标记有数字或字母

使用CSS，可以列出进一步的样式，并可用图像作列表项标记。

#### 不同的列表项标记

list-style-type 属性指定列表项标记的类型是：

```css
ul.a {
  list-style-type: circle;
}
ul.b {
  list-style-type: square;
}

ol.c {
  list-style-type: upper-roman;
}
ol.d {
  list-style-type: lower-alpha;
}
```

#### 作为列表项标记的图像

要指定列表项标记的图像，使用列表样式图像属性：

```css
ul {
  list-style-image:url('sqpurple.gif');
}
```

> 上面的例子在所有浏览器中显示并不相同，IE和Opera显示图像标记比火狐，Chrome和Safari更高一点点。
>
> 如果你想在所有的浏览器放置同样的形象标志，就应使用浏览器兼容性解决方案，过程如下

#### 浏览器兼容性解决方案

同样在所有的浏览器，下面的例子会显示的图像标记：

```css
ul {
  list-style-type: none;
  padding: 0px;
  margin: 0px;
}
ul li {
  background-image: url(sqpurple.gif);
  background-repeat: no-repeat;
  background-position: 0px 5px;
  padding-left: 14px;
}
```

#### 所有的CSS列表属性

| 属性                                       | 描述                                       |
| ---------------------------------------- | ---------------------------------------- |
| [list-style](http://www.runoob.com/cssref/pr-list-style.html) | 简写属性，属性顺序：list-style-type  list-style-position list-style-image |
| [list-style-image](http://www.runoob.com/cssref/pr-list-style-image.html) | 将图象设置为列表项标志。                             |
| [list-style-position](http://www.runoob.com/cssref/pr-list-style-position.html) | 设置列表中列表项标志的位置。                           |
| [list-style-type](http://www.runoob.com/cssref/pr-list-style-type.html) | 设置列表项标志的类型。                              |

### 9. CSS 表格


#### 表格边框

指定CSS表格边框，使用 border 属性。

下面的例子指定了一个表格的 th 和 td 元素的黑色边框：

```css
table, th, td {
  border: 1px solid black;
}
```

#### 折叠边框

在上面的例子中的表格有双边框。这是因为表和 th / td 元素有独立的边界。为了显示一个表的单个边框，使用 border-collapse 属性。它设置表格的边框是否被折叠成一个单一的边框或隔开：

```css
table {
  border-collapse:collapse;
}
table, th, td {
  border: 1px solid black;
}
```

#### 表格宽度和高度

width 和 height 属性定义表格的宽度和高度。下面的例子是设置 100％ 的宽度，50px 的 th 元素的高度的表格：

```Css
table {
  width:100%;
}
th {
  height:50px;
}
```

#### 表格文字对齐

text-align 属性设置文本的水平对齐方式，像左，右，或中心。vertical-align 属性设置垂直对齐，比如顶部，底部或中间：

```css
td {
  height:50px;
  text-align:right;
  vertical-align:bottom;
}
```

#### 表格填充

如果在表的内容中控制空格之间的边框，应使用 td 和 th 元素的填充属性：

```css
td {
  padding:15px;
}
```

#### 表格颜色

下面的例子指定边框的颜色，和 th 元素的文本和背景颜色：

```css
table, td, th {
  border:1px solid green;
}
th {
  color:white;
  background-color:green;
}
```

### 10. CSS 盒子模型

------

#### CSS 盒子模型(Box Model)

在CSS中，Box Model 这一术语是用来设计和布局时使用，看下面的图片：

![CSS box-model](http://www.runoob.com/images/box-model.gif)

不同部分的说明：

- **Margin(外边距)** - 清除边框外的区域，外边距是透明的。
- **Border(边框)** - 围绕在内边距和内容外的边框。
- **Padding(内边距)** - 清除内容周围的区域，内边距是透明的。
- **Content(内容)** - 盒子的内容，显示文本和图像。

#### 元素的宽度和高度

当您指定一个CSS元素的宽度和高度属性时，你只是设置内容区域的宽度和高度，不包括了填充、边框和边距。

下面的例子中的元素的总宽度为 300px：

```css
div {
  width: 300px;
  border: 25px solid green;
  padding: 25px;
  margin: 25px;
}
```

最终元素的总宽度计算公式是这样的：

```
总元素的宽度 = 宽度 + 左填充 + 右填充 + 左边框 + 右边框 + 左边距 + 右边距
```

元素的总高度最终计算公式是这样的：

```
总元素的高度 = 高度 + 顶部填充 + 底部填充 + 上边框 + 下边框 + 上边距 + 下边距
```

#### 浏览器的兼容性问题

大多数浏览器都会按照上面的图示来呈现内容。然而 IE 5 和 6 的呈现却是不正确的。

根据 W3C 的规范，元素内容占据的空间是由 width 属性设置的，而内容周围的 padding 和 border 值是另外计算的。

不幸的是，IE5.X 和 6 在怪异模式中使用自己的非标准模型。这些浏览器的 width 属性不是内容的宽度，而是内容、内边距和边框的宽度的总和。

虽然有方法解决这个问题。但是目前最好的解决方案是回避这个问题。也就是，不要给元素添加具有指定宽度的内边距，而是尝试将内边距或外边距添加到元素的父元素和子元素。

IE8 及更早IE版本不支持 填充的宽度和边框的宽度属性设。

解决IE8及更早版本不兼容问题可以在HTML页面声明 <!DOCTYPE html>即可。

### 11. CSS 边框

## 边框样式

border-style 边框样式属性指定要显示什么样的边界：

- none: 无边框 - 默认
- dotted: 定义一个点线边框
- dashed: 定义一个虚线边框
- solid: 定义实线边框
- double: 定义两个边框。 两个边框的宽度和 border-width 的值相同
- groove: 定义 3D 沟槽边框。效果取决于边框的颜色值
- ridge: 定义 3D 脊边框。效果取决于边框的颜色值
- inset: 定义一个 3D 的嵌入边框。效果取决于边框的颜色值
- outset: 定义一个 3D 突出边框。效果取决于边框的颜色值

#### 边框宽度

您可以通过 border-width 属性为边框指定宽度。为边框指定宽度有两种方法：

* 指定长度值，比如 2px 或 0.1em (单位为 px, pt, cm, em 等)
* 使用 thick 、medium（默认值） 和 thin

> CSS 没有定义 3 个关键字的具体宽度，所以一个用户可能把 thick 、medium 和 thin 分别设置为等于 5px、3px 和 2px，而另一个用户则分别设置为 3px、2px 和 1px。

```css
p.one {
  border-style:solid;
  border-width:5px;
}
p.two {
  border-style:solid;
  border-width:medium;
}
```

#### 边框颜色

border-color 属性用于设置边框的颜色。可以设置的颜色：

- name - 指定颜色的名称，如 "red"
- RGB - 指定 RGB 值, 如 "rgb(255,0,0)"
- Hex - 指定16进制值, 如 "#ff0000"

> 您还可以设置边框的颜色为"transparent"。

示例：

```css
p.one {
  border-style:solid;
  border-color:red;
}
p.two {
  border-style:solid;
  border-color:#98bf21;
}
```

> border-color 单独使用是不起作用的，必须得先使用 border-style 来设置边框样式。

#### 边框-单独设置各边

在CSS中，可以指定不同的侧面不同的边框：

```css
p {
  border-top-style:dotted;
  border-right-style:solid;
  border-bottom-style:dotted;
  border-left-style:solid;
}
```

border-style 属性可以有1-4个值：

- border-style:dotted solid double dashed;

  上边框是 dotted右边框是 solid底边框是 double左边框是 dashed

- border-style:dotted solid double;

  上边框是 dotted左、右边框是 solid底边框是 double

- border-style:dotted solid;

  上、底边框是 dotted右、左边框是 solid

- border-style:dotted;

  四面边框是 dotted

#### 边框-简写属性

上面的例子用了很多属性来设置边框。你也可以在一个属性 border 中设置边框。可以在"border"属性中设置：

- border-width
- border-style (required)
- border-color

示例：

```css
border:5px solid red;
```

#### CSS 边框属性

| 属性                                       | 描述                                    |
| ---------------------------------------- | ------------------------------------- |
| [border](http://www.runoob.com/cssref/pr-border.html) | 简写属性，用于把针对四个边的属性设置在一个声明。              |
| [border-style](http://www.runoob.com/cssref/pr-border-style.html) | 用于设置元素所有边框的样式，或者单独地为各边设置边框样式。         |
| [border-width](http://www.runoob.com/cssref/pr-border-width.html) | 简写属性，用于为元素的所有边框设置宽度，或者单独地为各边边框设置宽度。   |
| [border-color](http://www.runoob.com/cssref/pr-border-color.html) | 简写属性，设置元素的所有边框中可见部分的颜色，或为 4 个边分别设置颜色。 |
| [border-bottom](http://www.runoob.com/cssref/pr-border-bottom.html) | 简写属性，用于把下边框的所有属性设置到一个声明中。             |
| [border-bottom-color](http://www.runoob.com/cssref/pr-border-bottom-color.html) | 设置元素的下边框的颜色。                          |
| [border-bottom-style](http://www.runoob.com/cssref/pr-border-bottom-style.html) | 设置元素的下边框的样式。                          |
| [border-bottom-width](http://www.runoob.com/cssref/pr-border-bottom-width.html) | 设置元素的下边框的宽度。                          |
| [border-left](http://www.runoob.com/cssref/pr-border-left.html) | 简写属性，用于把左边框的所有属性设置到一个声明中。             |
| [border-left-color](http://www.runoob.com/cssref/pr-border-left-color.html) | 设置元素的左边框的颜色。                          |
| [border-left-style](http://www.runoob.com/cssref/pr-border-left-style.html) | 设置元素的左边框的样式。                          |
| [border-left-width](http://www.runoob.com/cssref/pr-border-left-width.html) | 设置元素的左边框的宽度。                          |
| [border-right](http://www.runoob.com/cssref/pr-border-right.html) | 简写属性，用于把右边框的所有属性设置到一个声明中。             |
| [border-right-color](http://www.runoob.com/cssref/pr-border-right-color.html) | 设置元素的右边框的颜色。                          |
| [border-right-style](http://www.runoob.com/cssref/pr-border-right-style.html) | 设置元素的右边框的样式。                          |
| [border-right-width](http://www.runoob.com/cssref/pr-border-right-width.html) | 设置元素的右边框的宽度。                          |
| [border-top](http://www.runoob.com/cssref/pr-border-top.html) | 简写属性，用于把上边框的所有属性设置到一个声明中。             |
| [border-top-color](http://www.runoob.com/cssref/pr-border-top-color.html) | 设置元素的上边框的颜色。                          |
| [border-top-style](http://www.runoob.com/cssref/pr-border-top-style.html) | 设置元素的上边框的样式。                          |
| [border-top-width](http://www.runoob.com/cssref/pr-border-top-width.html) | 设置元素的上边框的宽度。                          |

### 12. CSS 轮廓（outline）

轮廓（outline）是绘制于元素周围的一条线，位于边框边缘的外围，可起到突出元素的作用。

轮廓（outline）属性指定元素轮廓的样式、颜色和宽度。

#### 所有CSS 轮廓（outline）属性

"CSS" 列中的数字表示哪个CSS版本定义了该属性(CSS1 或者CSS2)。 

| 属性                                       | 说明              | 值                                        | CSS  |
| ---------------------------------------- | --------------- | ---------------------------------------- | :--: |
| [outline](http://www.runoob.com/cssref/pr-outline.html) | 在一个声明中设置所有的轮廓属性 | *outline-color outline-style outline-width* inherit |  2   |
| [outline-color](http://www.runoob.com/cssref/pr-outline-color.html) | 设置轮廓的颜色         | *color-name hex-number rgb-number* invert inherit |  2   |
| [outline-style](http://www.runoob.com/cssref/pr-outline-style.html) | 设置轮廓的样式         | none dotted dashed solid double groove ridge inset outset inherit |  2   |
| [outline-width](http://www.runoob.com/cssref/pr-outline-width.html) | 设置轮廓的宽度         | thin medium thick *length* inherit       |  2   |

### 13. CSS Margin(外边距)

margin清除周围的元素（外边框）的区域。margin没有背景颜色，是完全透明的

margin可以单独改变元素的上，下，左，右边距。也可以一次改变所有的属性。

#### 可能的值

| 值        | 说明                         |
| -------- | -------------------------- |
| auto     | 设置浏览器边距。这样做的结果会依赖于浏览器      |
| *length* | 定义一个固定的margin（使用像素，pt，em等） |
| *%*      | 定义一个使用百分比的边距               |

> Margin可以使用负值，重叠的内容。

#### Margin - 单边外边距属性

在CSS中，它可以指定不同的侧面不同的边距：

```css
margin-top:100px;
margin-bottom:100px;
margin-right:50px;
margin-left:50px;
```

为了缩短代码，有可能使用一个属性中margin指定的所有边距属性。这就是所谓的缩写属性。

margin 属性可以有1 ~ 4 个值：

- margin:25px 50px 75px 100px;

  上边距为25px，右边距为50px，下边距为75px，左边距为100px

- margin:25px 50px 75px;

  上边距为25px，左右边距为50px，下边距为75px

- margin:25px 50px;

  上下边距为25px，左右边距为50px

- margin:25px;

  所有的4个边距都是25px

#### 所有的CSS边距属性

| 属性                                       | 描述                    |
| ---------------------------------------- | --------------------- |
| [margin](http://www.runoob.com/cssref/pr-margin.html) | 简写属性。在一个声明中设置所有外边距属性。 |
| [margin-bottom](http://www.runoob.com/cssref/pr-margin-bottom.html) | 设置元素的下外边距。            |
| [margin-left](http://www.runoob.com/cssref/pr-margin-left.html) | 设置元素的左外边距。            |
| [margin-right](http://www.runoob.com/cssref/pr-margin-right.html) | 设置元素的右外边距。            |
| [margin-top](http://www.runoob.com/cssref/pr-margin-top.html) | 设置元素的上外边距。            |

### 14. CSS Padding（填充）

CSS Padding（填充）属性定义元素边框与元素内容之间的空间。

当元素的 Padding（填充）被清除时，所"释放"的区域将会受到元素背景颜色的填充。

单独使用填充属性可以改变上下左右的填充。缩写填充属性也可以使用，一旦改变一切都改变。

#### 可能的值

| 值        | 说明                      |
| -------- | ----------------------- |
| *length* | 定义一个固定的填充(像素, pt, em,等) |
| *%*      | 使用百分比值定义一个填充            |

#### 填充- 单边内边距属性

在CSS中，它可以指定不同的侧面不同的填充：

```Css
padding-top:25px;
padding-bottom:25px;
padding-right:50px;
padding-left:50px;
```

为了缩短代码，它可以在一个属性中指定的所有填充属性。这就是所谓的缩写属性。所有的填充属性的缩写属性是"padding":

padding 属性，可以有 1 ~ 4 个值：

* padding:25px 50px 75px 100px;

  上填充为25px，右填充为50px，下填充为75px，左填充为100px

* padding:25px 50px 75px;

  上填充为25px，左右填充为50px，下填充为75px

* padding:25px 50px;

  上下填充为25px，左右填充为50px

* padding:25px;**

  所有的填充都是25px

#### 所有的CSS填充属性

| 属性                                       | 说明                    |
| ---------------------------------------- | --------------------- |
| [padding](http://www.runoob.com/cssref/pr-padding.html) | 使用缩写属性设置在一个声明中的所有填充属性 |
| [padding-bottom](http://www.runoob.com/cssref/pr-padding-bottom.html) | 设置元素的底部填充             |
| [padding-left](http://www.runoob.com/cssref/pr-padding-left.html) | 设置元素的左部填充             |
| [padding-right](http://www.runoob.com/cssref/pr-padding-right.html) | 设置元素的右部填充             |
| [padding-top](http://www.runoob.com/cssref/pr-padding-top.html) | 设置元素的顶部填充             |

### 15. CSS 分组/嵌套 选择器

#### 分组选择器

在样式表中有很多具有相同样式的元素。为了尽量减少代码，你可以使用分组选择器。

使用分组选择器前：

```css
h1 {
  color:green;
}
h2 {
  color:green;
}
p {
  color:green;
}
```

使用分组选择器：

```css
h1, h2, p {
  color:green;
}
```

#### 嵌套选择器

在下面的例子设置了三个样式：

- 为所有 p 元素指定一个样式
- 为所有 class="marked" 的元素指定一个样式
- 为所有 class="marked" 元素内的 p 元素指定一个样式

示例：

```css
p {
  color:blue;
  text-align:center;
}
.marked {
  background-color:red;
}
.marked p {
  color:white;
}
```

### 16. CSS 尺寸 (Dimension)

| 属性                                       | 描述         |
| ---------------------------------------- | ---------- |
| [height](http://www.runoob.com/cssref/pr-dim-height.html) | 设置元素的高度。   |
| [line-height](http://www.runoob.com/cssref/pr-dim-line-height.html) | 设置行高。      |
| [max-height](http://www.runoob.com/cssref/pr-dim-max-height.html) | 设置元素的最大高度。 |
| [max-width](http://www.runoob.com/cssref/pr-dim-max-width.html) | 设置元素的最大宽度。 |
| [min-height](http://www.runoob.com/cssref/pr-dim-min-height.html) | 设置元素的最小高度。 |
| [min-width](http://www.runoob.com/cssref/pr-dim-min-width.html) | 设置元素的最小宽度。 |
| [width](http://www.runoob.com/cssref/pr-dim-width.html) | 设置元素的宽度。   |

### 17. CSS Display(显示) 与 Visibility（可见性）

------

display 属性设置一个元素应如何显示，visibility 属性指定一个元素应可见还是隐藏。

#### 隐藏元素

隐藏一个元素有两种方法：

* 把 display 属性设置为 "none"

  隐藏元素，被隐藏的元素不会占用任何空间

* 或把 visibility 属性设置为 "hidden"

  隐藏元素，但仍占用与隐藏前一样的空间

实例：

```css
h1.hidden {visibility:hidden;}
h2.hidden {display:none;}
```

#### CSS Display - 块和内联元素

HTML中的元素按布局特性分为两种：

* 块元素

  占用了全部宽度，在前后都是换行符。常见的块元素有 <h1> <p> <div>

* 内联元素

  只需要必要的宽度，不强制换行。常见的内联元素有：<span> <a>

#### 如何改变一个元素显示

可以更改内联元素和块元素，反之亦然，可以使页面看起来是以一种特定的方式组合，并仍然遵循web标准。

下面的示例把列表项显示为内联元素：

```css
li {
  display:inline;
}
```

下面的示例把 span 元素作为块元素：

```css
span {
  display:block;
}
```

### 18. CSS Positioning(定位)

position 属性指定了元素的定位类型，它有四个可选值：

- static - 默认值
- relative
- fixed
- absolute

> 设定position属性后，元素可以使用的 top，bottom，left 和 right 属性定位。

#### Static 定位

HTML元素的默认值，即没有定位，元素出现在正常的流中。

> 静态定位的元素不会受到 top, bottom, left, right 影响。

#### Fixed 定位

元素的位置相对于浏览器窗口是固定的，即使窗口滚动它也不会移动：

```css
p.pos_fixed {
  position:fixed;
  top:30px;
  right:5px;
}
```

注意：

* Fixed 定位使元素的位置与文档流无关，因此不占据空间。
* Fixed 定位的元素和其他元素重叠。

> Fixed 定位在 IE7 和 IE8 下需要描述 !DOCTYPE 才能支持.

#### Relative 定位

相对定位，是相对元素的正常位置的：

```Css
h2.pos_left {
  position:relative;
  left:-20px;
}
h2.pos_right {
  position:relative;
  left:20px;
}
```

注意：

可以移动的相对定位元素的内容和相互重叠的元素，它原本所占的空间不会改变：

```css
h2.pos_top {
  position:relative;
  top:-50px;
}
```

> 相对定位元素经常被用来作为绝对定位元素的容器块。

#### Absolute 定位

绝对定位的元素的位置相对于最近的已定位父元素，如果元素没有已定位的父元素，那么它的位置相对于<html>:

```Css
h2 {
  position:absolute;
  left:100px;
  top:150px;
}
```

注意：

* Absolutely 定位使元素的位置与文档流无关，因此不占据空间。
* Absolutely 定位的元素和其他元素重叠。

#### 重叠的元素

元素的定位与文档流无关，所以它们可以覆盖页面上的其它元素

z-index 属性指定了一个元素的堆叠顺序，具有更高堆叠顺序的元素总是在较低的堆叠顺序元素的上面。

一个元素可以有正数或负数的堆叠顺序：

```Css
img {
  position:absolute;
  left:0px;
  top:0px;
  z-index:-1;
}
```

> 如果两个定位元素重叠，没有指定 z - index，最后定位在HTML代码中的元素将被显示在最前面。

#### 所有的CSS定位属性

"CSS" 列中的数字表示哪个CSS(CSS1 或者CSS2)版本定义了该属性。 

| 属性                                       | 说明                             | 值                                        | CSS  |
| ---------------------------------------- | ------------------------------ | ---------------------------------------- | :--: |
| [bottom](http://www.runoob.com/cssref/pr-pos-bottom.html) | 定义了定位元素下外边距边界与其包含块下边界之间的偏移。    | auto *length%* inherit                   |  2   |
| [clip](http://www.runoob.com/cssref/pr-pos-clip.html) | 剪辑一个绝对定位的元素                    | *shape* auto inherit                     |  2   |
| [cursor](http://www.runoob.com/cssref/pr-class-cursor.html) | 显示光标移动到指定的类型                   | *url* auto crosshair default pointer move e-resize ne-resize nw-resize n-resize se-resize sw-resize s-resize w-resize text wait help |  2   |
| [left](http://www.runoob.com/cssref/pr-pos-left.html) | 定义了定位元素左外边距边界与其包含块左边界之间的偏移。    | auto *length%* inherit                   |  2   |
| [overflow](http://www.runoob.com/cssref/pr-pos-overflow.html) | 设置当元素的内容溢出其区域时发生的事情。           | auto hidden scroll visible inherit       |  2   |
| [overflow-y](http://www.runoob.com/css/cssref/css3-pr-overflow-y.html) | 指定如何处理顶部/底部边缘的内容溢出元素的内容区域      | auto hidden scroll visible no-display no-content |  2   |
| [overflow-x](http://www.runoob.com/css/cssref//cssref/css3-pr-overflow-x.html) | 指定如何处理右边/左边边缘的内容溢出元素的内容区域      | auto hidden scroll visible no-display no-content |  2   |
| [position](http://www.runoob.com/cssref/pr-class-position.html) | 指定元素的定位类型                      | absolute fixed relative static inherit   |  2   |
| [right](http://www.runoob.com/cssref/pr-pos-right.html) | 定义了定位元素右外边距边界与其包含块右边界之间的偏移。    | auto *length%* inherit                   |  2   |
| [top](http://www.runoob.com/cssref/pr-pos-top.html) | 定义了一个定位元素的上外边距边界与其包含块上边界之间的偏移。 | auto *length%* inherit                   |  2   |
| [z-index](http://www.runoob.com/cssref/pr-pos-z-index.html) | 设置元素的堆叠顺序                      | *number* auto inherit                    |  2   |

### 19. CSS Float(浮动)

CSS 的 Float（浮动），会使元素向左或向右移动，其周围的元素也会重新排列。

Float（浮动），往往是用于图像，但它在布局时一样非常有用。

#### 元素怎样浮动

元素的水平方向浮动，意味着元素只能左右移动而不能上下移动。

一个浮动元素会尽量向左或向右移动，直到它的外边缘碰到包含框或另一个浮动框的边框为止。

浮动元素之后的元素将围绕它。

浮动元素之前的元素将不会受到影响。

如果图像是右浮动，下面的文本流将环绕在它左边。

[实例](http://www.runoob.com/try/try.php?filename=trycss_float)

#### 彼此相邻的浮动元素

如果你把几个浮动的元素放到一起，如果有空间的话，它们将彼此相邻。

在这里，我们对图片廊使用 float 属性：

[实例](http://www.runoob.com/try/try.php?filename=trycss_float_elements)

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8"> 
<title>菜鸟教程(runoob.com)</title> 
<style>
.thumbnail 
{
	float:left;
	margin:5px;
}
</style>
</head>

<body>
<h3>图片库</h3>
<p>试着调整窗口,看看当图片没有足够的空间会发生什么。</p>
<img class="thumbnail" src="/images/klematis_small.jpg">
<img class="thumbnail" src="/images/klematis2_small.jpg">
<img class="thumbnail" src="/images/klematis3_small.jpg">
<img class="thumbnail" src="/images/klematis4_small.jpg">
<img class="thumbnail" src="/images/klematis_small.jpg">
<img class="thumbnail" src="/images/klematis2_small.jpg">
<img class="thumbnail" src="/images/klematis3_small.jpg">
<img class="thumbnail" src="/images/klematis4_small.jpg">
</body>
</html>
```

支持效果：

![DD859772-39C2-4C26-A82A-B64638A5C054](http://ww3.sinaimg.cn/large/006tKfTcgy1ffgg5n7dnvj30x40l2nf2.jpg)

#### 清除浮动 - 使用 clear

元素浮动之后，周围的元素会重新排列，为了避免这种情况，使用 clear 属性。

clear 属性指定元素两侧不能出现浮动元素。

使用 clear 属性往文本中添加图片廊：

[示例](http://www.runoob.com/try/try2.php?filename=trycss_float_clear)

#### CSS 中所有的浮动属性

"CSS" 列中的数字表示不同的 CSS 版本（CSS1 或 CSS2）定义了该属性。

| 属性                                       | 描述                | 值                            | CSS  |
| ---------------------------------------- | ----------------- | ---------------------------- | ---- |
| [clear](http://www.runoob.com/cssref/pr-class-clear.html) | 指定不允许元素周围有浮动元素。   | left right both none inherit | 1    |
| [float](http://www.runoob.com/cssref/pr-class-float.html) | 指定一个盒子（元素）是否可以浮动。 | left right none inherit      | 1    |

### 20. CSS 水平对齐(Horizontal Align)

在CSS中，有几个属性用于元素水平对齐。

#### 块元素对齐

块元素占用了全宽，前后都是换行符。块元素的例子：<h1> <p> <div>

在这一章中，我们会告诉你块元素如何水平对齐布局。

> 文本对齐，请参阅 [CSS文本](http://www.runoob.com/css/css-text.html) 章节。

#### 中心对齐，使用 margin 属性

块元素可以把左右页边距设置为"自动"对齐，这样块元素就会被水平居中显示：

```css
.center {
  margin-left:auto;
  margin-right:auto;
  width:70%;
  background-color:#b0e0e6;
}
```

> 在 IE8 中使用 margin:auto 属性无法正常工作，除非声明 **!DOCTYPE **
>
> 如果宽度是100％，对齐是没有效果的。
>
> IE5中块元素有一个margin处理BUG。为了使上述例子能工作，在IE5中，需要添加一些额外的代码，[实例](http://www.runoob.com/try/try.php?filename=trycss_align_container_ie5)。

------

#### 使用 position 属性设置左右对齐

元素对齐的方法之一是使用绝对定位：

```css
.right {
  position:absolute;
  right:0px;
  width:300px;
  background-color:#b0e0e6;
}
```

> 绝对定位与文档流无关，所以它们可以覆盖页面上的其它元素。

#### Crossbrowser 兼容性问题

IE8 和早期有一个问题，当使用 position 属性时，如果一个容器元素（在本例中<div class="container">）指定了宽度，而 !DOCTYPE声明缺失，IE8和早期版本会在右边增添 17px 的 margin。这似乎是一个滚动的预留空间。

> 使用 position 属性时始终设置在 !DOCTYPE 声明中！

#### 使用float属性设置左，右对齐

使用float属性是对齐元素的方法之一：

```css
.right {
  float:right;
  width:300px;
  background-color:#b0e0e6;
}
```

#### Crossbrowser兼容性问题

IE8和早期有一个问题，当使用float属性时。如果一个容器元素（在本例中<div class="container">）指定的宽度，!DOCTYPE声明是缺失，IE8和早期版本会在右边增添17px的margin。这似乎是一个滚动的预留空间。

> 使用float属性时始终设置在DOCTYPE声明中！

### 21. CSS 组合选择符

CSS组合选择符包括各种简单选择符的组合方式。在 CSS3 中包含了四种组合方式：

- 后代选取器（以空格分隔）
- 子元素选择器（以大于号分隔）
- 相邻兄弟选择器（以加号分隔）
- 普通兄弟选择器（以破折号分隔）

#### 后代选取器

以下实例选取所有插入到 <div> 元素中的 <p> 元素: 

```css
div p {
  background-color:yellow;
}
```

#### 子元素选择器

以下实例选择了<div>元素中所有直接子元素 <p> ：

```css
div > p {
  background-color:yellow;
}
```

#### 相邻的下一个兄弟 选择器

如果需要选择紧接在另一个元素后的元素，而且二者有相同的父元素，可以使用相邻兄弟选择器（Adjacent sibling selector）。

以下实例选取了所有位于 <div> 元素后的第一个 <p> 元素:

```css
div + p {
  background-color:yellow;
}
```

#### 相邻所有后续兄弟 选择器

普通兄弟选择器选取所有指定元素的相邻兄弟元素。

以下实例选取了所有 <div> 元素后的所有兄弟元素 <p> : 

```css
div ~ p {
  background-color:yellow;
}
```

### 22. CSS 伪类(Pseudo-classes)

CSS伪类是用来添加一些选择器的特殊效果，例如 anchor 的 :link :visited :hover :active。

#### anchor 伪类

在支持 CSS 的浏览器中，链接的不同状态都可以以不同的方式显示：

```css
a:link {
  color:#FF0000;
}
a:visited {
  color:#00FF00;
}
a:hover {
  color:#FF00FF;
}
a:active {
  color:#0000FF;
}
```

> 在CSS定义中，a:hover 必须被置于 a:link 和 a:visited 之后，才是有效的。
>
> 在 CSS 定义中，a:active 必须被置于 a:hover 之后，才是有效的。
>
> 伪类的名称不区分大小写。

#### 伪类和CSS类

伪类可以与 CSS 类配合使用：

```Html
<style>
a.red:visited { color:#FF0000; }
</style>
<a class="red" href="css-syntax.html">CSS Syntax</a>
```

如果在上面的例子的链接已被访问，它会显示为红色。

#### CSS - :first - child 伪类

您可以使用 :first-child 伪类来选择元素的第一个子元素：

```html
<html>
  <head>
    <style>
      p:first-child { color:blue; }
    </style>
  </head>
  <body>
    <p>I am a strong man.</p>
    <p>I am a strong man.</p>
  </body>
</html>
```

> 在IE8的之前版本必须声明[](http://www.runoob.com/tags/tag-doctype.html) ，这样 :first-child 才能生效。

#### 匹配所有<p> 元素中的第一个 <i> 元素

在下面的例子中，选择相匹配的所有<p>元素的第一个 <i> 元素：

```html
<html>
  <head>
    <style>
      p > i:first-child {
        color:blue;
      }
    </style>
  </head>
  <body>
    <p>I am a <i>strong</i> man. I am a <i>strong</i> man.</p>
    <p>I am a <i>strong</i> man. I am a <i>strong</i> man.</p>
  </body>
</html>
```

#### CSS - :lang 伪类

:lang 伪类使你有能力为不同的语言定义特殊的规则

在下面的例子中，:lang 类为属性值为 no 的 q 元素定义引号的类型：

```html
<html>
  <head>
    <style>
      q:lang(no) {
        quotes: "~" "~";
      }
    </style>
  </head>
  <body>
    <p>Some text <q lang="no">A quote in a paragraph</q> Some text.</p>
  </body>
</html>
```

> IE8必须声明[](http://www.runoob.com/tags/tag-doctype.html)才能支持;lang伪类。

#### 所有CSS伪类/元素

| 选择器                                      | 示例                    | 示例说明                        |
| ---------------------------------------- | --------------------- | --------------------------- |
| [:checked](http://www.runoob.com/cssref/sel-checked.html) | input:checked         | 选择所有选中的表单元素                 |
| [:disabled](http://www.runoob.com/css/cssref/sel-disabled.html) | input:disabled        | 选择所有禁用的表单元素                 |
| [:empty](http://www.runoob.com/cssref/sel-empty.html) | p:empty               | 选择所有没有子元素的p元素               |
| [:enabled](http://www.runoob.com/cssref/sel-enable.html) | input:enabled         | 选择所有启用的表单元素                 |
| [:first-of-type](http://www.runoob.com/cssref/sel-first-of-type.html) | p:first-of-type       | 选择每个父元素是p元素的第一个p子元素         |
| [:in-range](http://www.runoob.com/cssref/sel-in-range.html) | input:in-range        | 选择元素指定范围内的值                 |
| [:invalid](http://www.runoob.com/cssref/sel-invalid.html) | input:invalid         | 选择所有无效的元素                   |
| [:last-child](http://www.runoob.com/cssref/sel-last-child.html) | p:last-child          | 选择所有p元素的最后一个子元素             |
| [:last-of-type](http://www.runoob.com/cssref/sel-last-of-type.html) | p:last-of-type        | 选择每个p元素是其母元素的最后一个p元素        |
| [:not(selector)](http://www.runoob.com/cssref/sel-not.html) | :not(p)               | 选择所有p以外的元素                  |
| [:nth-child(n)](http://www.runoob.com/cssref/sel-nth-child.html) | p:nth-child(2)        | 选择所有p元素的第二个子元素              |
| [:nth-last-child(n)](http://www.runoob.com/cssref/sel-nth-last-child.html) | p:nth-last-child(2)   | 选择所有p元素倒数的第二个子元素            |
| [:nth-last-of-type(n)](http://www.runoob.com/cssref/sel-nth-last-of-type.html) | p:nth-last-of-type(2) | 选择所有p元素倒数的第二个为p的子元素         |
| [:nth-of-type(n)](http://www.runoob.com/cssref/sel-nth-of-type.html) | p:nth-of-type(2)      | 选择所有p元素第二个为p的子元素            |
| [:only-of-type](http://www.runoob.com/cssref/sel-only-of-type.html) | p:only-of-type        | 选择所有仅有一个子元素为p的元素            |
| [:only-child](http://www.runoob.com/cssref/sel-only-child.html) | p:only-child          | 选择所有仅有一个子元素的p元素             |
| [:optional](http://www.runoob.com/cssref/sel-optional.html) | input:optional        | 选择没有"required"的元素属性         |
| [:out-of-range](http://www.runoob.com/cssref/sel-out-of-range.html) | input:out-of-range    | 选择指定范围以外的值的元素属性             |
| [:read-only](http://www.runoob.com/cssref/sel-read-only.html) | input:read-only       | 选择只读属性的元素属性                 |
| [:read-write](http://www.runoob.com/cssref/sel-read-write.html) | input:read-write      | 选择没有只读属性的元素属性               |
| [:required](http://www.runoob.com/cssref/sel-required.html) | input:required        | 选择有"required"属性指定的元素属性      |
| [:root](http://www.runoob.com/cssref/sel-root.html) | root                  | 选择文档的根元素                    |
| [:target](http://www.runoob.com/cssref/sel-target.html) | #news:target          | 选择当前活动#news元素(点击URL包含锚的名字)  |
| [:valid](http://www.runoob.com/cssref/sel-valid.html) | input:valid           | 选择所有有效值的属性                  |
| [:link](http://www.runoob.com/cssref/sel-link.html) | a:link                | 选择所有未访问链接                   |
| [:visited](http://www.runoob.com/cssref/sel-visited.html) | a:visited             | 选择所有访问过的链接                  |
| [:active](http://www.runoob.com/cssref/sel-active.html) | a:active              | 选择正在活动链接                    |
| [:hover](http://www.runoob.com/cssref/sel-hover.html) | a:hover               | 把鼠标放在链接上的状态                 |
| [:focus](http://www.runoob.com/cssref/sel-focus.html) | input:focus           | 选择元素输入后具有焦点                 |
| [:first-letter](http://www.runoob.com/cssref/sel-firstletter.html) | p:first-letter        | 选择每个<p> 元素的第一个字母            |
| [:first-line](http://www.runoob.com/cssref/sel-firstline.html) | p:first-line          | 选择每个<p> 元素的第一行              |
| [:first-child](http://www.runoob.com/cssref/sel-firstchild.html) | p:first-child         | 选择器匹配属于任意元素的第一个子元素的 <]p> 元素 |
| [:before](http://www.runoob.com/cssref/sel-before.html) | p:before              | 在每个<p>元素之前插入内容              |
| [:after](http://www.runoob.com/cssref/sel-after.html) | p:after               | 在每个<p>元素之后插入内容              |
| [:lang(*language*)](http://www.runoob.com/cssref/sel-lang.html) | p:lang(it)            | 为<p>元素的lang属性选择一个开始值        |

### 23. CSS 伪元素

CSS伪元素是用来添加一些选择器的特殊效果。如 p 的 :first-line :firt-letter等。

#### :first-line 伪元素

"first-line" 伪元素用于向文本的首行设置特殊样式。

在下面的例子中，浏览器会根据 "first-line" 伪元素中的样式对 p 元素的第一行文本进行格式化：

```css
p:first-line {
  color:#ff0000;
  font-variant:small-caps;
}
```

> "first-line" 伪元素只能用于块级元素。

下面的属性可应用于 "first-line" 伪元素：

- font properties
- color properties 
- background properties
- word-spacing
- letter-spacing
- text-decoration
- vertical-align
- text-transform
- line-height
- clear

#### :first-letter 伪元素

"first-letter" 伪元素用于向文本的首字母设置特殊样式：

```css
p:first-letter {
  color:#ff0000;
  font-size:xx-large;
}
```

> "first-letter" 伪元素只能用于块级元素。

下面的属性可应用于 "first-letter" 伪元素： 

- font properties
- color properties 
- background properties
- margin properties
- padding properties
- border properties
- text-decoration
- vertical-align (only if "float" is "none")
- text-transform
- line-height
- float
- clear

#### 伪元素和CSS类

伪元素可以结合CSS类： 

```html
p.article:first-letter {color:#ff0000;}
<p class="article">A paragraph in an article</p>
```

上面的例子会使所有 class 为 article 的段落的首字母变为红色。

#### Multiple Pseudo-elements

可以结合多个伪元素来使用。

在下面的例子中，段落的第一个字母将显示为红色，其字体大小为 xx-large。第一行中的其余文本将为蓝色，并以小型大写字母显示。段落中的其余文本将以默认字体大小和颜色来显示：

```Css
p:first-letter {
  color:#ff0000;
  font-size:xx-large;
}
p:first-line {
  color:#0000ff;
  font-variant:small-caps;
}
```

#### CSS - :before / :after 伪元素

":before" 伪元素可以在元素的内容前面插入新内容，":after" 伪元素可以在元素的内容之后插入新内容。

下面的例子在每个 <h1>元素前面各插入一个图片：

```css
h1:before {
  content:url(smiley.gif);
}
h1:after {
  content:url(smiley.gif);
}
```

#### 所有CSS伪类/元素

| 选择器                                      | 示例             | 示例说明                        |
| ---------------------------------------- | -------------- | --------------------------- |
| [:link](http://www.runoob.com/cssref/sel-link.html) | a:link         | 选择所有未访问链接                   |
| [:visited](http://www.runoob.com/cssref/sel-visited.html) | a:visited      | 选择所有访问过的链接                  |
| [:active](http://www.runoob.com/cssref/sel-active.html) | a:active       | 选择正在活动链接                    |
| [:hover](http://www.runoob.com/cssref/sel-hover.html) | a:hover        | 把鼠标放在链接上的状态                 |
| [:focus](http://www.runoob.com/cssref/sel-focus.html) | input:focus    | 选择元素输入后具有焦点                 |
| [:first-letter](http://www.runoob.com/cssref/sel-firstletter.html) | p:first-letter | 选择每个<p> 元素的第一个字母            |
| [:first-line](http://www.runoob.com/cssref/sel-firstline.html) | p:first-line   | 选择每个<p> 元素的第一行              |
| [:first-child](http://www.runoob.com/cssref/sel-firstchild.html) | p:first-child  | 选择器匹配属于任意元素的第一个子元素的 <]p> 元素 |
| [:before](http://www.runoob.com/cssref/sel-before.html) | p:before       | 在每个<p>元素之前插入内容              |
| [:after](http://www.runoob.com/cssref/sel-after.html) | p:after        | 在每个<p>元素之后插入内容              |
| [:lang(*language*)](http://www.runoob.com/cssref/sel-lang.html) | p:lang(it)     | 为<p>元素的lang属性选择一个开始值        |

### 24. CSS 属性 选择器

#### 属性选择器

下面的例子是把包含标题（title）的所有元素变为蓝色：

```css
[title] {
  color:blue;
}
```

#### 属性和值选择器

下面的实例改变了标题 title='runoob' 元素的边框样式:

```css
[title=runoob] {
  border:5px solid green;
}
```

#### 属性和值的选择器 - 包含

下边选择 title 属性中包含完整单词 hello 的元素（‘say helloo’不匹配，‘say hello!’匹配），使用（~）分隔属性和值：

```css
[title~=hello] {
  color:blue;
}
```

下边选择 lang 属性中包含 en 的元素（‘en’和'en-gb'匹配，‘en us’不匹配），使用（|）分隔属性和值：

[lang|=en] { color:blue; }

#### 表单样式

属性选择器样式无需使用 class 或 id 的形式：

```css
input[type="text"] {
  width:150px;
  display:block;
  margin-bottom:10px;
  background-color:yellow;
}
input[type="button"] {
  width:120px;
  margin-left:35px;
  display:block;
}
```

