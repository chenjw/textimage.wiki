## 下载

https://github.com/chenjw/textimage/downloads

<p><font color=red>这个java库可以用来根据动态的文字生成相应的图片，并可以自定义配置字体、颜色、尺寸、背景、对齐方式等样式。</font></p>

<p><font color=red>目前主要用在下面这些场景</font></p>


### 功能1：敏感数据图片化，增加爬取难度。</p>

<p><font color=red>下面是展示效果</font></p>

![展示效果](http://m.p312.56.com/photo2video/upImg/d1/43/84/orgin_xl-95903708_5066a8dce34f3973.jpg)

<p><font color=red>图中红框部分内容，为了反爬取，实际上显示的下面这张图片。</font></p>

![原图片](http://l.p312.56.com/photo2video/upImg/d1/43/84/orgin_xl-95903708_5066a8bdce31751.jpg)

<p><font color=red>为了减少页面产生的http请求，一个页面中的这些图片块可以紧凑的放在一张图片中，使用时通过</font></p>

> &lt;p style="background-image:url(pic0.png);background-position:-311px -66px;width:120px;height:22px;"&gt;&lt;/p&gt;

<p><font color=red>的方式取中间一块展示。</font></p>


### 功能2：防止更改的套打</p>

<p><font color=red>套打是指在固定的背景图上指定的位置填充动态的内容打印出来</font></p>

<p><font color=red>一般的套打往往提供一个html展示，然后让用户自己打印，这种方式无法防止用户自己修改内容后再打印。</font></p>

<p><font color=red>直接在服务端生成图片然后提供下载可以一定程度上防止这种情况。</font></p>