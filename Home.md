二、环境准备
pyhton环境变量准备：http://www.runoob.com/python/python-install.html
python安装及环境变量：http://www.python.org/
文档位置：https://www.python.org/doc/
开发工具下载：https://www.jetbrains.com/pycharm/download/
运行报错：ImportError: No module named yaml
百度即可搜到解决方案：http://www.cnblogs.com/taosim/articles/4155790.html

运行报错：No module named pil
百度即可搜索解决方案：https://www.lfd.uci.edu/~gohlke/pythonlibs/#pillow
安装方案：http://blog.csdn.net/u012428169/article/details/70210017
遇到的小坑：
安装pip.exe(一般情况下，安装完python后就会有pip.exe)，然后要引入wheel
1.先安装PIP
2.CMD命令进入C:\Python34\Scripts里面后再执行PIP命令安装pip install wheel
3.把文件最好放在\Script文件夹里面再pip install xxxx.whl
4.注意whl文件名不能改 必须一模一样和原名 

遇到的小坑：

（我现在要安装PIL库）下载的文件名：Pillow-5.0.0-cp27-cp27m-win_amd64.whl
现在报错：is not a supported wheel on this platform
按照下面的步骤试错：
1、查看当前的python支持的版本
2、修改下载的文件名：Pillow-5.0.0-cp27-none-win_amd64.whl
查看当前python支持的版本命令
安装PIL命令
https://jingyan.baidu.com/article/ff42efa929e6c8c19f220254.html

运行报错：No module named requests
解决方案：pip install requests

啊啊啊，又遇到一个小坑(测试邮件发送的时候报错：emailConf.py)：
'ascii' codec can't encode characters in position 1-3: ordinal not in range
解决方式：1、python 安装目录下：Lib文件夹，找到文件site.py
                2、找到文件中：http://blog.csdn.net/weixin_34722995/article/details/69486266
还是有问题：发送邮件错误535
解决方案：由于163邮箱没有开通POP3/SMTP协议，参考百度链接就可以解决
http://blog.csdn.net/haoaiqian/article/details/63256198?locationNum=3&fps=1
四、可以正常运行啦~~
