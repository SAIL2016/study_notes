# 疑惑

1. 回调函数



服务器端存储了一些文件，浏览器可以通过http请求图片或文件，服务器会将这些资源发送回浏览器。当浏览器能够解析资源时，能够显示出内容，如果不能解析，会将它们下载到本地。

Http高并发服务器（Reactor 模型）

项目为B/S架构

- Http协议

  - 请求：

    1. 请求行

    2. 请求头

    3. 空行

    4. 请求数据。post请求有数据，get请求是空的

  - Http响应
    1. 状态行（404 NOT FOUND，200 OK）
       1. 响应头
       2. 空行
       3. 相应数据
  - 入门书籍：图解Http

- HTML：掌握最基本的标签的使用。美化需要CSS，事件处理需要JS

- Web服务器

  - 版本1：C语言版
    - 多线程
    - epoll（IO多路转接的模型）
  - 版本2：C语言版
    - 线程池
    - 单反应堆（Reactor）+多反应堆 模型
    - select+poll+epoll
  - 版本3：C++版
    - C语言->C++的代码重构
    - C++11新特性

- 回调函数

  - 反应堆模型的基础
  - 典型应用
    - 信号捕捉（Linux），win不是基于信号的
      - signal
      - sigaction
    - 多线程
      - C语言：pthread_create()函数
      - C++：thread类
    - Qt的信号槽机制connect（注册函数），Qt里的信号槽和Linux里的信号是两码事，完全不一样
    - 可调用对象包装器、绑定器，把不同类型的可调用对象进行类型的统一，有利于数据的传递。
      - function
      - bind
    - libevent，用到了大量的回调。

- 关于Linux

  - 版本
    - Ubuntu
    - CentOS
    - 其他版本的Linux
  - 要求：会查man文档
    - 掌握一些基本的Linux命令
    - 掌握一些Linux系统API：文件读写，套接字通信，线程同步
    - 熟悉Linux下网络编程
    - 熟悉Linux多线程编程
    - 熟悉IO多路复用

- 开发工具

  - 推荐VS2017及以上版本
  - 其他

Linux 中的信号（Signal）捕捉和 Qt 中的信号槽（Signal and Slot）机制是两种不同的概念和实现。

1. Linux 信号捕捉：

   在 Linux 中，信号是一种进程间通信的机制，用于通知进程发生了某个事件。例如，SIGKILL 信号表示进程终止，SIGSEGV 表示段错误等。使用 `signal` 函数可以为进程设置信号处理函数，当接收到相应的信号时，系统会调用相应的信号处理函数。这是一种底层的系统级别的事件通知机制。

   示例代码：

```c++
#include <stdio.h>
#include <signal.h>

void signal_handler(int signum) {
    printf("Received signal %d\n", signum);
}

int main() {
    // 注册信号处理函数
    signal(SIGINT, signal_handler);

    while (1) {
        // 等待信号
    }

    return 0;
}
```

2. Qt 信号槽机制：

在 Qt 中，信号槽机制是一种用于对象间通信的机制。对象可以通过发射信号来通知其他对象，而其他对象可以连接到这个信号并在信号触发时执行相应的槽函数。这是一种高层的、面向对象的事件通知机制。

示例代码：

```c++
#include <QObject>
#include <QCoreApplication>
#include <QDebug>

class MyObject : public QObject {
    Q_OBJECT

public slots:
    void handleSignal() {
        qDebug() << "Signal received";
    }
};

int main(int argc, char *argv[]) {
    QCoreApplication a(argc, argv);

    MyObject obj1, obj2;

    // 连接信号和槽
    QObject::connect(&obj1, SIGNAL(mySignal()), &obj2, SLOT(handleSignal()));

    // 发射信号
    emit obj1.mySignal();  // 这会触发 obj2 的 handleSignal 槽函数

    return a.exec();
}
```

总的来说，Linux 中的信号捕捉是一种操作系统级别的底层机制，用于处理进程的事件通知。而 Qt 中的信号槽机制是一种高层的、面向对象的机制，用于实现对象间的事件通信。两者用途和实现方式都不同。





