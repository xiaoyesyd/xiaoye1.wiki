### 精灵图 sprites
* 主要用于背景图片 多个背景图片合到一张大图片里
* 移动背景图片位置使用background-position 
* 网页坐标往右为x正方向，往下为y轴正方向  
### 字体图标 iconfont 
下面都是基于icomoon网站的步骤，建议用阿里的，下面可以不看
#### 字体图标的下载及引入
![](https://github.com/xiaoyesyd/xiaoye1/blob/main/markdown%20photos/%E5%AD%97%E4%BD%93%E5%9B%BE%E6%A0%87%E5%BC%95%E5%85%A5%E4%BB%A3%E7%A0%81.jpg?raw=true)  
阿里的引入更简单貌似，下次用阿里的。
整个过程：在字体图标库网站（icomoon）下载下来选择的字体们，把font文件夹放到根目录下（和当前写的网页index.html一级）然后在css里粘贴上面的代码（字体声明）然后，在字体网站上复制相应图标的“”这个玩意，粘贴在html中图标位置上，然后在css里写样式字体大小颜色背景色什么的。【看视频p256】  
#### 字体图标的追加（原来的不够，在加几个到原来的字体库）  
进入网站（icomoon）选择import icons上传selection.json把原来的图标包上传上去再继续添加，然后重新生成，后面参考上面步骤，把原来的删了。
### css三角 （设置没有宽高只有边框粗细的盒子）
border：10px solid transparent（透明）  
---
### 用户界面样式
#### 鼠标样式
选择器 { cursor：default/pointer/move... }
default 小白（默认样式）  
pointer 小手  
move 移动（十字架）  
text 文本  
not-allowed 禁止
#### 表单轮廓线 outline 
去掉轮廓线（选中方框的时候方框边框会变亮,默认的蓝色方框）`input {outline:0; 或 outline: none;}`   
#### 防止文本域拖拽 textarea { resize：none；}
文本域写在一行上，不然文本域里面会有空区  
### vertical-align  下面的属性解释不对，看文档吧
（垂直对齐，只针对行内元素或行内块元素，例：学成在线右上角qq头像和昵称不在一个水平对齐，能插入图片就好了）  
属性：baseline （基线，默认放在父元素的基线上）  
top：把目标元素的顶端与行内元素中最高的元素的顶端对齐  
middle：放在父元素的中部  
bottom：目标元素顶端与最低的元素顶端对齐   
#### 去掉图片距盒子下边缘缝隙（因为图片底端默认和文字基线对齐，还有到底线的一小段距离，所以有缝隙）  
1. 改成底线对齐就可以（middle也可以去掉缝隙）  
2. 把图片转换为块级元素  
### 溢出的文字用省略号代替
1. 单行文本  
先强制一行内显示文本`white-space: nowrap;`nowrap改成normal就是自动换行的意思    
再超出部分隐藏 `overflow: hidden;`  
最后用省略号替代超出部分`text-overflow: ellipsis;`  
2. 多行文本 适用于webkit浏览器或移动端。看视频P266，懒得截图保存上传引入了。  
#### 布局技巧
多个盒子浮动（相邻盒子两个边框会变粗）用margin-1px，但是这样在鼠标经过盒子显示边框的时候中间盒子的右边框不变亮，被盖住了，就用相对定位显示全。 盒子：haver { position：relative；} 如果都有定位就用z-index
