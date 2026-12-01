---
title: "简单搭建流媒体服务器" 
date: 2023-08-19
tags: ["流媒体"]
---

## 目录
- [安装](#安装)  
- [使用](#使用)
# 安装
## srs工具
git地址：[https://github.com/ossrs/srs](https://github.com/ossrs/srs)  
中文安装使用教程：[https://github.com/ossrs/srs/wiki/v3_CN_Home](https://github.com/ossrs/srs/wiki/v3_CN_Home)

## 拉取
> git clone -b 3.0release https://gitee.com/ossrs/srs.git  
## 编译
> cd srs/trunk  
./configure  
make
## 启动
> ./objs/srs -c conf/srs.conf

这时候流媒体服务器就搭好了

查看SRS的状态
> ./etc/init.d/srs status  

或者看SRS的日志
> tail -f ./objs/srs.log  

默认使用端口：1935、1985、8080


# 使用
## 推流
使用OBS软件  
推流地址：  
+ 服务器：*rtmp://localhost/live*  
+ 串流密钥：*livestream*
## 拉流
拉流地址：*rtmp://localhost/live/livestream*
