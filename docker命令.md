# **docker 常用命令**

## **一、Docker环境信息与系统命令**

### **1.1 版本与环境校验**

查看Docker版本，确认环境是否正常：

**docker --version**

执行后将输出当前安装的Docker版本，2026年最新稳定版输出示例如下：

Docker version 27.0.3, build 7d4bcd9



查看Docker客户端与服务端的详细版本信息，包括API版本、Go版本、操作系统架构等：

docker version



查看Docker系统完整信息，包括容器数量、镜像数量、存储驱动、内核版本、CPU/内存总量等核心信息，是环境排查的核心命令：

**docker system info**



### **1.2 磁盘使用与系统清理**

查看Docker整体磁盘使用情况，包括镜像、容器、数据卷、构建缓存的占用空间：

docker system df



查看详细的磁盘使用明细，精准定位空间占用来源：

docker system df -v



\# 清理命令（从安全到危险排列）

docker container prune        # 删除所有停止的容器

docker image prune            # 删除悬空镜像

docker volume prune           # 删除未使用的数据卷

docker network prune          # 删除未使用的网络



\# 一键清理所有！（慎用）

docker system prune           # 清理停止容器+悬空镜像+未用网络

docker system prune -a        # 额外清理未使用的镜像 ⚠️ 很危险

docker system prune -a --volumes  # 连数据卷也清了 ☠️ 极度危险



## 二、镜像生命周期全流程核心命令

### 2.1镜像拉取

从远程镜像仓库拉取镜像到本地，默认从Docker Hub官方仓库拉取，也可指定私有仓库地址。语法：docker pull \[OPTIONS] NAME\[:TAG|@DIGEST]核心常用参数：

• -a, --all-tags：拉取指定仓库下所有标签的镜像

• --platform：指定镜像的操作系统与架构，适配多环境部署，如linux/amd64、linux/arm64

• -q, --quiet：静默拉取，仅输出镜像ID

拉取官方nginx最新稳定版alpine精简镜像（生产环境优先选择alpine镜像，体积小、攻击面低）：

docker pull nginx:alpine

拉取指定版本、指定架构的镜像，确保环境一致性：

docker pull --platform linux/amd64 nginx:1.27.0-alpine



### 2.2 镜像构建

基于Dockerfile构建自定义镜像，本文采用Docker官方新一代构建工具Buildx（v27.0.3默认集成），替代旧版docker build命令，支持多平台构建、高级缓存、并行构建等企业级特性。语法：docker buildx build \[OPTIONS] PATH | URL | -核心常用参数：

• -t, --tag：为构建的镜像设置标签，格式为镜像名:版本号，可多次设置多个标签

• -f, --file：指定Dockerfile文件路径，默认使用当前目录下的Dockerfile

• --platform：指定构建的目标平台，支持同时构建多平台镜像，如linux/amd64,linux/arm64

• --load：构建完成后将镜像加载到本地Docker镜像库，多平台构建时需指定

• --push：构建完成后直接将镜像推送到远程仓库

• --no-cache：不使用构建缓存，强制重新构建镜像的每一层，确保依赖更新

• --build-arg：设置构建时的环境变量，可在Dockerfile中通过ARG指令引用

基础构建，为镜像打标签，Dockerfile位于当前目录：

docker buildx build -t my-app:1.0.0 .



### 2.3 镜像查看与管理

查看本地所有镜像列表：

**docker images**



为本地镜像重新打标签，用于推送到不同仓库或修改版本号：

**docker tag my-app:1.0.0 registry.example.com/my-app:1.0.0**



2\.4 镜像导出、导入与删除

将本地镜像导出为tar压缩包，保留完整的分层、历史和元数据，用于镜像备份、离线分发：

**docker save -o nginx-1.27.0-alpine.tar nginx:1.27.0-alpine**



从tar包中导入镜像，恢复镜像的完整信息，可直接用于启动容器：

**docker load -i nginx-1.27.0-alpine.tar**



