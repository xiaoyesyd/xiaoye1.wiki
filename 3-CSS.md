### css写法
h1选择器 {color属性：red值；font-size：25px；}<br>
写在哪：<br>
```<html>
<head>
...
  <style>
     css就写在这里
  </style>
</head>
<body>
   HTML写在这里
</body>
```
# 目录
#### [1 css基础选择器](#css基础选择器)
#### [2 css字体属性](#css字体属性)
#### [3 css文本属性](#css文本属性)
#### [4 css的引入方式](#css的引入方式)
#### [5 chrome调试工具](#chrome调试工具)
## css基础选择器
分为基础选择器和复合选择器<br>
基础选择器包括：
#### 标签选择器
以html标签名作为选择器，不用打`<>`这个。缺点只能选这个标签的全部，不能差异化。
#### 类选择器class
用法：在`<style>`里面定义一个class（比如.red）
```
.red {
   color: red;
}
```
然后在`<body>`主体里面调用`<... class="red">`即可。<br>
注意：不能使用.div.p.ul等标签名，会变成标签选择器，不要用中文或者纯数字<br>
多类名：`<div class="class1 class2 ">`
#### id选择器
用#定义，用id调用（和class的.和class=""使用方式一样），和class最大的区别是id只能使用一次，不能第二次使用。<br>
#### 通配符选择器
用*定义，表示选取页面中所有元素<br>
```<html>
* {
属性1：属性值；
}
```
## css字体属性
字体一般给body标签`<body>{font-family: ...字体}`
```<html>
h2 {
font-family: '微软雅黑/Microsoft YaHei', Arial, ...
```
多个单词的字体就用单引号括起来，字体使用顺序优先。<br>
#### 字体大小
谷歌浏览器默认16px，可以给body标签指定字体大小（body标签是选择器，上面也是）<br>
#### 字体粗细
`font-weight: bold;`等价于`font-weight: 700`都是加粗(400正常)<br>

## css文本属性
#### 文本颜色color
* 预定义 red，green，pink...
* 十六进制 #FF0000,# FF6600,#29D794(用的多)
* RGB代码 rgb(255,0,0)或rgb(100%,0%,0%)
#### 水平对齐text-align<br>
```<html>
div {
   text-align: center居中（right，left）
}在div盒子里面居中对齐
```
#### 装饰文本text-decoration
`text-decoration: none，underline, overline(上划线),line-through删除线`none可以取消链接的下划线。
#### 文本缩进text-indent
text-indent: 20px<br>
em是相对单位，一个em为当前文字大小<br>
所以把20px改为2em就好。当前元素没有设置大小就会继承父元素的大小？
#### 行间距line-height
行间距包括上下间距和文本高度（单行文本）<br>
## css的引入方式
1. 行内样式表（行内式）
直接在标签内部写样式`<div style="color: red; font-size: 12px;">...</div>`
2. 内部样式表（嵌入式）
是写到html页面内部，单独放到`<style>`里<br>
3. 外部样式表（链接式）
写到css文件中，引入html页面使用<br>
css文件里面没有标签，只有样式。在html中`</head>`的上方用link标签引入css文件<br>
`<link rel="stylesheet" herf="css文件地址">`<br>
给图片居中的时候要在父标签调用文本居中，在img标签调用不行。  
清除无序列表小点：li { list-style：none }
