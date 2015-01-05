最近由于项目需要，开发了两个node native插件，开发过程中遇到了很多问题，在此记录下来。

+ node native插件的稳定性
+ node-gyp
+ Windows下能否用cygwin来编译node扩展?
+ node native插件开发资料

###node native插件的稳定性
为了减少安装困难，所以需要提供编译好的二进制包。经过测试，node native插件的稳定性比较差，不同node版本下可能需要编译当前这个版本的插件，这给维护带来了很大障碍，经过对0.8.0以上版本做测试，某些版本下编译的native插件是可以通用的，对照如下；


|版本区间|编译时使用版本|
|:-----|:-----------|
|0.8.0-0.8.25|0.8.0|
| 0.9.9-0.10.13|0.9.9（注，linux下0.9.9无法跟0.10.x的通用）|
|0.9.2-0.9.8|0.9.2|
|0.9.1-0.9.1|0.9.1|
|0.9.0-0.9.0|0.9.0|

查看node的changelog，0.9.x没有一个是稳定版，所以做考虑。

只需要在`0.8.0`，`0.9.9`两个版本下编译后，就可以满足绝大多数情况了。

**此兼容性和v8版本有关系，也可按照v8版本进行编译**

###node-gyp

[node-gyp](https://github.com/TooTallNate/node-gyp) 开发native必备工具，也是npm编译native插件必备工具。

关于node-gyp有以下问题：

+ 编译特定node版本下的扩展（不想安装这个版本的node），执行命令`node-gyp rebuild --target=0.8.25`，加--target=`<node version>`参数就可以了
+ 想静态编译库？这个只需要在library填上这个库的.a文件（静态文件）即可。

```javascript
{
    'targets': [{

        'target_name': 'pngquant_native',
        'cflags': [
            '-g',
            '-DNO_ALONE',
            '-DDEBUG',
            '-fno-inline',
            '-O0',
            '-fstrict-aliasing',
            '-ffast-math',
            '-funroll-loops',
            '-fomit-frame-pointer',
            '-ffinite-math-only',
            '-std=c99'

        ],
        'sources': [
            'src/pngquant_native.cpp',
            'src/pngquant/pngquant.c',
            'src/pngquant/rwpng.c',
            'src/pngquant/lib/pam.c',
            'src/pngquant/lib/mediancut.c',
            'src/pngquant/lib/blur.c',
            'src/pngquant/lib/mempool.c',
            'src/pngquant/lib/viter.c',
            'src/pngquant/lib/nearest.c',
            'src/pngquant/lib/libimagequant.c',
        ],
        'conditions': [
            ['OS == "win"', {
            }, {
                'libraries': [
                    '/usr/local/lib/libpng.a',
                    '/usr/local/lib/zlib.a'
                ]
            }]
        ],
    }]
}
```

###Widnows下能否用cygwin来编译node扩展?
有时候你也许会引用一些C99写的库，这时候在VS下就悲剧了，VS现在不支持以及将来也不会支持C99。同样我也遇到了这样的问题，我尝试想用cygwin提供的gcc编译，但是考虑良久后发现编译成功了也不行。

+ 需要用cygwin编译node，这使得丧失了通用性
+ 要修改node源码，丧失可维护性

因此，遇到这样的问题可以尝试用C++改写C99的代码 ^_^

###node native插件开发资料

+ [https://github.com/kkaefer/node-cpp-modules]()
