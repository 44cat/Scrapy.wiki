# 在win下Python3.6环境安装Scrapy
 
## 1. 引言
Scrapy框架结构清晰，基于twisted的异步架构可以充分利用计算机资源，是爬虫做大的必备基础。
下面讲解如何快速安装此框架并使用起来。

## 2. 安装Twisted

- 2.1 同安装Lxml库
    通过下载对应版本的.whl文件先安装twisted库，下载地址: http://www.lfd.uci.edu/~gohlke/pythonlibs/#twisted

- 2.2 安装twisted
    * 打开命令提示符窗口(win+R,输入cmd回车)，输入命令：
    * pip install E:\demo\Twisted-17.1.0-cp36-cp36m-win_amd64.whl(下载好的twisted模块的whl文件路径)

## 3. 安装scrapy
- twisted库安装成功后，安装scrapy就简单了，在命令提示符窗口直接输入命令： 
- pip install scrapy 回车
- 安装关联模块pypiwin32，在命令提示符窗口直接输入命令： pip install pypiwin32 回车
- 装其他库,例如eg:wordcloud，也是一样的装法。
- 去http://www.lfd.uci.edu/~gohlke/pythonlibs/#wordcloud 下对应版本轮子
- 再在cmd:
- pip install E:\DataCenter\py库 wordcloud-1.3.1-cp36-cp36m-win_amd64.whl
