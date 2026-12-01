---
title: "linux磁盘操作命令"
date: 2024-04-10
tags: ["linux", "运维"]
---

1. 查看所有磁盘

```bash
lsblk
```


2. 删除某块磁盘上的所有分区，并重新创建GPT分区表：

```shell
sudo parted /dev/sdf mklabel gpt
```

使用fdisk分区:

> fdisk /dev/sdf


* 创建新分区：

输入 n 并按下回车键，选择创建一个新分区。

* 选择分区类型：

输入 p 并按下回车键，选择主分区。

* 指定分区编号：

直接按下回车键，选择默认的分区编号。

* 指定分区起始扇区：

直接按下回车键，选择默认的起始扇区。

* 指定分区大小：

直接按下回车键，选择使用整个可用空间。

* 保存分区表：

输入 w 并按下回车键，保存分区表并退出 fdisk。

3. 格式化分区

```shell
mkfs.ext4 /dev/sdf1
```

4. 挂载分区

```shell
mount /dev/sdf1 /mnt/ssd256
```
