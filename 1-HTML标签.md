# Welcome to the xiaoye1 wiki!
#### 黑马程序员pink老师学习笔记
web标准构成（结构structure、表现presentation、行为behavior）对应（html、css、JavaScript）
## HTML标签
### 书写规范
大部分是双标签，开头一个结尾一个，少数（例如`<br />`）是单标签
```<html>
<html>根标签
   <head>头部
        <title>标题</title>
   </head>
   <body>
      主体
   </body>
</html>
```
### 骨架标签
### 超链接标签
### 图片标签（alt和title的区别）
### 相对路径的三种形式
## 常用标签
标题标签h1-h6`<h1></h1>`<br />
段落`<p></p>`和换行`<br />`<br />
加粗`<strong></strong>或<b></b>`倾斜`<em></em>或<i></i>`删除线`<del></del>或<s></s>`下划线`<ins></ins>或<u></u>`<br />
div和span是盒子没有语义，用来布局<br />
`<div></div>`大盒子，独占一行<br />
`<span></span>`跨距 一行多个 <br />
### 图像标签
`<img src="图像url" />`是单标签
#### 图像标签的属性
alt和title属性<br />
`![avatar](D:\文件\github文件\0.png)`这一行显示不出来，害<br />
alt是图片显示不出来的时候显示的文字<br />
title是鼠标放到图片上显示的文字<br />
`<img src="img.jpg" alt="我是宵夜" title="我是宵夜"/>`<br />
width,height,border是设置图像的宽高和边框粗细<br />
`<img src="img.jpg" alt="我是宵夜" height="500"/>`改变宽或者高会等比例缩放，改一个就行<br />
## 图像标签与路径（重点）
目录文件夹（总的最大的目录文件夹）<br />
根目录（就是目录文件夹打开后的那一页）<br />
图像src相对路径：同级文件直接写图片文件名，上一级的用`../`下一级的用`/`<br />
### 绝对路径
1. 本地的，从盘符开始 用反斜杠\
2. 网络的，把网上图片右键复制地址，"粘贴进来就行" 
## 超链接标签`<a></a>`
### 外部链接
`<a herf="目标链接" target="_self或_biank">文本或图片<a>`<br />
![](https://github.com/xiaoyesyd/xiaoye1/blob/main/markdown%20photos/%E8%B6%85%E9%93%BE%E6%8E%A5.jpg?raw=true)
### 内部链接
内部链接不需要加http啥的，直接`target="xxx.html"(同级)`<br />
### 空连接
`herf="#"`是空链接<br />
### 下载链接
地址链接的是文件exe或者zip等压缩包`<a targ="img.zip">下载文件</a>`<br />
### 网页元素链接
文本图像表格音视频等，当成文字放在`<a></a>`里就可以
`<a herf="目标链接"><img src="img.jpg"/></a>`<br />
### 锚点链接（定位）
快速定位到某个位置`<a herf="#随便起个名">标题</a>`<br />
之后在要定位到的标题上`<h3 id="随便起个名">标题<h3>`<br />
## HTML注释和特殊字符
### 注释
`<!--xxxxxx-->`好麻烦呀<br />
奥，按ctrl+/就可以把这一行注释掉
### 特殊字符
`空格&nbsp；小于号<&lt；大于号>&gt;`

