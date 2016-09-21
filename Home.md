
                                               **LESS 规范**
  
 
整体采用BEM（BLOCK ELEMENT MODIFIER）规则
# BEM核心思想总结
        我参考了几种方法论 OOCSS，SMACSS ,BEM 虽然有些异同但是核心思想差不多。
## 1其一是降低耦合性
         降低耦合性的其方式 ：“分离结构与主题“ ，“分离内容与容器”
    `<div class="panel panel-success">`
        `<div class="panel-heading">Panel with panel-success class</div>`
        `<div class="panel-body">Panel Content</div>`
     `</div>`   
           `<div class="panel panel-default">`
       ` <div class="panel-heading">Panel with panel-default class</div>`
        `<div class="panel-body">Panel Content</div>`
     `</div>`
 

- 1.1分离结构和主题是在于将一些视觉样式效果（例如background、color）作为单独的“主

   题”来应用。因此，它成为了可选择、可拆分的主题。如果不需要对应主题，什么也不要加，如果需要，加上对应的class，就是这样的思路。例子中 主题就为“panel-success”，“panel-default”
`<div class="container">`
     `<p class="x-small"></p>`
 `</div>`

- 1.2分离内容和容器

  HTML（ 超文本标记语言）其设计的初衷就是展示信息，而 内容即我们要展示的信息。在例子中div为容器 而p为内容，我们限定P中文字大小用时“x-small”而这个类是否起效与位置无关即与dom结构无关。即我们不要在任何容器元素上添加任何字体限制。



- 1.3其他要求

 
   



### 减少选择器嵌套深度

 
如 1 nav> ul >li           depth 3
      2 li                           depth 1
 



### 元素选择器和群组选择器

 



###  避免使用元素选择器（下面正文是网上截取的之前也遇见过第二点涉及的问题）
出于两点考虑：

　

- 第一点，和上一段提到的相关，在HTML中，有很多常用的高频元素，比如，div、p、span、a、ul等。如果，你在多层选择器的最内层使用了元素选择器，那么，在开始寻找时，浏览器就会遍历HTML中的所有该元素，显然，这是没有必要的。

　

- 第二点，我们的需求和代码结构都是存在着潜在变化的，今天写好了一个页面，明天可能就要再加进去一个按钮，再加进去一句话，再加进去一个图标。我们写好的一个结构，也随时可能被复用到别的结构中去。所以，如果，你使用了元素选择器去定死某个东西，不论是新加进来的东西，还是被复用的东西加到别的结构里去，都极有可能产生样式的冲突，这个时候，你又不得不写多余的样式进行覆盖修正，或者重新定义类。

所以，出于以上考虑，在具体的代码模块中，尽量不要使用元素选择器，使用元素选择器的前提是，你完全的确定，不会导致出现问题。注意，我用的限定范围是“具体的代码模块”，那么用于定义通用规则的样式，是可以的，也是推荐使用的，比如，reset。也可以是别的地方，这就需要我们自行考量。
nav ul li 就算是元素选择器 正确的做法应该是：.nav .ul .li (当然实际名字肯定不能这么短)

### 避免使用群组选择器

　　群组选择器会有什么问题？直接上图吧。
 `.header ul li,`
`.contont ul li,`
`.footer ul li`
 
　　图中这种情况不多见，此处只是举个例子，这里写了三组选择器，用来定义不同地方的同一种样式，其明显的缺陷是，如果有第四个地方需要使用到，你不得不再往里加一组选择器，如果有10个不同的地方，你就写10个？这对于维护来说，是很痛苦的，聪明的我们，怎能被如此繁复又不必要的劳动所困扰，故而，墙裂不推荐此种做法，完全可以提取出来一个公用类，定义统一样式，然后，哪里需要放哪里，复用和维护都会更加方便。
　　当然，你可能会说，我在写第一个的时候，不会知道后面还有那么多，有没有必要提取是不知道的，是的，所以，需要你根据经验去判断，也需要在项目推进过程中，适时的对代码进行整理和重构。


### 降低选择器特殊性(以最少的权重写出想要的样式)
   `<button class="button red" disabled></button>`
`<button class="button button-red" disabled></button>`
 第一种你可能会写 .button.red  background为red 第二种 button-red 的background 为red目前看没什么影响 但是如果disabled 的button 都为灰色 问题就产生 了:
第二种方式可以写 [disabled].button background 为gray 此时其他主题的也会生效
 第一种要是写  [disabled].button  跟.button.red 权重一样（虽然权重一样看定义顺序可以解决但是内容多时候不可能随意更改顺序）
