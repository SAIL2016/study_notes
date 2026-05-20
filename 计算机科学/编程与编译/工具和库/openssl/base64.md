

# 1. base64

## 1.1 概念

> Base64**是一种基于64个可打印字符**来<font color="red">表示二进制数据</font>的表示方法。在Base64中的可打印字符包括[字母](https://zh.wikipedia.org/wiki/%E6%8B%89%E4%B8%81%E5%AD%97%E6%AF%8D)`A-Z`、`a-z`、[数字](https://zh.wikipedia.org/wiki/%E6%95%B0%E5%AD%97)`0-9`，这样共有62个字符，加上**+**和**/**, 共64个字符.
>
> - base64中的字符
>
>   - 0-9
>   - a-z
>   - A-Z
>   - `+`  和 `/`
>
> - base64是可逆的
>
>   - 原始数据转换为base64
>   - base64还原为原始数据
>
> - 作用
>
>   - 对二进制数据进行描述
>   - 普通的文本数据也是可以通过base64进行编解码的
>
> - 思考问题?
>
>   - base64能不能用于数据的加密?
>
>     - 不行, 安全级别太低, 不能保护数据
>
>     

![](assets/1.png)

## 1.2 应用场景

> 在计算机中任何数据都是按ascii码存储的，而ascii码的128～255之间的值是不可见字符。 而在网络上交换数据时，比如说从A地传到B地，往往要经过多个路由设备，由于不同的设备对字符的处理方式有一些不同，这样那些不可见字符就有可能被处理错误，这是不利于传输的。所以就先把数据先做一个Base64编码，统统变成可见字符，这样出错的可能性就大降低了。 

- base64 应用

  > - http 通信的时候, 请求行中不允许出现特殊字符串
  >   - http请求消息中, 请求行第二部分, 不允许出现中文和特殊字符的
  > - 邮件收发的时候 -> 发送附件
  >   - 发送的时候: 对附件进行base64编码
  >   - 接收数据: 对附件进行base64解码
  > - 数据库的二进制数据存储 -> BLOB(这种格式对应的都是二进制数据)
  >   - 存储的时候使用base64编码
  >   - 读出之后使用base64解码
  > - 数据库中有中文时候
  >   - 原因:
  >     - 数据库不支持中文(修改数据的编码)
  >     - 数据库支持中文, 但是代码中使用的数据库接口函数不支持中文
  >   - 如果出现了乱码, 考虑使用base64对中文进行编解码
  
- base64 算法

  > - 把3个8位字节（3\*8=24）转化为4个6位的字节（4*6=24）
  >   - 对原始数据进行分组, 每3字节为一组, 将这个3个字节变成4字节
  >     - 1个字节(byte) == 8位(bit)
  >     - 3个字节 == 24bit
  >   - 多出的1字节需要填充, 但是不是直接填充的
  >     - 将24bit平均分成4分, 每一份有6个标志位
  >       - 每一份要凑一个完整的字节缺 `2bit`
  >       - 在**头部**进行填充, 填充2bit, 每个bit位的值为0   ==> 得到了一个完整的字节
  > - 在分组的过程中, 最后一组有可能不够三个字节, 需要填充, 填充的字节值为0, 为了能在解码的时候将填充的字节0去掉, 需要将其标记出来, 我们使用=来表示填充的字节0
  >   - 填充1个字节
  >     - 在base64编码的字符串尾部就有1个=
  >   - 填充2个字节
  >     - 在base64编码的字符串尾部就有2个=

  ```c
  MIGJAoGBAL3XBoEsDbO/FrwjkjyZYvGQhkc6GjcKE1BqmOEMSCq+lvsF4MGUt5i+
  YDkbV8VGKoVE1KRdVYm88Xl7ilZcvD87DoKJPWnvegI8Ea9dTdgldgzCjFZtlc5q
  M07mFQUpwN32g3yk/WdeH6dXFIQ7mBARpuiBQK53qs1TXlT1l5jdAgMG+FM= 
  /*
    	1. 编码之后字符串长度变化?
    		- 变长了, 每三个字节会多出一个字节长度
    	2. base64尾部的 = 的由来? base64对应的64个字符中是没有 = 的
    		- 最后一组数据不够3字节, 需要使用0填充, = 代表的就是填充的0
    */
  ```

  ![](base64/2.png)
  
  ![](base64/1527764667795.png)

  ```c++
  // Qt中的base64编码和解码
  // QByteArray
  // base64编码
  QByteArray QByteArray::toBase64() const;
  // base64解码
  [static] QByteArray QByteArray::fromBase64(const QByteArray &base64);
  ```

  

# 2. openssl 中base64的使用

OpenSSL中文手册之BIO库详解: 	<https://blog.csdn.net/liao20081228/article/details/77193729>

> openssl中进行base64的编解码需要使用openssl中的BIO
>
>  - BIO可以对文件操作和内存等操作进行封装
>  - BIO链
>     - 将多个BIO对象进行串联, 类似于链表
>     - 如果将数据给到第一个节点, 数据会向下流动直到最后一个节点结束
>        - 对数据进行写操作
>     - 如果将数据给到最后一个节点, 数据就会从后往前流动, 直到第一个节点结束
>        - 进行了读操作

- BIO 相关函数

  - 创建BIO对象
  
    ```c
    // 封装了base64编码方法的BIO,写的时候进行编码，读的时候解码
    BIO_METHOD* BIO_f_base64();
    // 封装了内存操作的BIO接口，包括了对内存的读写操作
    BIO_METHOD* BIO_s_mem();
    // 封装了标准的文件接口的BIO，包括标准的输入输出设备如stdin等
    BIO_METHOD* BIO_s_file()
    // 创建BIO对象
    BIO *BIO_new(const BIO_METHOD *type);
    
    
    // 创建一个磁盘文件操作的BIO对象
    BIO* BIO_new_file(const char* filename, const char* mode);
    // 创建一个内存型的BIO对象
    BIO *BIO_new_mem_buf(void *buf, int len);
               ||
    BIO *BIO_new(BIO_s_mem());       
    ```
    
  - BIO对象读写
  
    ```c
    // 从BIO接口中读出len字节的数据到buf中。
    // 成功就返回真正读出的数据的长度，失败返回0或－1。
    int BIO_read(BIO *b, void *buf, int len);
    	- b: 
    		- 如果是基于内存的bio == 读内存
            - 如果是磁盘文件的bio == 读磁盘文件
            - 如果是基于base64的bio == 对数据进行base64解码      
    	- buf: 存储数据的缓冲区地址,传出参数
    	- len: buf的最大容量
    // 往BIO中写入长度为len的数据。
    // 成功返回真正写入的数据的长度，失败返回0或－1。
    int BIO_write(BIO *b, const void *buf, int len);
    	- b: 
    		- 如果是基于内存的bio == 写内存
            - 如果是磁盘文件的bio == 写磁盘文件
            - 如果是基于base64的bio == 对数据进行base64编码 
    	- buf: 要写入的数据, 写入到b对应的设备(内存/磁盘文件)中
    	- len: 要写入的数据的长度
    // 将BIO内部缓冲区的数据都写出去, 成功: 1, 失败: 0或-1
    int BIO_flush(BIO *b);
    	- 在使用BIO_write()进行写操作的时候, 数据有时候在openssl提供的缓存中
    	- 将openssl提供的缓存中的数据刷到设备(内存/磁盘文件)中
    ```
  
  - BIO链
  
    > bio链就相当于一个生成流水线, 假设是生产香肠的流水线
    >
    > - 杀猪
    > - 绞肉
    > - 做火腿肠
    > - 打包装
    >
    > bio链处理数据:
    >
    > - 接收一个输入, 在内部会经过多次处理数据处理, 最终得到一个结果
    > - 可以将多个BIO对象串联成一个链表, 数据在各个节点上流动, 每经过一个节点数据被处理一次
    ```c
    // 把参数中名为append的BIO附加到名为b的BIO上，并返回b
    // 连接两个bio对象到链表中
    // 在链表中的关系: b->append
    BIO* BIO_push(BIO *b, BIO *append);
    	参数:
    		- b: 要插入到链表中的头结点
    		- append: 头结点的后继
       返回值: BIO链的前驱节点
    // 把名为b的BIO从一个BIO链中移除并返回下一个BIO，如果没有下一个BIO，那么就返回NULL。
    BIO* BIO_pop(BIO *b);
    返回值: 参数的b的后继
    ```
  
  - 内存类型BIO操作
  
    ```c
    typedef struct buf_mem_st BUF_MEM;
    struct buf_mem_st {
        size_t length;              /* 内存中存储的数据的长度 */
        char *data;					// 指向存储数据的内存的地址
        size_t max;                 /* size of buffer */
        unsigned long flags;
    };
    // 该函数也是一个宏定义函数，它将b底层的BUF_MEM结构放在指针pp中。
    BUF_MEM* ptr;
    // 传参头部节点，取尾部节点的数据，会把地址给到外部pp，不会申请新内存。不需要释放内存
    // 在外部声明一个BUF_MEM类型的指针，将指针的地址传递给内部，在内部对指针重新进行赋值
    long BIO_get_mem_ptr(BIO *b, BUF_MEM **pp); 
    // 释放整个bio链
    void BIO_free_all(BIO *a);
    ```
  
  
  
- BIO链使用

  > 我们举几个简单的例子说明BIO_push和BIO_pop的作用，假设md1、md2是digest类型的BIO，b64是Base64类型的BIO，而f是file类型的BIO，那么如果执行操作:
  >
  > - 先进行md1计算, 得到的结果进行md2的计算, 结果进行base64编码, 得到的结果写入到磁盘文件中

  ```c
  // 伪代码
  // 创建不同的bio对象
  BIO* md1 = bio_new();	// md计算
  BIO* md2 = bio_new();	// md计算
  BIO* bs64 = bio_new();	// base64的编码
  BIO* file = bio_new();	// 写文件
  // 处理顺序: md1->md2->base64->file
  // 数据首先进行md1计算, 然后进行md2计算, 然后进行base64编码, 最后将编码之后的数据写入到磁盘中
  // 将这四个对象进行串联 -> 得到一个bio链
  BIO_push(md1, md2);
  BIO_push(md2, bs64);
  BIO_push(bs64, file);
  // 得到了bio链 md1->md2->bs64->file
  // 将数据写入到bio链中
  char * pt = "hello,world";
  // 将数据传递给第一个bio对象 ==> 头结点
  // 头结点处理之后, 会自动传递给后继节点
  BIO_write(md1, pt, strlen(pt));
  // 释放bio链
  BIO_free_all(md1);
  ```

  > 那么就会形成md1-md2-b64-f的BIO链，大家可以看到，在构造完一个BIO后，头一个BIO就代表了整个BIO链，**这根链表的概念几乎是一样的**。 
  >
  > 这时候，任何写往md1的数据都会经过md1,md2的摘要（或说hash运算)，然后经过base64编码，最后写入文件f。可以看到，构造一条好的BIO链后，操作是非常方便的，你不用再关心具体的事情了，整个BIO链会自动将数据进行指定操作的系列处理。 
  >
  > 需要注意的是，如果是读操作，那么数据会从相反的方向传递和处理，对于上面的BIO链，数据会从f文件读出，然后经过base64解码，然后经过md1,md2编码，最后读出。
  >
  > 不过不管是读还是写，操作BIO链的时候，传参都是传的头部节点

  ![bio链](assets/20170815180254544.png)

  > 对BIO链的读写操作, 数据的流动方向:
  >
  > - 写数据:
  >   - 数据从第一个节点(头结点), 依次流向其后继节点
  > - 读数据:
  >   - 数据从最后一个节点(尾节点), 依次流向其前驱节点

  ```c
  // 需求: 对内存的数据字符串进行base64的编解码
  // 需要的BIO对象有几个?
  	1. 需要base64的BIO对象
      2. 需要存储数据的BIO对象 -> 内存的BIO
  // 编码:
          base64BIO -> 内存的BIO
          写操作: 数据从前向后流动
          
  // 解码:
          base64BIO -> 内存的BIO
          读操作: 数据从后往前流动
  ```

  

