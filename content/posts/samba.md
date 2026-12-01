---
title: "centos安装samba"
date: 2024-09-15
tags: ["samba", "运维"]
---

# 安装

> sudo yum install samba samba-client samba-common

# 配置

1. 创建samba账户必须要有一个对应的系统账户

```bash
useradd lijunyan
passwd lijunyan
```

2. 编辑/etc/samba/smb.conf配置文件，末尾增加如下配置
```bash
[share]
    path = /mnt/share
    browseable = yes
    writable = yes
    valid users = lijunyan
```
3. 创建smb账户和密码

```bash
sudo smbpasswd -a lijunyan
```

4. 确认共享文件夹权限

```bash
sudo chmod -R 775 /mnt/share
sudo chown -R root:lijunyan /mnt/share
```

5. 防火墙

```bash
sudo firewall-cmd --permanent --add-service=samba
sudo firewall-cmd --reload
```

6. 重启 + 开机启动

```bash
sudo systemctl restart smb
sudo systemctl enable smb
```
