## 三次握手

1. 建立连接时，客户端发送带 SYN 标记的数据包(SYN=j)到服务器，并进入 SYN_SEND 状态；
2. 服务器收到 SYN 包，发送带 ACK 与 SYN 标记的数据包，服务器 B 进入 SYN_RECV 状态；
3. 客户端收到数据包后，向服务器发送带 ACK 标记（ACK=k+1）的数据包，客户端和服务器进入 ESTABLISHED 状态。

## 四次挥手

参考：

1. [TCP 的三次握手、四次挥手--非常详细讲解](https://blog.csdn.net/smileiam/article/details/78226816)
