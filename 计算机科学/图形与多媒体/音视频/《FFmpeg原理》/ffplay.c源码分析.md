# ffplay源码分析-起始

作者：罗上文，微信：Loken1，公众号：FFmpeg弦外之音

`FFplay` 是 `FFmpeg` 官方提供的一个播放器的实现，全部的逻辑代码都在 `ffplay.c` 里面，只有不到 4 千行代码，麻雀虽小，五脏俱全。

`FFplay` 播放器支持大部分常见的播放器功能，例如 快进快退，逐帧播放，滤镜。

可以通过以下命令查看 ffplay 播放器支持的所有功能。

```
ffplay --help
```

![1-1](assets/1-1.png)

下面就让我们通过`clion`调试，一起探索 `FFplay` 播放器的实现。

`clion` 调试 `ffplay` 可以阅读《[用Ubuntu18与clion调试FFmpeg](https://ffmpeg.xianwaizhiyin.net/debug-ffmpeg/ubuntu18-clion.html)》一文。

## main入口函数分析—ffplay.c源码分析

在开始讲解之前，分享一些阅读 项目代码的经验。无论学习哪方面的知识，都是需要正反馈才能继续学下去。在学习开源项目的时候，如果不掌握一些比较好的方法，会比较难拿到正反馈，或者要坚持学习很久才能拿到正反馈。

我个人学习开源项目的方法如下：

**1，配置好项目的调试环境。**

调试环境 优先选择 `clion`，`vs2019`，`qt creator`，次要选择 `gdb`，`WinDbg`。

调试器是你攻克开源项目的神兵利器，调试器 会把 所有 数据结构的变换，逻辑流转，完完整整地呈现在你的面前，特别是 一些 集成开发环境，变量，内存，寄存器的观察会更加容易方便。

**2，找到项目的一个最简单的场景去切入分析。**

一个庞大的开源项目，通常会有非常多的逻辑分支，流程流转，也有非常多的场景应用。撒胡椒面 式地阅读代码，会容易迷失在错综复杂的代码逻辑里面，拿到正反馈的时间越来越长。

对于一个庞大的项目，一个比较有效的方法是找到一个简单的场景，一条直线地追踪下去，那些旁路侧枝，不会跑进去的条件，就不要浪费时间去看。

等理解完一个简单的场景之后，再回去看那些有点关联的 旁路侧枝，就会更容易看懂。

本章节 采用 `clion` 来调试 `FFplay` 的代码，推荐阅读[《用Ubuntu18与clion调试FFmpeg》](https://ffmpeg.xianwaizhiyin.net/debug-ffmpeg/ubuntu18-clion.html)

------

本章分析 `FFplay` 播放器，也是采用一个**最简单的场景**切入去分析，也就是简简单单播放一个视频文件，命令如下：

`juren-5s.mp4` 的下载地地址：[GitHub](https://github.com/lokenetwork/FFmpeg-Principle/blob/main/ffplay/juren-5s.mp4)

```
ffplay -i juren-5s.mp4
```

上面的命令中，我没有用其他的命令参数，例如设置窗口大小，硬件加速，滤镜，等等这些参数。因为在此时此刻，这些多余参数，就是**旁路侧枝**。

我们只需先搞懂，`ffplay` 是怎么 从 `mp4` 文件读取数据，又是如何解码，如何播放的。下面正式开始：

------

`ffplay.c` 里面`main()` 入口函数的流程图如下：

![main-1-1](assets/main-1-1.jpg)

代码如下：

![main-1-1-1](assets/main-1-1-1.png)

![main-1-1-2](assets/main-1-1-2.png)

------

上面的流程 分两部分讲，非重点函数 跟 重点函数。

**非重点函数如下：**

**1，**`init_dynload()`，设置动态库加载规则，这是一个安全函数，在 Windows 系统，默认会从当前目录加载 DLL，这容易被攻击。这个函数就是把当前目录的路径从加载规则里面去掉，里面调的是 `SetDllDirectory("")`。

**2，**`show_banner()`，打印 `ffplay` 这个软件的 版权，版本之类的信息。可以删掉他，让控制台更简洁。

------

**重点函数如下：**

**1，**`parse_options()`，解析命令行参数，虽然这是一个重点函数，但是为了力求简单，我会一笔带过。本文只用到 一个 `-i` 参数，所以这个函数在这里的作用就是设置 `input_filename` 全局变量。在 [《parse_options函数分析》](https://ffmpeg.xianwaizhiyin.net/ffplay/parse_options.html)会详细讲解 命令行解析。

**2，**`SDL_CreateWindow()`，创建 SDL 窗口，具体请看 [SDL官方文档](https://wiki.libsdl.org/Tutorials)。

**3，**`stream_open()`，这个函数是**重中之重**，上图中可以看到，可能会有 4 个线程从 `stream_open()` 里面诞生。先来讲一下这 4 个线程的作用。

`read_thread()` ：从 网络或者硬盘里面读取 `AVPacket`，读取到之后放进去 `PacketQueue` 队列。

`audio_thread()` ：从 `PacketQueue audioq` 队列拿 `AVPacket`，然后丢给解码器解码，解码出来 `AVFrame` 之后，再把 `AVFrame` 丢到 `FrameQueue` 队列。

`video_thread()` ：从 `PacketQueue videoq` 队列拿 `AVPacket`，然后丢给解码器解码，解码出来 `AVFrame` 之后，再把 `AVFrame` 丢到 `FrameQueue` 队列。

`subtitle_thread()` ：字幕线程，由于 `ffplay` 的字幕播放有点不完善，不必关注。

上面的 4 个线程 不一定会创建，如果 mp4 文件里面没有音频流，就不会创建 `audio_thread()` 线程，其他的线程 类推。

这 4 个线程之间的关系如下：

![main-1-2](https://ffmpeg.xianwaizhiyin.net/ffplay/main/main-1-2.jpg)

**`read_thread` 是生产者，而 `audio_thread` 跟 `video_thread` 是消费者。**

------

最后一个重点函数是 `event_loop()`，这个函数是一个死循环，主要的任务就是不断 **处理键盘按键事件** 跟 **播放视频帧**。推荐阅读 [《event_loop函数分析》](https://ffmpeg.xianwaizhiyin.net/ffplay/event_loop.html)。

至此，`ffplay.c` 的 `main()` 函数就讲解完毕了，由于 `FFplay` 播放器的函数封装都做得不错，所以 `main` 函数看起来是非常简洁的。主要功能都在各个子函数里面完成。

## stream_open函数分析—ffplay.c源码分析

在讲 **stream_open()** 函数之前，需要先了解 `stream_open()` 里面使用到的一些基本的数据结构。如下：

第一个数据结构是 `struct VideoState` ，`VideoState` 可以说是播放器的**全局管理器**。字段非常多，时钟，队列，解码器，各种状态 都放在 `VideoState` 里面。

但是本文不会把 `VideoState` 的所有字段都讲一遍，只会讲 `stream_open()` 函数用到的字段，如下是精简过的字段，顺序也经过调整，方便阅读。：

```c
typedef struct VideoState {
    int last_video_stream, last_audio_stream, last_subtitle_stream;
    char* filename;
    AVInputFormat* iformat;
    int width, height, xleft, ytop;
    FrameQueue pictq;
    FrameQueue sampq;
    PacketQueue videoq;
    PacketQueue audioq;
    SDL_cond *continue_read_thread;
    SDL_Thread *read_tid;
    Clock audclk;
    Clock vidclk;
    Clock extclk;    
    int audio_clock_serial;
    int audio_volume;
    int muted;
    int av_sync_type;
} VideoState;
```

**1，**`int last_video_stream` 代表最后一个视频流，如果你的音视频文件 里面有多个视频流，`last_video_stream` 就代表最后一个视频流。另外两个 `last_audio_stream`, `last_subtitle_stream` 一样代表最后一个。

**2，**`char* filename` 存储的是打开的 音视频文件名，或者是网络地址url。

**3，**`AVInputFormat* iformat`，容器格式，`ffplay` 默认是根据 `filename` 的后缀来确定容器格式，但是你也可以指定按某种容器格式来解析文件。命令如下：

```
ffplay -i juren-5s.mp4 -f flv
```

通过命令行参数指定的 `-f flv` 就会被存储到 `AVInputFormat* iformat`，当然不是存的字符，有一个根据字符串找到 `AVInputFormat` 的过程。

**4，**`int width, height, xleft, ytop;`，分别代表播放器窗口的 **宽高** 跟 **位置**。位置通过 `xleft` 跟 `ytop` 来定位的。

**5，**`FrameQueue pictq`， `FrameQueue sampq`，视频跟音频的 `AVFrame` 队列。

**6，**`PacketQueue videoq`，`PacketQueue audioq`，视频跟音频的 `AVPacket` 队列。

**7，**`SDL_cond *continue_read_thread`，这是一个 SDL 的**条件变量**，用于线程间通信的。`read_thread()` 线程在以下两种情况会进入休眠 10ms。

**第一种情况**：`PacketQueue` 队列满了，无法再塞数据进去。

**第二种情况**：超过最小缓存size。

如果在 10ms 内，`PacketQueue` 队列全部被消耗完毕，`audio_thread()` 或者 `video_thread()` 线程 没有 `AVPakcet` 能读了，就需要尽快唤醒 `read_thread()` 线程。

还有，如果进行了 `seek` 操作，也需要快速把 `read_thread()` 线程 从休眠中唤醒。

所以 `SDL_cond *continue_read_thread` 条件变量，主要用于 `read_thread` 跟 `audio_thread` ，`video_thread` 线程进行通信的。

**8，**`SDL_Thread *read_tid;`，`read_thread` 的线程ID。

C++14 标准库有**跨平台**的线程库，但是 C语言 是没有跨平台的线程库，所以 `ffplay` 取巧了，使用了 SDL 库的线程跟条件变量，SDL 是跨平台的。

**9，**`Clock audclk;`，音频时钟，记录音频流的目前的**播放时刻** 。

**10，**`Clock vidclk;`，视频时钟，记录视频流的目前的**播放时刻** 。

**11，**`Clock extclk;`，外部时钟，取第一帧 音频 或 视频的 pts 作为 起始时间，然后随着物理时间的消逝增长，所以是物理时间的当前时刻。到底是以音频的第一帧，还是视频的第一帧？取决于 `av_read_frame()` 函数第一次读到的是音频还是视频。

**12，**`int audio_clock_serial;`，这个字段比较独特，只有音频有，视频没有，没有一个 `video_clock_serial` 字段。

`audio_clock_serial` 只是一个用做临时用途的变量，实际上存储的就是 `AVFrame` 的 `serial` 字段。不用特别关注。而视频直接用的 `AVFrame` 的 `serial`。

**13，**`int audio_volume`，播放器的声音大小。

**14，**`int muted`，是否静音，**C语言C99标准是没有 bool 类型的**，都用 `int` 代替。

**15，**`int av_sync_type`，音视频同步方式，有 3 种同步方式，以音频时钟为准，以视频时钟为准，以外部时钟为准。默认方式是以音频时钟为准。

------

上面的数据结构，有一些字段我会说得比较简洁，因为现在只需你对这些字段有个简单的了解，后面文章会具体详细用到这些字段的场景。

由于 `FrameQueue` 跟 `PacketQueue` 这两个数据结构非常重要，所以放一整图片方便理解。

![1-2](assets/1-2.jpg)

`FrameQueue` 里面的 `queue` 是一个数组，16 在代码里是一个宏，那个宏通常等于 16。`PacketQueue` 里面的 `pkt_list` 是一个 `AVFifoBuffer`，推荐阅读[《FifoBuffer函数库详解》](https://ffmpeg.xianwaizhiyin.net/api-ffmpeg/avfifobuffer.html)。

`FrameQueue` 跟 `PakcetQueue` 是通过一个 `pktq` 指针来关联的。这两个队列都有自己的 锁 `mutex` 跟 条件变量 `cond`。操作这两个队列都需要加锁操作的。

------

下面开始分析 `stream_open()` 函数，流程图，代码如下：

![1-3](assets/1-3.jpg)

![1-4](assets/1-4.png)

![1-5](assets/1-5.png)

从上面的图可以看出来， `stream_open()` 函数的内部实现非常的简单。无非就是 初始化 队列，初始化时钟，然后创建一个 `read_thread()` 线程去跑。

其中 `frame_queue_init()` 的内部实现也比较简单，不过有几个重点，如下：

![1-6](assets/1-6.png)

这个 `!!` 操作没有什么特别，实际上就是把大于 1 的数字转成 1。如果 `keep_last` 等于 5，取反两次之后，就会变成 1 了。`keep_last`字段的作用 请看[《FrameQueue队列分析》](https://ffmpeg.xianwaizhiyin.net/ffplay/frame_queue.html)。

------

`packet_queue_init()` 函数里面也有一句代码需要注意。

```
q->abort_request = 1;
```

`abort_request` 字段如果置为 1， `audio_thread()` 跟 `video_thread()` 解码线程就会退出。所以在创建解码线程 之前，`ffplay` 会把 `abort_request` 置为 0 ，如下：

![1-7](assets/1-7.png)

------

至此，`stream_open()` 函数已经讲解完毕，**现在逻辑流程已经流转到新的线程 `read_thread()` 函数里面了**，下面文章继续分析 `read_thread()` 函数的内部原理。