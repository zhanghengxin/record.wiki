## node 环境下
node --print-bytecode xxx.js
## chrome 环境下
受作者局限，仅提供一种方式

下载 chromium ———— chrome 的开发测试版本
在终端输入如下代码
```
∂≈#~> /Applications/Chromium.app/Contents/MacOS/Chromium --remote-debugging-port=9222 --js-flags="--print-bytecode" 
```
目前，浏览器查看字节码是浏览器操作的所有展示，作者尚且不能做到仅看js。