## 基础概念

1. Webpack Compiler：将 JS 编译成 Bundle
2. Bundle Server：提供文件在浏览器的访问
3. HMR Server：将热更新的文件输出给 HMR Runtime
4. HMR Runtime：会被注入到 bundle.js 中，与 HMR Server 通过 WebSocket 链接，接收文件变化，并更新对应文件
5. bundle.js： 构建输出的文件

## 原理

1. 启动阶段
   1. Webpack Compiler 将对应文件打包成 bundle.js（包含注入的 HMR Server），发送给 Dev Server（Bundler Server）
   2. 浏览器即可以访问服务器的方式获取 bundle.js
2. 更新阶段（文件发生了变化）
   1. Webpack Compiler 重新编译，发送给 HMR Server
   2. HMR Server 可以知道哪些资源、哪些模块发生了变化，通知 HMR Runtime
   3. HMR Runtime 更新代码

## HMR 原理详解
