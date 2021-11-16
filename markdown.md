# GitHub Flavored Markdown Spec

<https://github.github.com/gfm/>

**目录**

<!-- vim-markdown-toc GFM -->

- [GitHub Flavored Markdown Spec](#github-flavored-markdown-spec)
  - [基础](#基础)
    - [空白字符](#空白字符)
    - [注释](#注释)
  - [叶子块](#叶子块)
    - [thematic break，水平分割线](#thematic-break水平分割线)
    - [标题](#标题)
    - [缩进代码块（idented code block）](#缩进代码块idented-code-block)
    - [包裹的代码块（fenced code block）](#包裹的代码块fenced-code-block)
    - [参考链接定义](#参考链接定义)
    - [段落](#段落)
    - [表格Table（扩展）](#表格table扩展)
  - [容器块](#容器块)
    - [块引用](#块引用)
    - [列表项](#列表项)
    - [任务项（扩展）](#任务项扩展)
    - [列表](#列表)
  - [行内元素（Inline）](#行内元素inline)
    - [反斜杠转义](#反斜杠转义)
    - [HTML Entity](#html-entity)
    - [代码片段（Code spans）](#代码片段code-spans)
    - [强调（Emphasis and strong emphasis）](#强调emphasis-and-strong-emphasis)
    - [删除线（扩展）](#删除线扩展)
    - [链接](#链接)
      - [基本定义](#基本定义)
      - [行内链接（inline links）](#行内链接inline-links)
      - [参考链接（reference links）](#参考链接reference-links)
    - [图像](#图像)
    - [自动链接（autolinks）](#自动链接autolinks)
    - [Raw HTML](#raw-html)
    - [硬换行（Hard line breaks）](#硬换行hard-line-breaks)
    - [软换行（Soft line breaks）](#软换行soft-line-breaks)

<!-- vim-markdown-toc -->

## 基础

### 空白字符

* 空白字符包括
  - space (U+0020)
  - tab (U+0009)
  - newline (U+000A)
  - line tabulation (U+000B)
  - form feed (U+000C)
  - carriage return (U+000D)
* Tab不会展开，Tab Stop视为4个空格。

### 注释

markdown中没有专门的注释语法，一般用HTML注释，但会出现在最终结果中。

可以用引用代替注释，只要不使用，是不会出现在结果中的：
```markdown
[//]: # (This may be the most platform independent comment)
```

## 叶子块

不能再包含其他块。

### thematic break，水平分割线

0-3个缩进，三个以上``-``、``_``、``*``字符，中间可以有任意空白字符。只能有一种字符，不能混合。

如``---``、``___``、``***``

### 标题

* 可以缩进0-3个空格。
* 1-6个``#``
* 前后不必有空行，会打断段落
* 标题可以为空（只有``#``字符）

### 缩进代码块（idented code block）

* 至少缩进4个空格。
* 内容将去掉左边4个空格，保留右边空格
* 代码块中的内容不会被解释
* **不会打断**普通段落，因此代码块前应有空行
  - 如果前面是其他块元素（标题、ruler等），则不需要空行分隔
* 只要缩进少于4个空格，自动变回普通段落，因此代码块后可以不用空行分隔
* 代码块前后的空行不算入代码块中

### 包裹的代码块（fenced code block）

* 用三个以上连续的`` ` ``或``~``字符作为标记（如`` ``` ``或`` ~~~ ``）
* 开始的标记后，可以有可选的info string，前后可以有空白字符，不能包含`` ` ``字符
  - info string的第一个word会加上``language-``前缀作为``code``元素的``class``属性
    ````markdown
    ```python
    print("hello, world!")
    ```
    ````
    ```python
    print("hello, world!")
    ```
* 如果开始行有缩进，那么每行内容都会去掉与开始行相同数量的缩进。如果内容行缩进比较少，则去掉所有缩进
* 开始行和结束行都可以有不多于三个空格的缩进，两者的缩进可以不同
* 代码块中的内容不会被解释
* 结束行需要包含不少于开始行的标记符号
* 代码块**可以打断**普通段落，因此前后都不需要空行

### 参考链接定义

```markdown
[foo]: /url "title"

[foo]
```

* 链接的定义
  - 三个空格以内缩进
  - 链接标签（``[``和``]``括起来的文本）后紧跟冒号，可选空白字符（包含最多一个换行），链接目标，可选空白字符（包含最多一个换行），可选链接标题
    * 标签不区分大小写
    * 标题可跨行
    * 标题可以包含空格，但要括起来
    * 标题后不能有其他非空白字符
  - 定义出现在引用前或后均可
  - 如有多个同名定义，取第一个
  - 链接定义不能打断普通段落
  - 链接定义可以出现在非叶子块中（如引用块、列表块），其作用于仍是整个文档

### 段落

* 连续、非空行且未被其他块打断的行组成一个段落
* 每行的前导空格会被trim掉

### 表格Table（扩展）

* 以``|``分隔不同列。首尾的``|``可选
* 表格的组成
  - 单个标题行
  - 分隔符行
    * 内容只能是``-``
    * 左右可以用可选的``:``表明该列的对齐方式
    * 列数必须和标题行一致
  - 内容行
    * 列数可以和标题不同
      - 多于标题行的列将被忽略
      - 少于标题行时，将增加空白格
* 表格的结束
  - 遇到空行
  - 遇到其他块元素

```markdown
| 标题1 | 标题2 | 标题3 |
|:------|:-----:|------:|
|左对齐 |中对齐 |右对齐 |
|ab     |bc     |de     |
```

> | 标题1 | 标题2 | 标题3 |
> |:------|:-----:|------:|
> |左对齐 |中对齐 |右对齐 |
> |ab     |bc     |de     |

## 容器块

* 可以包含其他块

### 块引用

* 组成
  - 可缩进0-3字符
  - 一个``>``字符
  - 一个可选空格
  ```markdown
  >* foo
  > * def
  ```
  >* foo
  > * bar
* 段落的非首行可以省略``>``
  - 后续行不能是可以打断段落的内容，如``---``之类
* 可以只有空行（空引用）
* 忽略块引用中前后的空行
* 可以打断普通段落
  - 前面可以没有空行
  - 由于段落非首行可以忽略``>``，因此和后面的普通段落要用空行分隔
* 如果要引用一个缩进代码块，在``>``后至少要5个空格（1个属于引用标记，4个代码缩进代码块）

### 列表项

* 列表标记
  - 符号列表：``+``、``-``、``*``
  - 编号列表：数字加``.``或``)``
    * 可以为0，不可为负
    * 去掉前导0
    * 最长9位数字
* 列表标记前可以有0到3个空格的缩进
* 列表标记后至少1个空格，最多4个空格
* 列表项的后续行至少缩进到首行列表标记后首个非空白字符
  - 即缩进不小于列表标记的缩进加列表标记的宽度加标记后的空格数量
* 首行可以是缩进代码块
  - 此时，列表标记后有且只有1个空格，后面首个非空白字符缩进4个空格，共5个空格
* 如果列表项中有由连续多个空白行组成的段落，段落的后续行可以不缩进或少缩进（laziness）
* 列表项中可以包含标题行（``- # Heading``）

### 任务项（扩展）

* 是一个符号列表
* 列表标记及空格后面，是方括号括起来的一个空格或``x``字符（不区分大小写），后面至少一个空格后是其他内容
  ```markdown
  - [ ] 未勾选
  - [x] 已勾选
  ```
  > - [ ] 未勾选
  > - [x] 已勾选

### 列表

* 更换列表标记将开始新列表
  - bullet list: ``+``、``-``、``*``
  - ordered list: ``1.``、``1)``
* 下面情形是松散列表（列表项以\<p\>括起来），否则是紧凑列表
  - 如果任意列表项之间有空行
  - 任一列表项中直接包含以空行分隔的两个块元素
    * 包含有空行的缩进代码块不算松散列表
    * 子列表项中包含空行，不会让父列表成为松散列表
* 列表可以打断普通段落。即列表前可以没有空行
  - 如果是ordered list，为了避免正常段落中出现数字及句号的组合意外打断段落，只有以1开始的列表可以打断段落
* 可以用``<!-- -->``分隔两个使用相同符号的列表
* 不同列表项可以有0到3个空格的不同缩进

## 行内元素（Inline）

* 按文字方向一次处理（一般从左到右）

### 反斜杠转义

* 只能转义ASCII标点字符

  ```
  ! " # $ % & ' ( ) * + , - . / : ; < = > ? @ [ \ ] ^ _ ` { | } ~
  ```

* 在其他字符前都是普通`\`
* 行末的`\`代表硬换行
* 不能用在code blocks, code spans, autolinks, or raw HTML中

### HTML Entity

* Entity reference
  - ``&`` + 任意有效HTML5 entity names + ``;``
  ```markdown
  &nbsp; &amp; &copy; &AElig; &Dcaron;
  &frac34; &HilbertSpace; &DifferentialD;
  &ClockwiseContourIntegral; &ngE;
  ```
  > &nbsp; &amp; &copy; &AElig; &Dcaron;
  > &frac34; &HilbertSpace; &DifferentialD;
  > &ClockwiseContourIntegral; &ngE;

* Decimal numeric character
  - ``&#`` + 1–7位阿拉伯数字 + ``;``
  ```markdown
  &#35; &#1234; &#992; &#0;
  ```
  > &#35; &#1234; &#992; &#0;

* Hexadecimal numeric character
  - ``&#`` + ``x``或``X`` + 1–6位十六进制数字 + ``;``
  ```markdown
  &#X22; &#XD06; &#xcab;
  ```
  > &#X22; &#XD06; &#xcab;

* 不能用在code blocks, code spans中

### 代码片段（Code spans）

* 一个或多个`` ` ``字符作为开始，相同数量的`` ` ``字符结束
* 开始和结束的空白字符和换行都会被去掉
* 中间的空白字符压缩成单个空格

### 强调（Emphasis and strong emphasis）

* 一个``*``或``_``对应斜体``<em>``
* 两个``*``或``_``对应加粗``<strong>``
* 三个``*``或``_``对应加粗斜体
```markdown
*em1* _em2_ **strong1** __strong2__ ***em_strong1*** ___em_strong2___
```
> *em1* _em2_ **strong1** __strong2__ ***em_strong1*** ___em_strong2___

### 删除线（扩展）

* 前后各两个``~``字符
  ```markdown
  ~~ content ~~
  ```
  > ~~ content ~~

### 链接

#### 基本定义

* 链接由三部分组成
  - 链接文本
  - 链接目标（URL）
  - 可选的标题（title）
* 有两种链接
  - 行内链接（Inline links）
    * 目标和标题在链接文本后直接给出
  - 参考链接（Reference links）
    * 目标和标题在文档其他位置给出
* 链接文本
  - 由方括号（``[``、``]``）包含的零到多个行内元素构成
    * 不能包含其他链接
    * 如果出现方括号，必须转义或成对出现
  - 优先级低于代码片段、自动链接和HTML标记
  - 优先级高于强调
* 链接目标
  - 两种形式
    * 由尖括号（``<``、``>``）括起来的零到多个字符
      - **不能包含换行**
      - 不能包含未转义的``<``和``>``
    * 非空字符序列
      - 不含ASCII空格字符
      - 不含控制字符
      - 如果有未转义的括号，必须成对出现
* 链接标题
  - 由双引号``"``、单引号``'``或括号``()``括起来的零到多个字符
  - 可以跨行，但**不能包含空行**

#### 行内链接（inline links）

* 链接文本后**紧接**左括号``(``，可选空白字符，可选链接目标，可选链接标题（以空白字符与链接目标分开），可选空白字符，右括号``)``
* 样例
  - ``[link](/uri "title")``
  - ``[link](/url 'title')``
  - ``[link](/url (title))``
  - ``[link](/uri)``
  - ``[link]()``
  - ``[link](<>)``
  - ``[link](</my uri>)``

#### 参考链接（reference links）

* [参考链接定义](#参考链接定义)是块元素

* **链接标签**（link label）由方括号（``[``、``]``）括起来
  - 至少包含一个非空白字符
  - 不能包含未转义的方括号
  - 不做inline处理（不处理转义等）
    * 如：``:``与``\:``不匹配
  - 链接标签在规范化（normalized）后进行比较
    * 进行Unicode case fold（不区分大小写）
    * 去除首尾空白字符
    * 折叠连续空白字符（视为一个空格）
  - 如果由多个匹配，采用文档中第一个出现的定义

* 三种参考链接
  - 全参考链接（full reference links）
    * 在链接文本后**紧接**着能匹配上的链接标签
      - ``[link text][label]``

  - collapsed reference link
    * 能匹配上的链接标签，后面紧接着``[]``
      - ``[label][]``
      - ``[*foo* bar][]``
    * 第一个匹配的定义中的label将在inline解释后作为链接文本

  - shortcut reference link
    * 只有能匹配上的链接标签，相当于collapsed reference link省略``[]``
      - ``[label]``
      - ``[*foo* bar]``
    * 第一个匹配的定义中的label将在inline解释后作为链接文本
    * 优先级低于前两种形式

### 图像

* 类似[链接](链接)，也有inline和reference等形式
* 以``![``代替链接的``[``
* 链接文本一般作为``<img>``的``alt``属性，标题作为``title``属性
* 样例
  - ``![foo](/url "title")``
  - ``![](/url)``
  - ```markdown
    ![foo][bar]

    [bar]: /url "title"
    ```
  - ```markdown
    ![foo][]

    [foo]: /url "title"
    ```
  - ```markdown
    ![foo]

    [foo]: /url "title"
    ```

### 自动链接（autolinks）

* 尖括号（``<``、``>``）括起来的绝对URI或电子邮件地址
* URI或电子邮件地址将被作为链接文本
* 不能包含（但可以进行URI转义，用%20代替空格等）
  - 空白字符
  - 控制字符
  - 尖括号
* 不进行反斜杠转义

### Raw HTML

* ``<``、``>``包含的像HTML tag的内容将直接输出为HTML tag

### 硬换行（Hard line breaks）

* 两种形式
  - 行末的连续两个以上空格
  - 行末的``\``字符
    ```markdown
    第一行
    第一行续\
    第二行
    ```
    > 第一行
    > 第一行续\
    > 第二行
* 出现在块元素最后一行时，将被忽略
* 处理为``<br />``

### 软换行（Soft line breaks）

* 除硬换行外的换行
* 将原样出现在HTML结果中，效果与单个空格一样

### 锚点（Anchor）

markdown没有专门的锚点语法，在[html - Cross-reference (named anchor) in markdown - Stack Overflow](https://stackoverflow.com/questions/5319754/cross-reference-named-anchor-in-markdown)上有人建议使用HTML语法：``<a name="tith"></a>``。

* 建议把开始和结束标签分开，以便在不支持XHTML的浏览器上也能正确使用
* ``name``是被XHTML deprecated的，但兼容性更好，因此这里用``name``而不是``id``

# Typora

## 标题编号

base.user.css or [theme].user.css in the theme folder

### 从H1开始编号

```css
/** initialize css counter */
#write {
    counter-reset: h1
}

h1 {
    counter-reset: h2
}

h2 {
    counter-reset: h3
}

h3 {
    counter-reset: h4
}

h4 {
    counter-reset: h5
}

h5 {
    counter-reset: h6
}

/** put counter result into headings */
#write h1:before {
    counter-increment: h1;
    content: counter(h1) ". "
}

#write h2:before {
    counter-increment: h2;
    content: counter(h1) "." counter(h2) ". "
}

#write h3:before,
h3.md-focus.md-heading:before /** override the default style for focused headings */ {
    counter-increment: h3;
    content: counter(h1) "." counter(h2) "." counter(h3) ". "
}

#write h4:before,
h4.md-focus.md-heading:before {
    counter-increment: h4;
    content: counter(h1) "." counter(h2) "." counter(h3) "." counter(h4) ". "
}

#write h5:before,
h5.md-focus.md-heading:before {
    counter-increment: h5;
    content: counter(h1) "." counter(h2) "." counter(h3) "." counter(h4) "." counter(h5) ". "
}

#write h6:before,
h6.md-focus.md-heading:before {
    counter-increment: h6;
    content: counter(h1) "." counter(h2) "." counter(h3) "." counter(h4) "." counter(h5) "." counter(h6) ". "
}

/** override the default style for focused headings */
#write>h3.md-focus:before,
#write>h4.md-focus:before,
#write>h5.md-focus:before,
#write>h6.md-focus:before,
h3.md-focus:before,
h4.md-focus:before,
h5.md-focus:before,
h6.md-focus:before {
    color: inherit;
    border: inherit;
    border-radius: inherit;
    position: inherit;
    left:initial;
    float: none;
    top:initial;
    font-size: inherit;
    padding-left: inherit;
    padding-right: inherit;
    vertical-align: inherit;
    font-weight: inherit;
    line-height: inherit;
}
```

