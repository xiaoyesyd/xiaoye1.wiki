### [1 Emmet语法](#Emmet语法)
### [2 CSS的复合选择器](#CSS的复合选择器)
### [3 CSS的元素显示模式](#CSS的元素显示模式)
### [4 CSS的背景](#CSS的背景)
### [5 CSS的三大特性](#CSS的三大特性)
### [6 CSS的注释](#CSS的注释)
### [7盒子模型](#盒子模型)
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
#### 背景图片的位置 background-position：x y
方位名词：top，center，bottom|left，center，right  （只设置一个方位，另一个默认居中）
精确位置 第一个是x坐标，第二个是y坐标，顺序定死  
混合单位：顺序定死xy，比如background-position：20px center  
#### 背景固定background-attachment：scroll滚|fixed固定
可以做视差滚动  
#### 背景属性复合写法
`background:  transparent url repeat-y fixed top`  
#### 背景颜色半透明 background-rgba(0,0,0,1)  
最后一位alpha透明度在0~1取值
## CSS的三大特性
#### 层叠性
如果有样式冲突，采用就近原则，哪个离结构近就用那个，只会层叠其中冲突的那一项。
#### 继承性
子标签继承父标签的文字颜色等相关样式，不会继承盒子高度之类的  
行高的继承：font：12px/1.5(1.5是当前文字大小的1.5倍行高)  
#### 优先级
继承或*(0,0,0,0)标签选择器(0,0,0,1) 类/伪类选择器(0,0,1,0) id选择器(0,1,0,0) 行内样式style=""(1,0,0,0) !important （从低到高）  
！important加到某一句样式后面，那一句就是最高级  
#### 权重叠加
复合选择器会权重叠加（权重不会进位）   
标签 标签(0,0,0,2) 类 标签(0,0,1,1)
# 盒子模型
组成：边框border内容content内边距padding外边距margin  
用margin还是padding？【重点】
### 边框
border粗细width样式style颜色color  
style: solid实线dashed虚线dotted点线   
复合写法：border: 1px solid red; 没有顺序  
边框拆开写法 border-top/bottom...  
表格的细线边框：border-collapse：collpase；表示相邻的边框合并在一起  
边框在盒子的外围加的  
#### 内边距padding
内边距也会影响盒子大小（撑大盒子）
padding-top/bottom/right/left  
复合写法：padding：5px 10px 15px 20px  
从一个到四个值，分别表示(四个都)(上下 左右)(上 左右 下)(顺时针 上右下左)  
如果盒子没有指定width/height属性，padding就不会撑开盒子  
#### 外边距margin
同padding  
外边距可以让块级盒子水平居中（设定了width和左右外边距都是auto）  
要让行内元素对齐，在父标签添加text-align: center;  
外边距合并  
相邻（取大）和嵌套
嵌套塌陷情况（原因是父盒子和子盒子上边框重叠了？解决方法：设置边框[可透明]或者padding隔开一点或者父标签添加overflow:hidden[不会让盒子变大]还没学的：浮动，固定，绝对定位）  
#### 清除浏览器自带内外边距
```<html>
* {
padding:0;
margin:0;
}
```  
行内元素尽量只设置左右边距  
#### 圆角边框 border-radius：10px；
border-radius：四个值（左上角开始顺时针）  
两个（\/对角）三个（自己试）  
或者 border-top-left-radius：50%；  
#### 盒子阴影 box-shadow
![](https://github.com/xiaoyesyd/xiaoye1/blob/main/markdown%20photos/%E7%9B%92%E5%AD%90%E9%98%B4%E5%BD%B1.jpg?raw=true)  
#### 文字阴影text-shadow：h-shadow v-shadow blur color;  

