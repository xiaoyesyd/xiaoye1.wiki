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
### 选择器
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
#### id选择器
#### 通配符选择器
