处理方案 | 时间1 | 时间2 | 时间3 | 时间4 | 分析 | 备注
-|-|-|-|-|-|-
start | 114.33s	|-|-|-|-|-
start-0612 | 205.60s | 108.17s | 110.36s |-|-|-	 	 	 
去掉eslint-loader | 140s | 91.31s | 81.63s | 74.35s |-|-| build-optmize-20190610（钌哥分支）
添加dll | 153.81/37.75s |66.89s |64.33s |67.51s | build-optmize-20190610-dll（钌哥分支）
加入多线程 | 120.42s | 202.90s | 125.06s |-|-|-	 	 
加入多线程处理vue |	114.14s | 116.17s	 	 
加入多线程vue+css | 122.39s | 114.75s | 119.03s |-|-|-		 	 
使用splitChunks 缓存 | 133.09s | 130.10s | 依旧会编译 |-|-|-
使用dll 缓存 | 161.47s | 120.94s | 133.44s | 编译过程中无法剔除 node_modules 模块/ 报错	| Module parse failed: Unexpected token
** 使用dll 缓存且去掉多线程 | 190.47s | 121.30s | 114.04s | 109.33s |-|-|
** 去掉eslint-loader | 114.71s |64.48s |68.72s |69.89s | 	 
** dll 压缩优化 | 61.327s | 66.532s | 55.688s | 52.794s |-|-
-| 61.75s | 59.42s | 60.04s | -|-|-	 	 
** 使用特殊缓存	| 75.11s | 55.97s | 37.73s | 35.92s | 第一次~55s,第二次之后~36s ▲ 修改后时间波动在 35s~61s | ☆★☆ 最终选择的方案
// 去掉eslint + 使用特殊缓存 | 74.94s | 44.48s | 41.50s | 48.95s | 

# eslint-loader 移入开发配置中 （-40s）
将eslint-loader 放入webpack.dev.conf.js 中

# 添加 dll （-10s）
## 文件位置

将第三方插件打包

放入dist/dll 文件夹下

## 考虑了三个方面

不同级别区分
必用、会升级
大部分用、会升级
少部分用、会升级
不会升级
可配置,放入dist 中，以便打包
按需获取，减少xhr请求
## 后续

还有许多包可以独立
dist包在本地就不能随便删除
## 结果分析图
![webpack 速度优化](https://upload-images.jianshu.io/upload_images/3809332-3d3fa45990891b57.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

```js
// webpack.base.conf.js
const DllReferencePlugin = require('webpack/lib/DllReferencePlugin');
const path = require('path')
const dllPath = path.join(config.build.assetsRoot,'dll');
 
module.exports = {
    plugins:[
        ...
        new DllReferencePlugin ({
            // 索引文件中请求的上下文
            context:dllPath,
            scope: 'var',
            manifest:require(path.join(dllPath, './vendor.manifest.json'))
        }),
        new DllReferencePlugin ({
            // 索引文件中请求的上下文
            context:dllPath,
            scope: 'var',
            manifest: require(path.join(dllPath, './uiLib.manifest.json'))
        }),
        new DllReferencePlugin ({
            // 索引文件中请求的上下文
            context:dllPath,
            scope: 'var',
            manifest: require(path.join(dllPath, './commonDict.manifest.json'))
        }),
        new DllReferencePlugin ({
            // 索引文件中请求的上下文
            context:dllPath,
            scope: 'var',
            manifest: require(path.join(dllPath, './pictureLib.manifest.json'))
        }),
        ...
    ]
}
// webpack.dll.conf.js
const VueLoaderPlugin = require('vue-loader/lib/plugin')
var vueLoaderConfig = require('./vue-loader.conf')
const DllPlugin = require('webpack/lib/DllPlugin');
const path = require('path');
// 使用可配置地址 【固定在打包文件中 文件名为/dll】
var config = require('../config')
const dllPath = path.join(config.build.assetsRoot,'/dll');
 
module.exports = {
    // mode: '',
    entry: {
        // D vue: ['element-ui','iview', 'pinyin', 'bwUi','echarts','axios','viewerjs','vuex','vue', 'vue-router', 'pdfjs-dist']
        // 分级: 钌哥使用分级区别使用周期
        // 按需加载
        // △ 目前没有资料和实验验证 独立相关依赖是必要的
        // 必要的
        'vendor': ['vue','vue/dist/vue.esm.js','jquery','vuex','vue-router','axios','echarts'],
        // 组件lib, pdf 因为用到的地方比较多，放在此处
        'uiLib':['iview','element-ui','bwUi','pdfjs-dist'],
        // 影像lib 不经常用到的，特殊产品用到的 -- 减少连接
        'pictureLib':['viewerjs'],
        // 长久不会更改的
        'commonDict':['./src/assets/libs/js/city.js','./src/assets/libs/js/focus.js','./src/assets/libs/js/openInputSelect.js']
    },
    output: {
        // 文件名
        filename: '[name]_dll.js',
        // D 路径 放入dist路径下
        // D path: path.join(__dirname, '../dist'),
        // 路径 放入打包文件下 (可配置)
        path: dllPath,
        // 导出库(exported library)的名称
        // GI : https://github.com/webpack/webpack/tree/master/examples/multi-part-library
        library: '[name]_dll'
    },
    module: {
        rules: [
            {
                test: /\.vue$/,
                loader: 'vue-loader',
                options: vueLoaderConfig
            },
            {
                test: /\.js$/,
                loader: 'babel-loader?cacheDirectory',
                // include: [resolve('node_modules/pinyin'), resolve('src'), resolve('test')]
            },
        ]
    },
    plugins: [
        new VueLoaderPlugin(),
        new DllPlugin({
            // 索引文件，聚集到 manifest 配置
            // 与 output.library 保持一致
            name: '[name]_dll',
            // 索引文件中请求的上下文
            context:dllPath,
            // D 放入dist路径下
            // D path: path.join(__dirname, '../dist', '[name].manifest.json'),
            // 路径 放入打包文件下 (可配置)
            path: path.join(dllPath, '[name].manifest.json'),
        })
    ]
}
// 执行命令
// package.json
scripts:{
    ...
    "build:dll": "webpack --progress --profile --json > dll.json  --config  build/webpack.dll.conf.js",
    ...
}
```