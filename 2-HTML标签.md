# 目录
#### [1表格标签](#表格标签)
#### [2列表标签](#列表标签)
#### [3表单标签](#表单标签)
#### [4综合案例](#综合案例)
#### [5查阅文档](#查阅文档)
## 表格标签
用来展示数据<br>
![](https://github.com/xiaoyesyd/xiaoye1/blob/main/markdown%20photos/%E8%A1%A8%E6%A0%BC%E5%9F%BA%E6%9C%AC%E8%AF%AD%E6%B3%95.jpg?raw=true)<br>
table表格tr行td单元格
#### 表头单元格th
会加粗居中显示
### 表格属性
![](https://github.com/xiaoyesyd/xiaoye1/blob/main/markdown%20photos/%E8%A1%A8%E6%A0%BC%E5%B1%9E%E6%80%A7.jpg?raw=true)<br>
### 表格结构标签
把表格分为头部`<thead>`和主体`<tbody>`<br>
### 合并单元格
#### 合并单元格的方式
1. 跨行rowspan（目标单元格最上一个）
2. 跨列colspan（目标单元格最左一个）
合并代码`<td colspan="2"></td>`<br>
合并以后把除了目标单元格以外的被合并的单元格删除掉（被盖住了）<br>
## 列表标签
用来布局的(样式属性由css来设置)<br>
### 无序列表
```<html>
<ul>
  <li>苹果</li>
  <li>香蕉</li>
  <li>麦当劳</li>
</ul>
```
`<ul></ul>`里面只能放`<li></li>`这个标签，不能放其他任何东西，但是li里面可以放任何东西<br>
### 有序列表
```<html>
<ol>
<li>放点啥</li>
<li>放点啥</li>
<li>放点啥</li>
</ol>
```
### 自定义列表
```<html>
<dl>
<dl>头</dl>
<dd>体</dd>
</dl>
```
大佬大头弟弟dldtdd，`<dl></dl>`里可以有多个dt和dd,dtdd同级<br>
## 表单标签
就是填表的，收集用户信息<br>
表单的组成（HTML）：表单域，表单控件（元素），提示信息<br>
`<form>`定义为表单域标签，会把范围内的表单元素信息提交到服务器<br>
```<html>
<form action="要提交的服务器地址" method="get/post提交方式" name="表单域名称">
各种表单元素控件
</form>
```
### 表单控件（元素）
1. #### input输入
2. #### select下拉
3. #### textarea文本域
## 综合案例
## 查阅文档