## 原则 1：充分利用计算资源

- 多线程/多实例构建：HappyPack（不维护了）、thread-loader

## 原则 2：最小构建，最理想情况修改组件代码，只重新构建当前组件

- DLL：使用 DLLPlugin 进行分包，使用 DLLReferencePlugin 对 manifest.json 引用，让一些基本不会改动的代码先打包成静态资源，避免反复编译浪费时间。
- 充分利用缓存提升二次构建速度：
  - babel-loader 开启缓存
  - terser-webpack-plugin 开启缓存
  - 使用 cache-loader 或 hard-source-webpack-plugin （注意：thread-loader 和 cache-loader 两个要一起使用的话，先放 cache-loader 接着是 thread-loader 最后才是 heavy-loader）
- 缩小打包作用域：
  - exclude/include（确定 loader 规则范围）
  - resolve.modules 指明第三方模块的绝对路径（减少不必要查找）
  - noParse 对完全不需要解析的库进行忽略
  - IgnorePlugin（完全排除模块）
  - 合理使用 alias

参考：

1. 前端面试星球/工程化
