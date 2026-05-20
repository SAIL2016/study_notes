# FFmpeg解码的函数  

## FFmpeg解码的流程图如下所示  

![image-20240227134343586](assets/image-20240227134343586.png)

## FFmpeg解码函数简介  

- av_register_all()：注册所有组件（已弃用）。
- avformat_open_input()：打开输入视频文件。
- avformat_find_stream_info()：获取视频文件信息。
- avcodec_find_decoder()：查找解码器。
- avcodec_open2()：打开解码器。
- av_read_frame()：从输入文件读取一帧压缩数据。
- avcodec_decode_video2()：解码一帧压缩数据。
- avcodec_close()：关闭解码器。
- avformat_close_input()：关闭输入视频文件。  

# FFmpeg解码的数据结构  

![image-20240227141420472](assets/image-20240227141420472.png)

解码后的数据为什么要经过sws_scale()函数处理？

解码后YUV格式的视频像素数据保存在AVFrame的data[0]、 data[1]、data[2]中。 但是这些像素值并不是连续存储的， 每行有效像素之后存储 了 一 些 无 效 像 素 。 以 亮 度 Y 数 据 为 例 ， data[0] 中 一 共 包 含 了linesize[0]*height个数据。 但是出于优化等方面的考虑， linesize[0]实际上并不等于宽度width， 而是一个比宽度大一些的值。 因此需要使用sws_scale()进行转换。 转换后去除了无效数据， width和linesize[0]取值相等。  

![image-20240227141905626](assets/image-20240227141905626.png)