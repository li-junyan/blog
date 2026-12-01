---
title: "开机自启动方法" 
date: 2024-01-27
tags: ["运维"]
---

# Centos7

**注意：下面的方法需要root权限**

1. 在/etc/rc.d/rc.local文件末尾添加执行命令

```plain-text
#!/bin/bash
# THIS FILE IS ADDED FOR COMPATIBILITY PURPOSES
#
# It is highly advisable to create own systemd services or udev rules
# to run scripts during boot instead of using this file.
#
# In contrast to previous versions due to parallel execution during boot
# this script will NOT be run after all other services.
#
# Please note that you must run 'chmod +x /etc/rc.d/rc.local' to ensure
# that this script will be executed during boot.

touch /var/lock/subsys/local
/root/startup.sh
```

2. 设置/etc/rc.d/rc.local文件的权限

> chmod 777 /etc/rc.d/rc.local

3. 注意执行的命令脚本也需要777权限，比如：

> chmod 777 /root/startup.sh