多线程+反应堆模型避免“惊群”效应：5个生产者线程通过环境变量阻塞后，消费者生产了一个任务并唤醒了多个生产者，这些生产者只能有一个能运行，但是其他生产者也会消耗CPU资源。



![image-20240110155544624](assets/image-20240110155544624.png)

队列用链表实现

线程池线程数量为0则是单反应堆模型

主线程用于检测有无新连接，线程池用于处理连接



![image-20240110155557992](assets/image-20240110155557992.png)

指定了读写回调





![image-20240110155621000](assets/image-20240110155621000.png)





![image-20240110155642807](assets/image-20240110155642807.png)

type：标识对文件描述符执行的动作：添加，删除，修改                                         



![image-20240110155701831](assets/image-20240110155701831.png)





![image-20240110155714383](assets/image-20240110155714383.png)





![image-20240110155725638](assets/image-20240110155725638.png)

当threadNum=0，则使用主线程的eventLoop



![image-20240110155743237](assets/image-20240110155743237.png)



![image-20240110155757827](assets/image-20240110155757827.png)





![image-20240110155816074](assets/image-20240110155816074.png)





使用ssh将windows上的代码文件传输到Linux，并在linux上编译

```c
// 设置端口复用（可选）
// 函数设置的是套接字的属性
int opt = 1;// 指定为1表明可以复用绑定的端口
// 主动断开连接的一方，断开连接后，要等到2msl，大约1分钟才能释放端口，没有释放之前不能被其他程序使用
// 设置复用后可以在2msl期间被其他程序使用
// sizeof后面跟的就是一个变量名时，可以省略括号。像struct node就不行
// int ret = setsockopt(lfd,SOL_SOCKET,SO_REUSEADDR,&opt,sizeof opt);
int ret = setsockopt(lfd,SOL_SOCKET,SO_REUSEADDR,&opt,sizeof(opt));
```

http换行用的是\r\n

查文档：https://tool.oschina.net

sprintf对字符串格式化

sscanf对格式化的字符串拆分

linux提供了发送文件的函数`sendfile(int out_fd,int in_fd,off_t *offset,size_t count);`

```c
struct stat st;
char subPath[1024] = { 0 };
sprintf(subPath, "%s/%s", dirName, name);
stat(subPath, &st);
if(S_ISDIR(st.st_mode))
```

特殊字符不能正常显示：

get请求的请求行中不能带特殊字符，会把它们转成utf-8

反应堆模型：通过它监测事件，监测完事件对其进行一系列处理

```c
// 定义函数指针
// 使用 typedef 创建一个新的类型名 add_ptr
// 这里 add_ptr 就是 int (*)(int, int) 的新名字
typedef int (*add_ptr)(int, int);
```

如果在源文件中实现一些API函数，并且在头文件中进行声明，那么只需要包含头文件就可以调用对应函数，在头文件中声明的都是全局函数。如果不需要是全局函数，在源文件里给函数名加上static，表明此函数作用域是当前源文件。

在其他源文件使用当前源文件的变量，使用关键字extern

`calloc = malloc+初始化为0`

文件描述符数量不多，并且大多数处于激活状态，使用poll和select好

**流程**

1. 首先在main函数创建一个TcpServer，并启动。

   ```c++
   TcpServer* server = new TcpServer(port, 4);
   Debug("TcpServer初始化完成");
   server->run();
   ```

2. 启动TcpServer时，线程池也启动了

   ```c++
   m_threadPool->run();
   ```

3. 接着new了一个channel对象，里面封装了用于监听的文件描述符，并检测它的读事件，读事件触发时，对应的处理函数是acceptConnection，参数是TcpServer实例。

   ```c++
   Channel* channel = new Channel(m_lfd,
   	FDEvent::ReadEvent, acceptConnection, nullptr, nullptr, this);
   ```

4. 把这个channel对象添加到主反应堆模型的任务队列里面，主反应堆模型对应的就是主线程。接着运行主反应堆模型。因此acceptConnection是在主线程完成的。

   ```c++
   m_mainLoop->addTask(channel, ElemType::ADD);
   m_mainLoop->run();
   ```

