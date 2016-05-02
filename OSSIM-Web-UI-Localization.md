
# OSSIM 菜单汉化教程

###更新日期2016年5月2日

----

以下所有测试基于USMALLINONE 30天试用版的VM，下载地址为：[https://www.alienvault.com/thank-you/free-trial](https://www.alienvault.com/thank-you/free-trial)，OSSIM应该同样适用。

以下为菜单汉化步骤：

## 为系统安装gettext
* 首先是进入OSSIM的管理后台，用SSH登录后，进入系统AlienVault Setup菜单，选择Jailbreak this Appliance即可使用Root权限进入后台
* 运行 `apt-get update`
* 运行 `apt-get install gettext`

上述命令如成功运行，进入第2步修改本地化。

假如发生错误，尝试运行alienvault-update更新系统后再重新运行上述命令安装gettext
系统更新命令：`alienvault-update --verbose --feed`

##  修改本地化
* 运行命令：`dpkg-reconfigure locales`
* 弹出下面菜单

![](https://raw.githubusercontent.com/dongdongdu/ossim/gh-pages/images/ossim-localization/ossim-1.png)

* 按键盘PageUp或PageDown来上下翻页，寻找到en\_US 及 zh\_开头的locale，使用space空格键来选中相应的locale，如下图我分别选中了 en\_US 开头的几个locale及 zh\_开头的几个locale

![](https://raw.githubusercontent.com/dongdongdu/ossim/gh-pages/images/ossim-localization/ossim-2.png)

![](https://raw.githubusercontent.com/dongdongdu/ossim/gh-pages/images/ossim-localization/ossim-3.png)

* 按tab键，选中ok，Enter回车
* 接下来选择default locale， 我这里选择 en\_US.UTF-8，tab后选中ok，Enter回车 

![](https://raw.githubusercontent.com/dongdongdu/ossim/gh-pages/images/ossim-localization/ossim-4.png)

* 至此，系统会生成相应支持的locale

##  上传ossim.po文件至OSSIM Server
OSSIM自带的ossim.po文件里的翻译为繁体，我已经将其用word转换为简体，请大家自行上传至OSSIM Server，我这里使用了 Putty自带的pscp工具，Mac或Linux可使用scp工具。

ossim.po 文件下载地址： https://github.com/dongdongdu/ossim/blob/gh-pages/images/ossim-localization/ossim.po

打开 https://github.com/dongdongdu/ossim/tree/gh-pages/images/ossim-localization ，选中 ossim.po， 另存为，来保存到本地


Windows系统下：
* 添加Putty目录C:\Program Files (x86)\PuTTY至系统变量path下，这样在windows任意目录下可运行pscp命令
* `pscp d:\ossim.po root@192.168.100.170:/root`
* 上述命令会将我提供的ossim.po 文件上传到ossim server的root目录下、

<font color=red>注意下，这里我提供的po文件里仍然保持UTF-8编码，即第17行，仍保持charset=UTF-8网上教程说修改为gb2312等，无需这么做，保持为UTF-8即可。</font>

![](https://raw.githubusercontent.com/dongdongdu/ossim/gh-pages/images/ossim-localization/ossim-5.png)


##  生成汉化文件
重新进入OSSIM Server的shell命令行窗口，运行以下命令：
* `cd /root`
* `ls`   确认之前上传的 ossim.po 存在
* `cd /usr/share/locale/zh_CN/LC_MESSAGES`
* `cp ossim.po ossim.po.bk` 备份原来的po文件
* `cp ossim.mo ossim.mo.bk` 备份原来的mo文件
* `cp  /root/ossim.po . `   将root目录的ossim.po 文件复制到当前目录并覆盖原文件。
* `msgfmt ossim.po -o ossim.mo`   生成ossim.mo文件。

如果运行msgfmt命令出错，通常为编码问题，解决方法之一就是维持ossim.po文件第17行的charset为UTF-8，不要修改为gb2312或其他编码。

##  让php强制编码为utf-8

<font color="red">这个步骤很重要，我之前参考网上教程后普遍存在的问题是二级菜单都能汉化，但是顶部的一级菜单老是出现乱码。解决方法其实就是一行代码 bind_textdomain_codeset()</font>

* `cd /usr/share/ossim/inclue/classes`   进入这个目录
* `vi  locale.inc`    打开locale.inc 这个文件
* 在文件底部，第116行添加一行代码`bind_textdomain_codeset($domain,”utf-8”)`; 如下图所示：

![](https://raw.githubusercontent.com/dongdongdu/ossim/gh-pages/images/ossim-localization/ossim-6.png)

##  让apach支持utf-8编码
* `cd /etc/apach2/conf-available`
* `vi charset.conf`
* 添加  `AddDefaultCharset UTF-8` ，或者移除前面的# ，去掉注释。如下图所示。

![](https://raw.githubusercontent.com/dongdongdu/ossim/gh-pages/images/ossim-localization/ossim-7.png)

* 然后运行`/etc/init.d/apache2 restart`来重启apache服务器

##  修改OSSIM Web UI界面语言
* 登陆ossim UI控制台，通常为 https://YourOSSIMIP/ossim/session/login.php
* 在 Configuration --> Administration --> Users下选择Chinese Simplifed 

![](https://raw.githubusercontent.com/dongdongdu/ossim/gh-pages/images/ossim-localization/ossim-8.png)

* 修改浏览器的编码为 UTF-8 编码，Chrome浏览器选择编码方法为 Settings --> More Tools --> Encoding --> UTF-8

![](https://raw.githubusercontent.com/dongdongdu/ossim/gh-pages/images/ossim-localization/ossim-9.png)

至此，大功告成！！！！

对于USM试用版来说，这个选择菜单只有Spanish和English，可以修改文件`/usr/share/ossim/include/languages.inc`文件来添加简体中文支持，如下图：

![](https://raw.githubusercontent.com/dongdongdu/ossim/gh-pages/images/ossim-localization/ossim-10.png)


##  补充翻译字符串
本教程提供的ossim.po文件肯定不完整，一级二级菜单还有大量字符串没有翻译，可以自行修改 ossim.po文件，补充字符串，按照如下格式添加即可：
- `msgid  “English Strings”`
- `msgstr “你翻译的字符串”`

![](https://raw.githubusercontent.com/dongdongdu/ossim/gh-pages/images/ossim-localization/ossim-11.png)

添加好后，重新执行步骤3，步骤4，并重启apache服务器即可。

##  让Vim至此utf-8

这个步骤不是必须的，但是可以方便在OSSIM Server里查看和修改po文件

* `vi /etc/vim/vimrc`
* 文件的末尾添加如下两行
* `set encoding=utf8`
* `set fileencodings=ucs-bom,gbk,gb2312,gb18030,utf-8,latin1`
* 同时指定自己的远程登录时字体编码为UTF-8

##   其它方法
参考文献2里提供的方法是直接修改php文件里的字符串，这样也可以，就是工作量偏大，而且不方便统一维护。其修改文件为`/etc/share/ossim/include/classes/menu.inc` 这个文件里包含了顶部菜单里的显示名称与相关链接。按照参考文献2里提供的方法来一一修改也能汉化。

##   【参考文献】
1.	[http://blog.chinaunix.net/uid-17326582-id-3641650.html](http://blog.chinaunix.net/uid-17326582-id-3641650.html)
2.	[http://secsky.sinaapp.com/459.html](http://secsky.sinaapp.com/459.html)
3.	[http://linuxfocus.net/post/108](http://linuxfocus.net/post/108)


 