### 不用使用  !important (除非万不得已，如果遵守本文的规则应该不会发生这种意外:不用问我谁给我的自信哈哈哈)
虽然上面的内容我轻描淡写但是一旦做的不好，就会给自己或者别人造成很大的麻烦。
# 2其二就是命名规则
**BEM[]（俄罗斯最著名的互联网企业）的开发团队提出的前端开发理论。BEM通过Block、Element、Modifier来描述页面。
Block是页面中独立存在的区块，可以在不同场合下被重用。每个页面都可以看做是多个Block组成。
Element是构成Block的元素，只有在对应Block内部才具有意义，是依赖于Block的存在。
Modifier是描述Block或Element的属性或状态。同一Block或Element可以有多个Modifier。
这三部分结合在一起，可以体现在class命名上，从而为开发者提供更友好、更有意义的css组织方式。其形式是：

`.block { }`
`block-modifier { }`
`block-element { }`
`.block-element-modifier { }`

   ` <div class="panel panel-success">`
        `<div class="panel-heading">Panel with panel-success class</div>`
       ` <div class="panel-body">Panel Content</div>`
     `</div> `
Style：
.panel{………………………..}
.panel-success > panel-heading{……………………………..}
.panel-success > panel-body{…………………………………………….}
也可以耦合性降低的更彻底 
添加  .panel-heading-success
      .panel-body-success


# AUIFRAMEWORK规范
## 1结构简介
 1**Build** 文件夹为gulp 程序入口其中不同的文件夹代表不同的项目。pack.js 文件为JS 代码的打包配置文件，pack.less 为less 文件的打包配置文件。而对应项目都包含哪些内容循着配置文件即可获得所有答案(就不详细解释了)。

2 **less** 文件夹是控件所有样式的主要载体，其中sources文件夹中定义各种样式的具体实现，variables记录各种变量的定义。
**Sources** 中一些规则：一般的控件样式直接对应控件的名字对应的less文件如：**dialog.less** 。这里主要说一下一些公共部分。
**element.less** ：中包含HTML标签的基本定义如：html ,h1~h6,p,input,textarea,a,img

**. Docs.less**：中主要是表单中的dom元素的样式定义和出现在panel中的dom元素的样式定义（目的都是展示文本信息不过整个html都是为了展示信息的实在不会总结了orz）。base.var.less ：定义了字体的基本样式。
**Mixins.less** ：定义生成各类样式的函数 不过我现在建议一些公共的函数放在这个文件里，而每个控件对应的函数放在本文件里就好，毕竟我们想一目了然样式是怎么定义的，如果在其他文件中还得翻（毕竟不能像其他语言一样F12就过去了）
## 2规范
目前经过我的总结，其实经常需要调试能过抽取成公共的东西就俩种一为颜色二为字体大小
而字体大小并没有很多可以添加在**element.less** 中 颜色目前的公用方式通过各种变量但是效果并不好如_@btn-border-color-hover =  @btn-border-color-normal = @color-base_ 这个种相互引用其实造成了一些麻烦 就是我很难知道我这个到底用的什么颜色，还有就是我改了会不会影响别的 所以我决定建立一个**color.var.less** 而这个文件中就存储颜色变量命名规则就是@加对应的十六进制数 如：@fff：#fff  这样我们使用颜色的时候就不用考虑太多而且一目了然当然如果目前没有你想要的颜色自己填上去。当然变量相互引用还是可以合理运用的但是 引用depth 一定要低，就如同之前选择器嵌套 depth 一样 越低越好。**Depth** 高其实就是增加代码的耦合性虽然你写的时候还可能没有发生，但是这么做已经大大的加大了事情发生的概率，大家合作开发复用并不是很重要，但是耦合性一定要降低，复用程度低不过多写了些代码，但是耦合就很尴尬了。
## 3例子
`<button class="button button-default"></button>`
此时的button-default 可以是代表一个主题（实际上可能就是对应一个项目）
`.button{`
`  display:inline-block`
`}`
.button 只定义一下简练公共的东西
`.init-button-default(@color:#ddd,@background:#ddd) {`
 ` color:@color;`
`  background:@background;`
 
`}`

`.button-default {`
`  .init-button-default();`

`}`
.button-default 通过函数生成
`.button-primary{`
`  .init-button-default(@color:#ccc);`
`}`
当有另一个主题时简单点的覆盖变量的值即可
`.init-button-primary(@color:#fff,@display:block) {`
 `  color:@color;`
` background:#fff;`
 ` display:@display;`
`}`

`.button-primary{`
 ` .init-button-primary()`
`}`
如果改动比较大干脆重新写一个

变量有延迟加载的功能在less 官方的描述中（类似于变量提升管他是什么呢） 就是变量同作用域内后定义的起效而在我们的结构中你要是不特意写都是同作用域的，函数后定义的跟先定义的相当于merge 同样的东西后定义的覆盖先定义的不同的东西合并。