删除本地指定镜像，-f参数强制删除，即使镜像被容器引用（仅删除标签，镜像底层层保留）：

**docker rmi nginx:1.27.0-alpine**





## **三、容器生命周期全流程核心命令**



### \# 基础运行

docker run nginx                        # 前台运行（Ctrl+C 停止）

docker run -d nginx                     # 后台运行（detach 模式）

docker run -d --name my-nginx nginx     # 指定容器名



### \# 端口映射

docker run -d -p 8080:80 nginx          # 宿主机8080 -> 容器80

docker run -d -p 127.0.0.1:8080:80 nginx  # 只绑定本地

docker run -d -P nginx                  # 随机映射所有暴露端口



\# 环境变量

docker run -d -e MYSQL\_ROOT\_PASSWORD=123456 mysql

docker run -d --env-file .env myapp    # 从文件读取环境变量



\# 数据卷挂载

docker run -d -v /host/path:/container/path nginx  # 挂载目录

docker run -d -v myvolume:/data nginx               # 使用命名卷



\# 资源限制

docker run -d --memory=512m --cpus=1 nginx   # 限制内存和CPU



\# 交互模式

docker run -it ubuntu:22.04 /bin/bash    # 进入交互式终端

docker run --rm ubuntu:22.04 echo hello  # 运行后自动删除容器



\# 网络设置

docker run -d --network mynetwork nginx  # 使用指定网络

docker run -d --network host nginx       # 使用宿主机网络



### 查看容器



docker ps                    # 查看运行中的容器

docker ps -a                 # 查看所有容器（包括已停止）



### 容器启动、停止与重启

docker start my-nginx        # 启动已停止的容器

docker stop my-nginx         # 优雅停止（发送 SIGTERM）

docker stop -t 30 my-nginx   # 等待30秒后强制停止

docker kill my-nginx         # 强制停止（发送 SIGKILL）

docker restart my-nginx      # 重启容器

docker pause my-nginx        # 暂停容器

docker unpause my-nginx      # 恢复暂停的容器



### 删除容器

docker rm my-nginx           # 删除已停止的容器

docker rm -f my-nginx        # 强制删除（包括运行中的）

docker rm $(docker ps -aq)   # 删除所有停止的容器

docker container prune       # 清理所有停止的容器



### 进入容器

docker exec -it my-nginx /bin/bash   # 进入运行中容器的 bash

docker exec -it my-nginx sh          # 进入 sh（alpine 等轻量镜像用这个）

docker exec my-nginx ls /etc/nginx   # 在容器内执行命令

docker attach my-nginx               # 附着到容器前台（不推荐）



查看容器信息

docker logs my-nginx              # 查看日志

docker logs -f my-nginx           # 实时跟踪日志（tail -f 效果）

docker logs --tail 100 my-nginx   # 只看最后100行

docker logs --since 1h my-nginx   # 查看最近1小时的日志



docker inspect my-nginx           # 查看容器详细信息（JSON）

docker port my-nginx              # 查看端口映射



### 容器文件复制

docker cp my-nginx:/etc/nginx/nginx.conf ./nginx.conf  # 容器 -> 宿主机

docker cp ./nginx.conf my-nginx:/etc/nginx/nginx.conf  # 宿主机 -> 容器



## **四、Docker Compose核心命令（V2最新稳定版）**

**# 启动服务**

**docker compose up              # 前台启动所有服务**

**docker compose up -d           # 后台启动所有服务**

**docker compose up -d nginx     # 只启动指定服务**

**docker compose up --build      # 重新构建后启动**



**# 停止服务**

**docker compose down            # 停止并删除容器、网络**

**docker compose down -v         # 同时删除数据卷 ⚠️**

**docker compose stop            # 只停止，不删除容器**



**# 查看状态**

**docker compose ps              # 查看服务状态**

**docker compose logs            # 查看所有服务日志**

**docker compose logs -f nginx   # 实时跟踪指定服务日志**



