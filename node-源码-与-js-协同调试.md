# 搭建 C++ 运行环境
> Mac + CLion
CLion 是一款 [傻啦吧唧，这不是论文](https://en.wikipedia.org/wiki/JetBrains#CLion)
如果你想要 [免费的，](https://www.jetbrains.com/clion/) 没有
但是里面包含全部C++编译的玩意儿。。。
# 搭建项目
安装完毕你需要 [node 源码](https://github.com/nodejs/node.git)
下载过程十分缓慢，我计算了一下，10kb/s，大概是五天时间。
你可以 找 **远航** ^我同事，你不认识很正常^ 他可以翻墙 `只能用绿灯`
然后将node-master 文件夹放入你的项目中
在此之前，因为需要编译，在你的 terminal 输入 
~~~
./configure --debug
~~~
然后输入
~~~
make -C out BUILDTYPE=Debug -j 4
~~~
> -j 4 是指进程数，你可以往多了写，但容易报错

> 编译过程十分漫长，你可以看个“浙江卫视”

# 配置debug文件
兄弟们没有图片你们是不是看的很心酸。。。<br>
没办法，还得上传。。。<br>
编译之后，会生成node 运行文件
![编译之后，会生成node 运行文件](https://upload-images.jianshu.io/upload_images/3809332-78e2c113f7b10312.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
**Program arguments**
运行执行文件的喽喽，都是node 命令 的执行参数
~~~
--inspect=127.0.0.1:9229 
~~~
这个配置是为了在谷歌浏览器上调试
详情请参考，[node 官方文档](https://nodejs.org/en/docs/guides/debugging-getting-started/)
# js调试配置
首先，在你的js运行文件上加入debugger <br>
然后，打开，[inspect](chrome://inspect/#devices), 地址是chrome://inspect/#devices
# 运行debug
点击这个小虫子
![image.png](https://upload-images.jianshu.io/upload_images/3809332-5b85c10b42006845.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
这样，js 脚本就和 node 源码同时 调试了。

过程。。。一般般
就是时间慢
有问题，请在isses中留言



<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/3.0/"><img alt="知识共享许可协议" style="border-width:0" src="https://i.creativecommons.org/l/by-nc-sa/3.0/88x31.png" /></a><br />本作品采用<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/3.0/">知识共享署名-非商业性使用-相同方式共享 3.0 未本地化版本许可协议</a>进行许可。