- 数据进行base64编码的过程

  ```c++
  // 数据要进程base64编码-> 得到了新的字符串, 需要存到内存中(需要一个内存类型的BIO对象)
  // 创建base64对象
  BIO* b64 = BIO_new(BIO_f_base64());
  // 创建内存对象
  BIO* mem = BIO_new(BIO_s_mem());
  // 组织BIO链  b64->mem
  BIO_push(b64, mem);
  // 往bio链中添加数据 -> 编码
  BIO_write(b64, data, strlen(data));
  // 强制刷新数据-> 数据在内存BIO中
  BIO_flush(b64);
  // 需要将BIO内存对象中的数据取出
  BUF_MEM* ptr;
  // 这个地方传递bio链的头结点就可以了, 通过链结构可以自动找到内存类型的bio对象
  BIO_get_mem_ptr(b64, &ptr);
  string str(ptr->data, ptr->length);
  // 释放整个bio链
  BIO_free_all(b64);
  ```
  
  
  
- 数据进行base64解码的过程

  ```c++
  // 创建base64对象
  BIO* b64 = BIO_new(BIO_f_base64());
  // 创建内存对象
  BIO* mem = BIO_new(BIO_s_mem());
  // 组织BIO链 b64->mem, 读数据, 数据流动的方向尾节点 -> 头结点
  BIO_push(b64, mem);
  // 给尾节点初始化数据
  BIO_write(mem, data, strlen(data));
  // 解码, buf中存储了b64节点解码之后的数据
  BIO_read(b64, buf, sizeof(buf));
  string str(buf);
  // 释放整个bio链
  BIO_free_all(b64);
  ```
