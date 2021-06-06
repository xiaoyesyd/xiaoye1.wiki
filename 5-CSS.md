#### 目录
[1浮动](#浮动)
网页布局：块级元素纵向排列用标准流，横向排列用浮动  
定义：float属性用于创建浮动框，将其移动到一边，直到左边缘或右边缘触及包含块或另一浮动框的边缘。  
选择器 {float：属性值}left左浮right右浮none不浮  
浮动框都是紧挨着的没有空隙  
## 浮动特性
1.脱标 脱离标准流控制，不在保留原先位置  
2.都在一行显示，上边缘对齐  
3.行内块特性
任何元素都可以浮动，浮动以后就有行内块特性  
经常用浮动和标准流父级盒子搭配使用  
#### 清除浮动 选择器 {clear：both/left/right}
left:不允许左侧有浮动元素  
为什么要清除：盒子里面内容经常变，或者内容太多，高度不能写死，想要改变里面内容时盒子高度跟着变化，但是浮动的话不占有位置，该盒子高度为0，下面的盒子就会跑上来。清除浮动之后父级会根据浮动子盒子自动检测高度，就不会影响下面的标准流。  
#### 清除浮动的方法
* 额外标签法（w3c推荐）也叫隔墙法  
在最后一个浮动元素后面再加一个块级元素标签div或`<br>这个特殊`等
* 父级添加overflow属性(overflow溢出隐藏的意思)
overflow:hidden/auto/scroll
* 父级添加after伪元素
```<html>
.clearfix:after {
content: "";
display: block;
height: 0;
clear: both;
visibility: hidden;
}
.clearfix {
  *zoom: 1;/*给ie6,7专用的*/
}
```
相当于在最后一个浮动元素后面加一个行内元素的盒子，相当于隔墙法升级版，调用就行
* 父级添加双伪元素
前后两个盒子
```<html>
.clearfix:before，.clearfix:after {
content: "";
display: table;
}
.clearfix:after {
clear: both;
}
.clearfix {
  *zoom: 1;
}
```
### ps切图
cutterman切图插件
### 学成在线案例
为什么：（218集）做footer的时候他自己跑到最底部去了（没有清除浮动）好像是在版心w那里设置了页面高度导致的（删掉以后就上来了），但是pink老师展示的时候也是有3000px的页面高度，他的就没有掉下去到最底部，神奇。
#### css属性书写顺序  
1.布局定位（display/position/float/clear/visibility/overflow）  
2.自身属性（width/height/margin/padding/border/background）
5.文本属性（color/font/text-decoration/text-align/vertical-align/white-space/break-word）  
4.其他属性（content/cursor/border-radius/box-shadow/text-shadow/background:linear-gradient...）