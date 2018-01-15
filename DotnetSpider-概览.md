首先, 感谢WebMagic的作者对开源爬虫的贡献, 我是在读到他的框架后才决定参考他的代码做一个类似的.NET版本。DotnetSpider至力于打造一个轻量化、高效率、易开发、可管理的一体化爬虫框架。想要学习这个框架的一定要先把设计图理解清楚，才能在使用过程中准确找到扩展、自定义开发的点。
![](https://github.com/dotnetcore/DotnetSpider/blob/master/images/DESIGN.jpg)

如上图所示, 一个完整的爬虫应该包含四个部分: 

1. Scheduler 用于对待采集链接的调度以及链接的去重
2. Downloader 用于对目标链接的下载
3. PageProccessor 用于对下载的内容进行抽取最终想要的数据
4. Pipeline 用于对抽取的数据进行存储
