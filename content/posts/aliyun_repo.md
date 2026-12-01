---
title: "默认安装源更换到阿里云"
date: 2024-04-11
tags: ["linux", "运维", "centos"]
---


# 备份当前的 yum 源
sudo mv /etc/yum.repos.d/CentOS-Base.repo /etc/yum.repos.d/CentOS-Base.repo.backup

# 下载阿里云的 yum 源文件
sudo curl -o /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-7.repo

# 清除yum缓存
sudo yum clean all

# 生成缓存
sudo yum makecache

# 更新
sudo yum update


