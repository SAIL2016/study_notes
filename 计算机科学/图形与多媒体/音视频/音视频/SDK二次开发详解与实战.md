



# 1.亲手编译 FFmpeg4.3 并搭建开发环境
## FFmpeg 到底是什么
### 简介
### FFmpeg 是什么
### FFmpeg 的组成
### FFmpeg 主要功能
### FFmpeg 八大库
## Win10 下搭建 FFmpeg4.3 的开发环境及初体验
### 下载
### 安装
## 搭建环境 Qt+FFmpeg
## Ubuntu 编译 FFmpeg
### 第一， apt 安装 ffmpeg， 简单明了
### 第二， 源码安装 ffmpeg， 深入了解
## Win10 下亲手编译 FFmpeg
### 系统环境： 
### 1、 MSYS2
### 2、 YASM
### 3、 ffmpeg 源码：
### 4、 更新 msys64， 并改用国内镜像
### 5、 下载 x264， 并编译
### 6、 编译 ffmpeg
# 2.把控 FFmpeg 骨架： “八大金刚” 核心开发库

1、 libavformat：
2、 libavcodec：
3、 libavutil：
4、 libswscale：
5、 libpostproc：
6、 libavdevice：
7、 libswresmaple：
8、 libavfilter：  

## avutil

包含一些公共的工具函数；  

## avformat

用于各种音视频封装格式的生成和解析， 包括获取解码所需信息以生成解码上下文结构和读取音视频帧等功能， 包含 demuxers 和 muxer 库；  

## avcodec

用于各种类型声音/图像编解码；  

## avfilter

过滤器（Filter）
在多媒体处理中， filter 的意思是被编码到输出文件之前用来修改输入文件内容的一个软件工具。  

## avdevice

FFmpeg 中有一个和多媒体设备交互的类库： Libavdevice。

使用这个库可以读取电脑（或者其他设备上） 的多媒体设备的数据， 或者输出数据到指定的多媒体设备上。  

## postproc

用于后期效果处理；  

## swresample

libswresample 库功能主要包括高度优化的音频重采样、 rematrixing 和样本格式转换操作。  

## swscale

用于视频场景比例缩放、 色彩映射转换；  

# 3.夯实 FFmpeg 基础： 重要数据结构与 API
## 简介

FFMPEG 中结构体很多。  

![image-20240406202149702](assets/image-20240406202149702.png)

最关键的结构体可以分成以下几类：

**a) 解协议（http,rtsp,rtmp,mms,hls,file,tcp,udp,......）**

AVIOContext， URLContext， URLProtocol 主要存储视音频使用的协议的类型以及状态。URLProtocol 存储输入视音频使用的封装格式。 每种协议都对应一个 URLProtocol 结构。 （注意： FFMPEG 中文件也被当做一种协议“file” ）

**b)解封装（flv,avi,rmvb,mp4）**  

AVFormatContext 主要存储视音频封装格式中包含的信息； AVInputFormat 存储输入视音频使用的封装格式。 每种视音频封装格式都对应一个 AVInputFormat 结构。

**c)解码（h264,mpeg2,aac,mp3）**

每个 AVStream 存储一个视频/音频流的相关数据；

每个AVStream对应一个AVCodecContext， 存储该视频/音频流使用解码方式的相关数据；

每个 AVCodecContext 中对应一个 AVCodec， 包含该视频/音频对应的解码器。

每种解码器都对应一个 AVCodec 结构。

**d) 存数据**

视频的话， 每个结构一般是存一帧； 音频可能有好几帧
解码前数据： AVPacket
解码后数据： AVFrame  

## FFmpeg2.x 解码流程

![image-20240406215524631](assets/image-20240406215524631.png)

## FFmpeg4.x 解码流程图
## 描述与分析
# 4.精通 FFmpeg 流程： 击鼓传花之责任链模式
## FFmpeg 主要框架  

## FFmpeg 解码流程
### FFmpeg2.x 解码流程
### FFmpeg4.x 解码流程图
## 文件处理基本流程（转码流程）
# 5.Libavutil 详解： 理论与实战
## 简介
## AVLog
## AVDictionary
## AVParseUtil
# 协议层： 理论与实战
## 协议操作： 三大数据结构
## 初始化 AVIOContext 函数调用关系
## avio 实战： 打开本地文件或网络直播流
## avio 实战： 自定义 AVIO
## avio 实战： 自定义数据来源
# 封装层： 理论与实战
## 封装格式简介
## API 介绍
## 解封装
## 转封装
# 编解码层： 理论与实战
## FFmpeg 解码流程
## FFmpeg 转码流程
## 编解码 API 详解
## 编码案例实战
## 解码案例实战
# 过滤器： 理论与实战
## 过滤器（Filter）
## DirectShow
## 案例实战
# 画龙点睛： 捋起袖子亲手操练直播项目
## 直播模型与架构图
## 实现思路与步骤
## 亲手用 FFmpeg 来直播推流  