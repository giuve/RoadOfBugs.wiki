### 准备
- 下载[tolua_runtime](https://github.com/topameng/tolua_runtime)和[pbc](https://github.com/cloudwu/pbc)
- 安装xcode

### 编译
- 解压tolua_runtime，用xcode打开macnojit/tolua.xcodeproj
- 菜单/Product/Scheme/Editor Scheme/Run/Info，将BuildConfiguration由Debug改为Release
- 在Build Settings将Architectures修改为Standard Architectures；Build Active Architecture Only选择No
- 在ToLua文件夹中新建一个Group，并命名为pbc（与cjson、lua、luasocket同级），解压pbc，并将src中所有文件和binding/lua/pbc-lua拖进新建的Group中
- 菜单/Product/Clean Build Folder；菜单/Product/Build。
- 将Product中的tolua.bundle拷贝到项目中Assets/Plugins替换原有文件

### 有哪些坑
- 如果使用的是默认的Lua5.1,在tolua-cjson.c中有一个方法luaL_setfuncs被宏控制，会导致编译失败，将#if 0改为#if 1