---
title: "使用docker安装gitlab"
date: 2024-04-10
tags: ["docker", "gitlab"]
---

1. 拉取GitLab镜像：

  使用以下命令从Docker Hub拉取GitLab镜像：

* 拉取某个版本镜像
```bash
docker pull gitlab/gitlab-ce:16.10.2-ce.0
```

* 拉取最近一次镜像
```bash
docker pull gitlab/gitlab-ce:latest
```

  这将下载GitLab CE镜像到您的本地Docker存储库中。

2. 创建并运行GitLab容器：

  使用以下命令创建并运行GitLab容器：

  ```bash
  docker run -d --publish 80:80 --publish 443:443 --publish 22:22 --name gitlab --restart always --privileged --volume /srv/gitlab/config:/etc/gitlab --volume /srv/gitlab/logs:/var/log/gitlab --volume /srv/gitlab/data:/var/opt/gitlab gitlab/gitlab-ce:latest
  ```

  注意：必须在docker run命令中增加--privileged参数，以提供更多的权限给容器，否则无法创建线程

  这将创建一个名为gitlab的容器，并在后台运行GitLab服务。它会将HTTP端口80、HTTPS端口443和SSH端口22映射到主机上，并将配置、日志和数据卷挂载到主机的/srv/gitlab目录中。

3. 访问GitLab：

  一旦容器启动，您可以通过浏览器访问GitLab。默认情况下，您可以在http://localhost上访问GitLab。首次访问时，您将被要求设置管理员密码等基本配置。

4. 管理员账号密码：

    账号：root

    密码：通过以下方法获取
    ```shell
    sudo docker exec -it <container_id> grep 'Password:' /etc/gitlab/initial_root_password
    ```

5. gitlab备份与恢复
- 第一步：进入容器
- 第二步：备份gitlab数据

  ```shell
  gitlab-rake gitlab:backup:create
  ```

  * 生成的备份文件：上面的命令将在/var/opt/gitlab/backups目录中创建一个备份文件
  * 备份账号文件：/etc/gitlab/gitlab.rb和/etc/gitlab/gitlab-secrets.json
  * 将备份文件拷贝到本地

- 第三步：恢复gitlab数据

  * 先创建一个默认gitlab容器
  * 本地备份文件拷贝到对应容器里的对应位置【此处注意备份文件的权限，确保在执行 gitlab-backup restore 命令时，Docker 容器有足够的权限来读取和解压备份文件。】
  * 执行恢复命令

  ```shell
  gitlab-backup restore BACKUP=1720225793_2024_07_06_16.11.0
  ```
- 第四步：重启容器

  ```shell
  docker restart xxxx
  ```
- 结束
