---
title: "git命令"
date: 2019-09-05
tags: ["git"]
---

# 本地创建项目推送到远程


## 创建本地文件夹


## 初始化Git仓库

```bash
git init
```

## 添加文件到仓库

```bash
git add .
```

## 提交更改

```bash
git commit -m "Initial commit"
```

## 连接远程仓库

```bash
git remote add origin <远程仓库的URL>
```

[eg: git remote add origin http://192.168.1.10:80/root/test.git]

## 更新到远程仓库

```bash
git push -u origin master
```

完成了这些步骤后，你的本地 Git 项目就成功推送到了远程仓库中。


