之前我写过一篇文章
[《Mac下如何科学上网——你要的"VPN"在这里》](https://github.com/CocoaKier/MacVPN/wiki/Mac%E4%B8%8B%E5%A6%82%E4%BD%95%E7%A7%91%E5%AD%A6%E4%B8%8A%E7%BD%91%E2%80%94%E2%80%94%E4%BD%A0%E8%A6%81%E7%9A%84%22VPN%22%E5%9C%A8%E8%BF%99%E9%87%8C)
来介绍如何在Mac下科学上网，上面的文章使用的方案是ss账号方式（Shadowsocks）。

这篇文章主要是对上述文章的补充，提供了另一种方案选择——V2Ray，使用方法类似：买服务、下载客户端软件、配置软件。

### 通过本方案可以实现的目标
* 翻墙
* 操作简单，无需自建服务器，只需买个账号、下载一个V2Ray客户端即可
* 省钱，110元包年，每月100GB流量，每月重置
* 跨平台，同时支持iOS、Mac、Android（楼主未验证）、Window（楼主未验证）
* 不限设备数量
* 多IP切换，提供十几个国家和地区的IP切换，随切随用，即刻生效
* 一键测试，实时查看各个节点的网速

**就我个人使用情况来看，SS和V2Ray网速方面差不多，并没有表现的更优异。但V2Ray更能够抗检测(被墙)，没有SS那样经常无法访问，还是值得尝试的，这个还需要长期观察。**

### 什么是V2Ray
V2Ray是一款基础网络软件，它是[Project V社区](https://www.v2ray.com/)的研究成果。
Project V 是一个工具集合，它可以帮助你打造专属的基础通信网络。Project V 的核心工具称为 V2Ray，其主要负责网络协议和功能的实现，与其它 Project V 通信。V2Ray 可以单独运行，也可以和其它工具配合，以提供简便的操作流程。

#### V2Ray 跟 Shadowsocks 有什么区别？
区别还是有的，Shadowsocks 只是一个简单的代理工具，而 V2Ray 定位为一个平台，任何开发者都可以利用 V2Ray 提供的模块开发出新的代理软件。
简单来说，Shadowsocks 功能单一，V2Ray 功能强大。Shadowsocks 简单好上手，V2Ray 复杂配置多。

相对来说，V2Ray 有以下优势：
1. 更完善的协议（更安全，更难被墙） 
2. 更强大的性能（网络性能更好）
3. 更丰富的功能（因为V2Ray是一个综合的网络基础工具，网络代理只是它很小的一个功能）

V2Ray 有下面的缺点：
1. 配置更复杂
2. 产业链不成熟

更多关于V2Ray的介绍可以，参考

[V2Ray 配置指南](https://toutyrater.github.io/)

[V2Ray官网](https://www.v2ray.com/)

[V2Ray 简介](https://medium.com/@thomas_summon/v2ray-%E7%AE%80%E4%BB%8B-a9185b13616b)

### 方案篇

1 **购买服务**

https://portal.holytech.tech/aff.php?aff=532

登录这个网站，注册一个账号。下单后不满意可以在产品详情页申请退款。
（这个网站的SS服务，我已经用了一年多了，2019年又续费了，很满意。技术支持响应也很迅速，网速还OK。V2Ray服务也是他们近期推出的新服务，我也买了一个包年的服务）

点击 服务-订购新的服务-V2Ray

![](https://upload-images.jianshu.io/upload_images/3028987-e689e31633cc67e0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

可以看到，他们有三种套餐可以选择，可以根据自己需求选购。

根据提示付款后，进入产品详情页面。

可以看到，包年的套餐里面，站点还是蛮多的。

![](https://upload-images.jianshu.io/upload_images/3028987-13919b418f2f8349.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

2 **下载客户端**

V2Ray的主流软件——[V2RayX](https://github.com/Cenmrev/V2RayX/releases)

但是，这个软件没法批量导入配置，配置起来也很麻烦，也不支持中文。

在这里，我推荐另一款软件——[clashX](https://github.com/yichengchen/clashX/releases)

clashX也是和上面服务提供商（HOLYTECH）配合比较好的软件（HOLYTECH官网提供的教程居然是V2RayX的，反而没有clashX，也是让人捉急），且支持中文。

**（我目前使用的是v1.9.11版本，推荐使用此版本。最新版本v1.10.0好像有问题，批量拉取配置地址失败。）**

3 **配置客户端**

本文以clashX为主，讲述如何配置。V2Ray的配置可以参考，这篇博文[V2RayX使用教程](https://wiki.v2rayx.org/mac.html  )。

首先，进入HOLYTECH的产品详情页面，复制 "Window/Mac订阅地址"，下图红框所示。
![](https://upload-images.jianshu.io/upload_images/3028987-af6a315750cb1b7b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

其次，打开 clashX 客户端，配置-托管配置-设置地址，把上面复制的"订阅地址"粘贴到这里。"自动更新"勾选上，以便服务商更新配置后，我们能及时更新。

![](https://upload-images.jianshu.io/upload_images/3028987-ce869caa85b0b150.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![重要](https://upload-images.jianshu.io/upload_images/3028987-4de4559bccf9c379.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

最后，把"出站模式"设置为全局模式。
- 全局模式：所有域名都走代理
- 直连链接：不走代理(相当于代理关闭)
- 规则判断：相当于Shadowsocks里面的PAC，根据规则自动判断是否走代理。

4 **如何使用**

需要使用代理时，把"设为系统代理"勾上就算打开了，小猫图标变量；不使用时把"设为系统代理"取消，小猫图标置灰。

此外，clashX客户端还有一些其它功能，大家可以参考这篇文章 [Clash Win 和 Mac 使用教程 ](https://qust.me/post/f129ffb5.html)

### 高级篇

V2Ray这套方案同样可以和Proxifier配合可以实现让MacApp(比如终端、Xcode)走代理。

请先阅读[《Mac下如何科学上网——你要的"VPN"在这里》](https://github.com/CocoaKier/MacVPN/wiki/Mac%E4%B8%8B%E5%A6%82%E4%BD%95%E7%A7%91%E5%AD%A6%E4%B8%8A%E7%BD%91%E2%80%94%E2%80%94%E4%BD%A0%E8%A6%81%E7%9A%84%22VPN%22%E5%9C%A8%E8%BF%99%E9%87%8C)里的高级篇。

打开clashX控制台

![](https://upload-images.jianshu.io/upload_images/3028987-fc0d31578cd97d98.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

打开Proxifier，查看Profile中SOCKS5对应的端口，将clashX的SOCKS5对应的端口号改成和Profile一致的。

![](https://upload-images.jianshu.io/upload_images/3028987-9bd3fec34ae794a8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![](https://upload-images.jianshu.io/upload_images/3028987-0c318d47a1ae95b7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

完成后，当clashX（clashX切到"全局代理"）和Proxifier同时使用时，整个电脑就都走clashX代理了。

**如何验证呢**

打开终端，输入 curl ip.gs，查看自己的IP、国家和地区是否和当前代理匹配。

### 常见问题

1 **购买的SS服务和V2Ray服务，里面的站点外网IP是一样的吗**

你可能发现了SS服务和V2Ray服务里面站点有有重复，比如都有 US-C3 的站点，但是它们的外网IP不一样，亲测。这点我也联系过技术支持，也得到同样的回复。

**转载请注明出处，谢谢！**





