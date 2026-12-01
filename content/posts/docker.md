---
title: "docker与docker-compose使用"
date: 2019-09-05
tags: ["docker", "docker-compose"]
---

# 前言

随着微服务的兴起，容器化部署逐步成为一门新技术的研究方向。有了容器化部署后，人们不再为服务环境迁移而感到烦恼，配置项通过docker配置文件一次搞定，随处部署，这带来了前所未有的便捷服务部署体验。本篇结合工作中使用的使用场景，总结并整理成文档。

# 一、什么是Docker？

Docker简单理解为一个轻量级的虚拟机，但计算机资源占用远比传统虚拟机小，一台计算机可以部署多个Docker容器。使用Docker分为两步，第一步是创建Docker镜像，第二步是创建Docker容器并运行；配置写在`Dockerfile`里面，书写规则可以通过相关文档学习。

# 二、Docker安装

Docker的安装方法会根据不同的操作系统有所不同。以下是在一些主流操作系统上的安装指南链接：

- [Docker for Windows](https://docs.docker.com/docker-for-windows/install/)
- [Docker for macOS](https://docs.docker.com/docker-for-mac/install/)
- [Docker for Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Docker for CentOS](https://docs.docker.com/engine/install/centos/)
- [Docker for Debian](https://docs.docker.com/engine/install/debian/)

设置docker开机启动

```shell
systemctl enable docker
```

# 三、Docker使用

## 3.1 构建镜像

使用Dockerfile构建镜像的命令如下：

```shell
docker build -t <your-image-name> .
```

- `-t`：指定要创建的目标镜像的名称。
- 最后的`.`：表示Dockerfile所在的目录路径。

### 简单Dockerfile样例:

```Dockerfile
FROM centos
RUN yum -y install gcc
```

## 3.2 查看镜像

查看本地所有镜像的命令：

```shell
docker images
```

## 3.3 创建容器

创建并启动容器的命令：

```shell
docker run --name <container-name> -p <host-port>:<container-port> -d <image-name>
```

- `--name`：为你的容器指定一个名称。
- `-p`：映射容器的端口到宿主机的端口。
- `-d`：在后台运行容器。
- `-it`：在创建容器时，同时打开一个伪终端。

## 3.4 显示容器

查看正在运行的容器的命令：

```shell
docker ps
```

## 3.5 进入容器

进入正在运行的容器的命令：

```shell
docker exec -it <container-name> /bin/bash
```

## 3.6 一些容器操作

- 停止容器：`docker stop <container-name>`
- 启动容器：`docker start <container-name>`
- 重启容器：`docker restart <container-name>`
- 删除容器：`docker rm <container-name>`

## 3.7 删除镜像

删除镜像的命令：

```shell
docker rmi <image-name>
```

## 3.8 批量删除容器

批量删除停止的容器的命令：

```shell
docker container prune
```

## 3.9 Docker启动后自动启动容器

设置容器自动启动的命令：

```shell
docker update --restart=always <container-name>
```

# 四、使用Docker-compose

Docker-compose是一个用于定义和运行多容器Docker应用程序的工具。通过一个`docker-compose.yml`文件来配置应用服务。

## 4.1 查看Docker容器

查看所有容器，包括未运行的：

```shell
docker-compose ps
```

## 4.2 创建Docker容器

根据`docker-compose.yml`文件创建服务：

```shell
docker-compose up -d
```

## 4.3 运行某个指定Docker容器

运行`docker-compose.yml`文件中的特定服务：

```shell
docker-compose up -d <service-name>
```

## 4.4 停止某个Docker容器

停止运行中的服务：

```shell
docker-compose stop <service-name>
```

## 4.5 删除某个Docker容器

删除服务相关的容器：

```shell
docker-compose rm <service-name>
```

## 4.6 创建并运行Docker容器【快速】

快速创建并启动所有服务：

```shell
docker-compose up --build -d
```

# 五、其他杂项

- 数据拷贝：`docker cp ./src/. container:/path/to`
- 命令执行：`docker exec container ls /path/to`
	    `docker exec container rm /path/to`
- 容器转镜像：`docker commit container my_image`
- 镜像转文件：`docker save my_image > my_image.tar`
- 文件转镜像：`docker load < my_image.tar`

# 总结

在本文中，我们介绍了Docker的基本概念、安装方法、常用命令以及如何使用Docker-compose来管理多容器应用。Docker的学习曲线可能初看起来有些陡峭，但一旦掌握了基本命令和概念，它将大大简化开发和部署流程。希望本文能帮助你快速入门Docker，并在实际工作中发挥其强大功能。