5. acceptConnection利用用于监听的文件描述符与客户端建立连接，得到用于通信的文件描述符。从主线程的线程池中取出一个子线程的反应堆实例，将这个用于通信的文件描述符和反应堆实例传递给TcpConnection

   ```c++
   int cfd = accept(server->m_lfd, NULL, NULL);
   EventLoop* evLoop = server->m_threadPool->takeWorkerEventLoop();
   TcpConnection* conn = new TcpConnection(cfd, evLoop);
   ```

6. 在TcpConnection里，对传进来的文件描述符进行封装，为其指定读写以及关闭事件出发后的处理函数。

   ```c++
   m_channel = new Channel(fd, FDEvent::ReadEvent, processRead, processWrite, destroy, this);
   ```

7. 如果读事件出发，说明客户端有数据发送过来。首先读数据，接收到的数据保存到了m_readBuf。读到数据之后开始解析客户端发送来的http请求协议。解析到的有效数据保存在m_request对象中，基于这些数据使用m_response组织了响应的数据块，组织好数据后写入m_writeBuf中。

   ```c++
   int count = conn->m_readBuf->socketRead(socket);
   bool flag = conn->m_request->parseHttpRequest(conn->m_readBuf, conn->m_response, conn->m_writeBuf, socket);
   ```

8. 接下来发送数据。对于发送数据，有两种方式。第一种给通信的描述符追加一个写事件，如果写事件触发，那么写事件对应的回调函数processRead就被调用。此回调函数中有发送数据的动作。第二种方式是一边解析数据一边发送数据。建议第二种，占用内存小。

9. 当服务器与客户端连接断开会调用destroy。当服务器把响应数据发给客户端后，就会主动断开连接。当断开连接时，服务器会向反应堆模型的任务队列里添加删除节点的任务。

   ```c++
   conn->m_evLoop->addTask(conn->m_channel, ElemType::DELETE);
   ```

10. 当调用addTask向反应堆模型EventLoop添加任务节点之后，任务会放到当前对象的任务队列中。节点添加成功后会处理任务队列。

    ```c++
    m_taskQ.push(node);
    if (m_threadID == std::this_thread::get_id())
    {
        // 当前子线程(基于子线程的角度分析)
        processTaskQ();
    }
    ```

11. 处理任务队列时，如果队列不为空，就从里面取出头节点，判断节点的type，根据type分别调用add，remove，modify函数。

12. 如果是add，通过当前eventLoop对象里的dispatcher指针调用子类里的成员函数。核心操作是通过父类指针调用子类对象里的add方法。子类对象包括selectDispatcher，pollDispatcher，epollDispatcher内部的add方法。remove和modify同理。这是在EventLoop的构造函数中指定的，不同的dispatcher有不同的操作，但是接口相同。

13. EventLoop类实例启动后，会调用run函数，run函数通过while循环来检测dispatcher的待检测集合上有没有文件描述符被激活了。

    ```c++
    while (!m_isQuit)
    {
        m_dispatcher->dispatch(2);    // 超时时长 2s
        processTaskQ();
    }
    ```

14. 反应堆实例的eventActive有两个参数：触发事件的文件描述符和触发的事件。通过fd取出对应的channel，里面有读写事件对应的回调函数。

    ```c++
    if (event & static_cast<int>(FDEvent::ReadEvent) && channel->readCallback)
    {
        channel->readCallback(const_cast<void*>(channel->getArg()));
    }
    if (event & static_cast<int>(FDEvent::WriteEvent) && channel->writeCallback)
    {
        channel->writeCallback(const_cast<void*>(channel->getArg()));
    }
    ```

15. 关于关闭文件描述符对应的回调函数，实在poll，epoll，select对应的dispatcher中的remove方法中调用的。getArg得到的是TcpConnection的this实例。

    ```c++
    m_channel->destroyCallback(const_cast<void*>(m_channel->getArg()));
    ```

16. 
