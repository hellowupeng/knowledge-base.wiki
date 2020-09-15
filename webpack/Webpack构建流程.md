## 基础概念

## 基本流程

1. 创建 Compiler 实例，用于控制构建流程，compiler 实例包含 webpack 基本环境信息
2. 根据配置项转换成对应内部插件，并初始化 options 配置项
3. 执行 compiler.run
4. 创建 Compilation 实例，每次构建都会新创建一个 Compilation 实例，包含这次构建的基本信息
5. 从 entry 开始递归分析依赖，对每个依赖模块进行 buildModule，通过 Loader 将不同类型的模块转换成 Webpack 模块
6. 调用 Parser.parse 将上面的结果转换成 AST 树
7. 遍历 AST 树，收集依赖 Dependency，并保存在 Compilation 实例的 dependencies 属性中
8. 生成 Chunks，不同 entry 生成不同 chunk，动态导入也会生成自己的 chunk，生成 chunk 后还会进行优化
9. 使用 Template 基于 Compilation 的数据生成结果代码

参考：

1. 前端面试星球/工程化
