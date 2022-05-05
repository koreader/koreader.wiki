# Kobo的KOReader安装教程
__下载适合Kobo使用的KOReader:__
- 到[测试版下载页面](https://github.com/koreader/koreader/releases)或[稳定版下载页面](https://github.com/koreader/koreader/releases/tag/v2014.04-stable)，选择名称为koreader-kobo-arm开头的压缩包下载。

__重要讯息:__

在韧体4.17版以上，Nickel会尝试索引隐藏目录中的内容，而KOReader碰巧就在其中;)。

如果选择手动安装KOReader，首先检查Kobo配置文件(.kobo/kobo/kobo eReader.conf) 包含:

[FeatureSettings]

ExcludeSyncFolders=(\\.(?!kobo|adobe).+|([^.][^/]*/)+\\..+)

__基于Start Menu的新版安装教程:__
- 安装 "Start Menu"，参看 (http://www.mobileread.com/forums/showthread.php?t=233259)
- 将koreader文件夹解压到Kobo机子里的".kobo"目录 (KoboRoot.tgz和koreader.png两文件不用，它们是给基于旧版本的Filemonitor使用的. 见下文.). 
- 如果使用了新版的Kobo Start Menu 07，将koreader文件夹移至根目录下的.adds中>When installing Koreader, copy the folder koreader into .adds instead of .kobo. If Koreader is already installed, move the folder koreader from .kobo to .adds.

在Start Menu中选择koreader启动。


__基于Filemonitor的旧版安装教程:__
- 将"koreader.png"文件复制到kobo机子的根目录，然后断开机子与电脑的连接。在kobo中打开这张图片，然后重启kobo.
- 安装"Files Monitor"，参看 (http://www.mobileread.com/forums/showthread.php?t=218283).
- 将余下的KoboRoot.tgz和koreader文件夹解压到".kobo"目录. 

__基于Baskerville的fmon安装教程:__

- 先安装Baskerville的fmon, 参看 (https://github.com/baskerville/fmon/releases)

- 用USB线连接阅读器与电脑，在阅读器的根目录下新增一个名为icons的资料夹，再把 Koreader里的图档Koreader.png复制进去，安全退出kobo。
- 点选kobo上的My Collections，增加一个Collection，把刚刚出现的Koreader缩图加入Collection，之后点开缩图， 再回首页，重启kobo。
- 重新连接电脑，把fmon解压缩到阅读器的根目录下（会出现两个次目录：.adds和 .kobo）
- 把Koreader的资料夹解压缩到.adds里，安全退出kobo，耐心等待刷新重启。

在主界面选择KOReader图片会启动KOReader. 安装过程很简单吧？不过要注意，那张图片的处理要细心些(严格按照上面的教程一步一步执行)如果这是你初次安装koreader, 执行了恢复工厂设置，或不小心将这个图片删除了，你的机子在开机时有可能会不断地自动启动到koreader, 除非恢复工厂设置，不然无法退出。

# 升级
升级koreader时, 只需要将新压缩包里的koreader文件夹解压覆盖原文件。