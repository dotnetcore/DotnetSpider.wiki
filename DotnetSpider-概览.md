首先, 感谢WebMagic的作者对开源爬虫的贡献, 我是在读到他的框架后才决定参考他的代码做一个类似的.NET版本。DotnetSpider至力于打造一个轻量化、高效率、易开发、可管理的一体化爬虫框架。想要学习这个框架的一定要先把设计图理解清楚，才能在使用过程中准确找到扩展、自定义开发的点。
![](https://github.com/dotnetcore/DotnetSpider/blob/master/images/DESIGN.jpg)

如上图所示, 一个完整的爬虫应该包含四个部分: 

1. Scheduler 用于对待采集链接的调度(深度优先, 广度优先)以及链接的去重
2. Downloader 用于对目标链接的下载
3. PageProccessor 用于对下载的内容进行抽取最终想要的数据
4. Pipeline 用于对抽取的数据进行存储

我的建议是大家最好按照这4个模块来写自己的采集代码。比如，在框架中我实现了两个基本的下载器: HTTP、WebDriver, 那么假如你说我的内容来源是对象存储可不可以？当然可以! 你可需要写一个OssDownloader : BaseDownloader 并能构造出正确的Page对象, 返回给Processor使用即可。那么同理, 如果你想把数据存储到OSS中, 也只需要写一个OssPipeline就可以了。