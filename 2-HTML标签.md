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
`<input type="text或者其他">`是单标签<br>
```<html>
<form>
用户名：<input type="text" value="请输入用户名">
密码：<input type="password">
</form>
```
![](https://github.com/xiaoyesyd/xiaoye1/blob/main/markdown%20photos/%E8%A1%A8%E5%8D%95%E6%A0%87%E7%AD%BEinput%E7%9A%84type%E5%B1%9E%E6%80%A7.jpg?raw=true)<br>
#### 单选radio
```<html>
<form>
性别：男<input type="radio" name="sex"> 女<input type="radio" name="sex">
</form>
```
单选的每个选项的name要一样才能单选<br>
多选（复选框）把radio换成checkbox就行<br>
单选和复选的各个选项要有相同的name值
checked:打开页面时默认选中，单选和复选`<... checked="checked">`<br>
maxlength:最大输入长度，引号里写几就只能输入几位<br>
`<input typr="submit" value="这里写什么就显示什么">`submit提交;还有reset重置,同上。<br>
button:普通按钮（搭配JavaScript使用）获取验证码什么的<br>
file: 上传文件<br>
`<label>`单选框太小，点击单选框旁边的文字也可以选中（label标签可以绑定一个表单元素，点击该元素时浏览器会自动把光标转到或选择对应的表单元素上）<br>
```<html>
<label for="sex">男</label>
<input type="radio" name="sex" id="sex" />
```
for和id要一样<br>
2. #### select下拉
```<html>
<select>
 <option>选项1</option>
 <option selected="selected">选项2</option>
 <option>选项3</option>
</select>
```
选项2默认选中（类似checked）好像可以直接写selected?checked也是<br>
3. #### textarea文本域
用于留言板，评论，自我介绍什么的多行文本<br>
```<html>
<textarea row="3" cols="50">文字从这里开始写，不然会有空格，这里是默认显示的文字，row是显示5行，不是限制5行
</teaxarea>
```

## 综合案例
q1：select下拉表单元素选项太多怎么简化，比如年份
## 查阅文档