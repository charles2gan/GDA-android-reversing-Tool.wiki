
GDA3简介(官网下载)
GDA是一款简洁、轻便、快速的交互式Android反编译分析工具，工具提供强大的静态分析功能，目前支持apk、dex、odex、oat类型的android文件。
在Android可执行文件反编译分析上，GDA摆脱了使用java速度慢的问题，完全采用C++完成核心解析功能，并且使用了字节码直接转java伪代码的解析方式，无需转换成smali汇编后在做反编译，大大提升了解析速度。
此工具提供了很多实用工具，如查壳功能、odex转dex、oat转dex、xml二进制解析器、算法工具、android设备内存dump等等功能，在交互式分析上，提供了字符串、方法、类和域交叉引用查询、调用者查询、搜索功能、注释功能、分析结果保存等等功能。
GDA3中作者重写了所有反编译器代码，从反汇编、数据流分析、中间语言优化、结构化分析等都做了重大改变，同时极大的优化DEX解析引擎、恶意行为检测引擎、查壳引擎，相比GDA1、GDA2，在分析速度、稳定性、使用体验方面都有极大的改善和提升。
一、主界面说明
打开GDA并且将你所要分析apk文件拖拽到软件界面上：
![](https://pic1.zhimg.com/80/v2-2d8f5567d5cedf69d56327bd8ad9868c_hd.jpg)
1.查看所有字符串；2.查看所有使用过的字符串；3查看所有API；4.查看AndroidManifest文件；5.十六进制浏览数据；6.可疑(恶意行为分析)；7.漏洞静态扫描(尚待实现)；8.展开权限并查看权限所属模块(方法)；9.类及方法，如果出现多个DexClass*表示apk采用mulitdex技术。10、Dex头，没点击DexClass可展示相应的头，每个色块代表头部不同的区域，鼠标移动在其上面可以看到提示，每个偏移可右键跳转到偏移所在的数据区。11、申请的权限概览；12、搜索/访问记录，双击可查看历史访问；13、点击进入入口函数(method)；14、连接android设备进行内存dump。
如果APP被加固处理，GDA会对加固进行自动识别，显示在Dex头和APK权限之间，如果没有被加固，则不显示。如图：
![](https://pic2.zhimg.com/80/v2-c518feed25e9f851014dd7fc17e4be89_hd.jpg)
点击Entry按钮可以进入到APK的入口函数：

![](https://pic4.zhimg.com/80/v2-4d4e28790f3f93936455539210b0e303_hd.jpg)

在java代码区，可以按F5查看smali汇编代码。
![](https://pic3.zhimg.com/80/v2-c0511d08c989018201cb5619160fcdaa_hd.jpg)
双击一个方法可以进入该方法，查看其代码，X交叉引用查看调用者。
![](https://pic3.zhimg.com/80/v2-281bd69c3ca302023d918b0a72330db2_hd.jpg)

二、快捷键说明
快捷键功能说明
GDA快捷键功能说明
快捷键	功能说明
X	交叉引用,定位调用者（支持字符串，类，方法，域，实用于smali和java）
Esc/<-/Backspace	退回到上一次访问的方法或者类
->	下一个访问的方法或者类
G	跳转到指定偏移地址的方法
N	光标放在变量/方法/类上，可以修改相关名称
S	全局搜索
C	添加注释，仅支持java窗口
鼠标双击	光标置于方法处，双击可以进入查看方法或者其他数据。
M	光标置于指令行时编辑指令，仅支持smali窗口
UP	把焦点放在左边树形控件上，按下up键可以访问基于内存的上一个方法
Down	把焦点放在左边树形控件上，访问基于内存的下一个方法
D	Dump方法的二进制数据，仅支持smali窗口
Enter 	对所有编辑框的输入修改生效
H	16进制显示窗口
Ctr+H	查看搜索记录
Ctr+A	全选
Ctr+C	拷贝
Ctr+V	粘贴仅适用可剪切的控件)
Ctr+X	剪切(仅适用可剪切的控件)
Ctr+F	查找当前窗口的字符串
Ctr+S	保存当前修改生成GDA数据库文件，如方法名，类名，指令修改、注释。
![](https://pic4.zhimg.com/80/v2-1d4ae0c1426914f7618ee9cca27006ab_hd.jpg)
三、辅助工具
1.二进制XML解码
完全自主实现的解码，可绕过反解码技术，成功解析XML。

2.算法工具
实现加密解密功能，实现了如下算法：
Hash算法: md2 md4 md5 sha sha1 sha224 sha256 sha384 sha512
对称加密：des idea rc2 rc4 rc4-40 rc2-40 rc2-64 bf cast5 aes(128 192 256)及其相应的模式如ecb cbc ofb cfb，其他模式如（cfb1 cfb8）
非对称加密：RSA
编码算法：base62, base64
![](https://pic3.zhimg.com/80/v2-c559e51bfe9d478e32aedfbad2ce0b26_hd.jpg)

3.进程内存dump工具
具体使用参考如下链接：
https://zhuanlan.zhihu.com/p/26341224
![](https://pic2.zhimg.com/80/v2-7ff763feb4ddc4a415364fdd44c152cd_hd.jpg)

4.搜索工具（S）
![](https://pic3.zhimg.com/80/v2-8e726504d0dee96b99e164633615c03e_hd.jpg)


四、Android病毒静态分析实例
本节通过一个病毒样本文件来介绍GDA的基本使用方法。
A．概要分析
主要从整体上对APK做一个简单的了解和掌握，以下以一款Android病毒为例来介绍GDA的使用。
1.首先，可以直接将样本拖入GDA，非常快的我们能够看到分析主界面。我们根据主界面判断其是否有加固，如果有加固主界面会显示，如果没有显示代表没有加固。
![](https://pic3.zhimg.com/80/v2-b85d799df070360d5cfb740af3afb30a_hd.jpg)
2.然后可以检查看看该病毒开启了扫描敏感权限，从主界面中我们可以看到该病毒开启了很多敏感权限。
![](https://pic1.zhimg.com/80/v2-93908481de29c2964bf0c7123786f01c_hd.jpg)
3.我们通过如下红色标记的工具栏看到该APK的签名信息。
![](https://pic3.zhimg.com/80/v2-cede7ccb83f11ac166ad8171814e2d16_hd.jpg)
4.接下来可以通过树形框中AndroidManifest来分析该病毒所使用的Activity,Service，receive等信息。
![](https://pic4.zhimg.com/80/v2-445779fb10266c1925ecbb052b024da7_hd.jpg)
5.接下来还可以通过树形框中的MalScan来了解该病毒大致的恶意行为。
![](https://pic2.zhimg.com/80/v2-a2c1d6a0e733e25a798c11b3a00fefad_hd.jpg)
可以看出该病毒具有很多恶意的操作。行为描述下面的是产生该种类型的恶意行为的实现方法。双击method@可以进入该方法中查看，比如点击进入” #读取联系人、短信等信息:”的[method@0001e5]:  com.itcast.cn112.m.a
![](https://pic4.zhimg.com/80/v2-a5533020c28f5c230d6422b26f619e4f_hd.jpg)
看smali比较费劲，按F5可以查看反编译的代码。如图
![](https://pic3.zhimg.com/80/v2-772f012ccd688e3cdc4bf600fa775866_hd.jpg)
可以看出，这个方法中实现了短信箱的读取，具体方法的分析后面介绍。
6.此外概要分析时，还可以通过查看该APK所使用的字符串和API来做分析。其中AllStrings会获取该APK所有的字符串，而AppStrings只会获取APK有效类会用到的字符串，相对来说AppStrings是更有用的字符串。其中string@区域同样支持交叉引用(X)，编辑(右键菜单)，双击操作。
![](https://pic4.zhimg.com/80/v2-fbf2ff22757ac17c89549df822b2f6e3_hd.jpg)
AllAPI的method@区域支持交叉引用的功能
![](https://pic4.zhimg.com/80/v2-ab48b60dd580241eb4fd86c759c6c357_hd.jpg)

B、JAVA伪代码分析

主要从APK的执行逻辑和执行流程上对APK进行全面的分析，以下简单介绍GDA的基本使用那么方法。
1.从入口点分析，点击entry按钮进入APK的执行入口函数，MainActivity的onCreate函数是该APK第一个执行函数。
![](https://pic1.zhimg.com/80/v2-58a18bcf048d94c7a49e62ac0e912478_hd.jpg)
为了高效的分析整个APK，我们需要对识别出来的方法或者类进行识别，GDA可以修改方法名称和做注释。
双击a.d（）;进入该方法
![](https://pic1.zhimg.com/80/v2-0c271ac28566d784e427a8f6e5af449c_hd.jpg)
可以看出该方法只是一个做日志的方法，所以我们修改函数名称为log
![](https://pic4.zhimg.com/80/v2-87c48687ba577d21c5737c725f868503_hd.jpg)
通过同样的方法，把所有可以识别的方法进行修改。
![](https://pic1.zhimg.com/80/v2-07953fe82fc9a6ad80fa853b71eb534c_hd.jpg)
有时需要进一步描述，因此可以使用注释功能（C）。
![](https://pic4.zhimg.com/80/v2-cbdd943eb804fe043b2090d1a0364bd7_hd.jpg)
很多时候需要看当前方法的调用者，这时可以通过交叉引用来查看。
![](https://pic1.zhimg.com/80/v2-968febfa7b9cae9b147fff467ba45ef8_hd.jpg)
有时候也需要知道当前字符串在什么地方被使用了，可以把鼠标放在字符串双引号之间，按X查看引用的方法。
![](https://pic4.zhimg.com/80/v2-e1b4163f9b2d90563f49173b65107927_hd.jpg)

做逻辑和流程分析时需要对每个方法进行分析，尽可能覆盖所有方法进行功能识别。