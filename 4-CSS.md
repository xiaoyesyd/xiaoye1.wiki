### [1 Emmet语法](#Emmet语法)
### [2 CSS的复合选择器](#CSS的复合选择器)
### [3 CSS的元素显示模式](#CSS的元素显示模式)
### [4 CSS的背景](#CSS的背景)
### [5 CSS的三大特性](#CSS的三大特性)
### [6 CSS的注释](#CSS的注释)
## Emmet语法
用缩写来提高编写html,css的速度，VScode已集成<br>
#### 1.快速生成HTML标签
生成多个标签直接写`div*3`回车，不要写<><br>
父子级标签`ul>li*2`就会变成
```<html>
<ul>
  <li></li>
  <li></li>
</ul>
```
兄弟/同级关系用+号i（比如div+p）
加标签可以直接写 标签+ .类名/#id名<br>
demo$*5(从1到5自增)<br>
标签+{就可以在这里写内容} （省去写尖括号）
#### 2.快速生成css样式
tac（text-align: center;）w100(width：100)
## CSS的复合选择器
对基础选择器进行组合就是复合选择器
### 后代选择器（包含选择器）
元素1 元素2（1的后代）元素3（2的后代） {样式声明}
可以是标签，可以是.class或#id
### 子选择器
元素1>元素2{样式声明}<br>
只能选择作为某元素的最近一级子元素（可以只选儿子不选孙子，比后代选择器更加精准）
### 并集选择器
元素1，<br>
元素2 {<br>
样式声明<br>
}
### 伪类选择器（:hover）
#### 链接伪类选择器
a:link (选择未访问的链接)<br>
a:visited (选择已访问的链接) <br>
a:hover (鼠标经过的链接)<br>
a:active (活动链接，鼠标按下未弹起)<br>
要按照这个顺序写lvha<br>
链接标签有默认样式，所以要单独给a标签设定样式
#### :focus 伪类选择器
用于选取获得焦点的表单元素
```<html>
input:focus {
   background-color: pink;
   color: red;
}
```
背景色粉色，字体颜色红色（是text的话），只有选中是才有效果，不选中就消失了
## CSS的元素显示模式
html标签分为块元素（div），行内元素（span）<br>
#### 块元素
特点：
* 独占一行
* 高宽内外边距都可以控制
* 宽度默认是容器的100%
* 是一个容器及盒子，里面可以放块元素和行内元素
* 注意：文字类元素（p，h1~h6等）内部不能用块级元素
#### 行内元素
特点：
* 一行多个
* 高度宽度设置无效
* 默认宽度是本身内容的宽度
* 只能容纳文本或其他行内元素
* 注意<a>里面可以放块级元素
#### 行内块元素
* 一行多个，但是有空隙
* 高度行高内外边距可以控制
#### 元素显示模式转换
转换为块元素：display:block；  
转换为行内元素：display:inline;  
转换为行内块元素：display:inline-block; 
截图悬浮上层的工具：snipaste   
## CSS的背景
#### 背景颜色background-color
默认情况下是background-color:transparent;透明  
#### 背景图片background-image
`background-image: none|url`
优点是便于控制位置，用于logo或者大图片背景（还有精灵图？什么东西）
#### 背景平铺
background-repeat：repeat|no-repeat|repeat-x|repeat-y
## CSS的三大特性
## CSS的注释