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
## 超链接标签
![](https://github.com/xiaoyesyd/xiaoye1/blob/main/markdown%20photos/%E8%B6%85%E9%93%BE%E6%8E%A5.jpg?raw=true/超链接.jpg)
