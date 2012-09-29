## 功能1：敏感数据图片化，增加爬取难度。</p>

<p><font color=red>下面是展示效果</font></p>

![展示效果](http://m.p312.56.com/photo2video/upImg/d1/43/84/orgin_xl-95903708_5066a8dce34f3973.jpg)

<p><font color=red>图中红框部分内容，为了反爬取，实际上显示的下面这张图片。</font></p>

![原图片](http://l.p312.56.com/photo2video/upImg/d1/43/84/orgin_xl-95903708_5066a8bdce31751.jpg)

<p><font color=red>为了减少页面产生的http请求，一个页面中的这些图片块可以紧凑的放在一张图片中，使用时通过</font></p>

> &lt;p style="background-image:url(pic0.png);background-position:-311px -66px;width:120px;height:22px;"&gt;&lt;/p&gt;

<p><font color=red>的方式取中间一块展示。</font></p>