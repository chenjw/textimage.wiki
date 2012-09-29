功能1：
<p>敏感数据图片化，增加爬取难度。</p>

展示效果：
![展示效果](http://photo.56.com/album/index.php?do=getOrginalImg&pid=1239883304)


图中红框部分内容，为了反爬取，实际上显示的下面这张图片。

![原图片](http://photo.56.com/album/index.php?do=getOrginalImg&pid=1239883048)

为了减少页面产生的http请求，一个页面中的这些图片块可以紧凑的放在一张图片中，使用时通过<p style="background-image:url(pic0.png);background-position:-311px -66px;width:120px;height:22px;">的方式取中间一块展示。