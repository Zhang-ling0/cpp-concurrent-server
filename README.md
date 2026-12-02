# 仿 muduo 库的高并发服务器组件库 (High-Concurrency Server)


## 项目简介
这是一个基于 C++11 从零手写的高性能网络底层组件库（仿 muduo 架构）。项目采用主从 Reactor 模型与 One Thread One Loop 设计思想，彻底实现连接级线程绑定，消除多线程数据竞争。在底层组件库的基础之上，实现了一个支持正则路由、URL 编解码、静态资源服务的 HTTP 高并发服务器。

[点击查看：完整功能与并发压测测试报告](./TEST_REPORT.pdf)

## 核心特性
- **主从 Reactor 模型**：主线程仅负责 `accept` 新连接，利用 `EventLoopThreadPool` 轮询分发至子线程；子线程独立运行 `EventLoop`，充分利用多核 CPU。
- **高效事件驱动**：基于 `epoll`（LT 模式）与非阻塞 I/O 构建，设计 `eventfd` 唤醒机制，完美解决 `epoll_wait` 阻塞与跨线程任务池的异步通知。
- **时间轮定时器**：手写时间轮（Time Wheel）结合 `timerfd`，高效管理数万非活跃连接的超时销毁，避免遍历全量连接的低效轮询。
- **安全与内存管理**：基于 `shared_ptr` 与 `enable_shared_from_this` 精细化管理连接生命周期；利用 `weak_ptr` 解决定时器刷新与连接销毁的交叉引用/野指针问题。
- **完整的 HTTP 协议栈**：自研状态机解析器（`HttpContext`），支持请求行、头部、正文的粘包/半包处理，支持 URL 编解码、长短连接自适应及目录穿越攻击防御。
- **动态用户态 Buffer**：底层采用 `std::vector` 实现，读写指针分离，支持头部空间复用与动态扩容，彻底解决 TCP 粘包与半包问题。

## 性能压测数据 (WebBench)
在 **2 核 2G** 的 Ubuntu 虚拟机环境下（同机回环压测，存在 CPU 抢占），实测数据如下：

| 压测场景 | 并发数 | 测试时长 | 总请求数 | 失败数 | QPS | 吞吐量 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **基准压测** | 500 | 10s | 21,930 | **0** | **2193** | 134 KB/s |
| **高压压测** | 1000 | 10s | 25,261 | **0** | **2526** | 154 KB/s |

**结论**：在 1000 并发极限施压下，服务器保持**零错误率（0 failed）**，且 CPU 与内存占用平稳。真实多机部署下，网络吞吐量与 QPS 将呈指数级提升。

## 目录结构
```text
.
├── source/               # 核心组件库源码
│   ├── server.hpp        # 网络底层引擎
│   ├── echo/             # Echo 测试模块
│   └── HTTP/             # HTTP 应用层协议模块
├── test/                 # 核心模块测试集
│   ├── BusinessTimeoutTest.cc     # 业务超时测试
│   ├── ConcurrentRequestTest.cc   # 并发请求测试
│   ├── ConnectionTimeOut.cc       # 连接超时测试
│   ├── DataTruncationTest.cc      # 数据截断/半包测试
│   ├── LongConnectionText.cc      # 长连接测试
│   ├── LargeFileTransferTest.cc   # 大文件传输测试
│   ├── server.cc                  # HTTP 服务器主程序
│   └── Makefile
├── WebBench-master/      # 压测工具 (已被 .gitignore 忽略)
├── TEST_REPORT.pdf       # 详细测试报告
├── .gitignore
├── LICENSE
└── README.md
```
## 快速开始
1. 编译项目
bash
make clean && make
2. 启动 HTTP 服务器
bash
cd test
./tcp_srv
（服务默认监听 8500 端口，支持静态资源映射与正则接口）

3. 客户端测试
使用 curl 或浏览器访问：

bash
curl -v http://127.0.0.1:8500/
使用 nc 测试半包/超时机制：

bash
nc 127.0.0.1 8500
## 测试用例覆盖
项目包含严格的底层网络测试，位于 test 目录下：

半包与截断处理：DataTruncationTest.cc 验证了 TCP 流式协议下畸形数据的接收能力。

并发与超时控制：ConcurrentRequestTest.cc 与 ConnectionTimeOut.cc 验证了高并发压力下的连接池调度与时间轮超时释放。

业务异常保护：BusinessTimeoutTest.cc 模拟了慢业务阻塞场景，验证服务器不被拖垮的隔离能力。

## 架构与设计思考
关于项目中核心难点的解决思路（包含时间轮并发刷新、weak_ptr 防野指针、主从 Reactor 线程协作等），请参阅文档 TEST_REPORT.pdf 的详细用例实测部分。

## 参考与致谢
架构设计参考：陈硕《Linux 多线程服务端编程：使用 muduo 网络库》
压测工具：WebBench