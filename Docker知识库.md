# Docker 知识库

CONTAINER ENGINEERING HANDBOOK

Docker

知识库

从容器基础到可维护的工程实践

概念 · 命令 · 构建 · 编排 · 安全 · 排障

适用对象：开发、测试、运维与技术学习者版本：2026.08 · 中文版

一份可搜索、可打印、可直接用于日常工作的 Docker 参考手册

## 阅读指南

本手册既可以顺序阅读，也可以作为故障现场的速查资料。示例默认使用 Linux shell；Windows PowerShell 用户可根据终端语法调整换行符与路径写法。

- 第一次接触 Docker：优先阅读第 01–05 章，再完成第 12 章中的最小实践。
- 已在项目中使用 Docker：重点关注 Compose、存储、网络、安全和排障章节。
- 准备上线：逐项检查第 11 章的生产检查清单，并为数据、日志和回滚建立明确策略。
- 命令记忆模糊：直接跳到第 13 章的命令速查表。

版本说明Docker CLI、Engine、Compose 与镜像仓库会持续演进。本手册刻意避免绑定某个补丁版本；涉及行为差异时，应以当前环境中的 docker version、docker compose version 与官方文档为准。

### 目录

阅读指南 2

目录 … 3

01 核心概念与架构 6

1.1 Docker 解决什么问题 … 6

1.2 四个核心对象 … 6

1.3 容器与虚拟机的差异 … 6

02 安装、信息与第一个容器 8

2.1 环境验证 … 8

2.2 运行一个 Web 服务 … 8

2.3 生命周期操作 … 8

03 镜像管理与分发 10

3.1 镜像引用 … 10

3.2 标签、digest 与可追溯性 … 10

3.3 导入、导出与离线传输 … 10

3.4 清理策略 … 10

04 Dockerfile 与镜像构建 11

4.1 常用指令 … 11

4.2 多阶段构建示例 … 11

4.3 缓存优化顺序 … 11

4.4 ENTRYPOINT 与 CMD … 12

05 容器运行与日常操作 13

5.1 观察与交互 … 13

5.2 环境变量与配置 … 13

5.3 重启策略 … 13

5.4 资源限制 … 13

5.5 停止与删除 … 13

06 Docker Compose 编排 14

6.1 完整示例 … 14

6.2 常用命令 … 14

6.3 depends_on 不等于业务就绪 … 14

6.4 Profiles 与多环境 … 15

07 网络与服务发现 16

7.1 网络驱动 … 16

7.2 用户自定义网络 … 16

7.3 端口发布与监听地址 … 16

7.4 常见误区 … 16

08 数据卷、绑定挂载与备份 17

8.1 三类存储 … 17

8.2 推荐使用 --mount … 17

8.3 数据库备份思路 … 17

8.4 权限与所有权 … 17

09 日志、监控与健康检查 18

9.1 日志策略 … 18

9.2 资源观察 … 18

9.3 健康检查设计 … 18

10 安全与供应链 19

10.1 镜像安全 … 19

10.2 运行时最小权限 … 19

10.3 秘密管理 … 19

10.4 主机与守护进程 … 19

11 生产实践与交付清单 20

11.1 生产就绪检查 … 20

11.2 发布与回滚 … 20

11.3 Docker Compose 的边界 … 20

12 系统化排障 21

12.1 通用排障顺序 … 21

12.2 症状速查 … 21

12.3 进入容器的原则 … 21

12.4 保留现场 … 21

13 命令速查表 23

13.1 容器 … 23

13.2 镜像与构建 … 23

13.3 Compose、网络与存储 … 23

14 术语、学习路线与参考资料 25

14.1 术语表 … 25

14.2 建议练习路线 … 25

14.3 官方参考入口 … 26

## 01 核心概念与架构

先建立正确的心智模型：镜像是模板，容器是运行实例，仓库负责分发，Engine 负责执行。

### 1.1 Docker 解决什么问题

Docker 把应用、运行时和依赖打包为可移植镜像，并以隔离的容器进程运行。它减少“开发环境能跑、上线环境不能跑”的差异，同时让构建、分发、部署和回滚更标准化。

- 一致性：同一个镜像可在开发、CI、测试与生产环境复用。
- 隔离性：容器共享宿主机内核，但拥有独立的进程、网络和文件系统视图。
- 可重复性：Dockerfile 将环境构建过程写成可审查、可复现的代码。
- 高效分发：镜像分层缓存减少重复构建与传输。

![图 1 · Docker 的核心组件与交互关系](附件/Docker知识库/图1.png)

### 1.2 四个核心对象

| 对象 | 定义 | 关键理解 |
| --- | --- | --- |
| Image 镜像 | 不可变的分层文件系统与运行配置 | 模板；可被标记、推送、拉取 |
| Container 容器 | 镜像的运行实例，增加一个可写层 | 进程退出通常意味着容器停止 |
| Registry 仓库 | 存储和分发镜像的服务 | Docker Hub、私有 Registry、云厂商仓库 |
| Volume 数据卷 | 由 Docker 管理的持久化数据区域 | 容器删除后可继续保留 |

### 1.3 容器与虚拟机的差异

| 维度 | 容器 | 虚拟机 |
| --- | --- | --- |
| 隔离边界 | 进程级，共享宿主机内核 | 硬件虚拟化，拥有独立内核 |
| 启动速度 | 通常秒级或更快 | 通常更慢 |
| 资源开销 | 较低，镜像通常更小 | 较高，包含完整操作系统 |
| 适用场景 | 微服务、CI、开发环境、弹性工作负载 | 强隔离、不同内核、传统系统 |

关键边界容器不是轻量虚拟机。它本质上仍是宿主机上的进程，隔离依赖 namespaces、cgroups、capabilities 等内核能力。

## 02 安装、信息与第一个容器

先确认客户端、服务端和 Compose 插件是否可用，再通过一个短生命周期容器验证环境。

### 2.1 环境验证

```
docker version                 # 〔原 PDF 缺字〕
docker info                    # Engine〔原 PDF 缺字〕
docker compose version         # Compose 〔原 PDF 缺字〕
docker run --rm hello-world    # 〔原 PDF 缺字〕
```

### 2.2 运行一个 Web 服务

```
docker run -d \
  --name demo-nginx \
  -p 8080:80 \
  --restart unless-stopped \
  nginx:alpine
docker ps
docker logs demo-nginx
curl http://localhost:8080
docker rm -f demo-nginx
```

| 参数 | 含义 | 注意事项 |
| --- | --- | --- |
| -d | 后台运行 | 调试时可先不加，直接观察前台输出 |
| --name | 指定容器名称 | 同一 Docker 主机上必须唯一 |
| -p 8080:80 | 宿主机 8080 映射到容器 80 | 格式为 host:container |
| --restart | 配置自动重启策略 | 不等于健康检查或高可用 |
| --rm | 退出后自动删除容器 | 适合一次性任务，不适合需要保留状态的容器 |

### 2.3 生命周期操作

![图 2 · 容器常见生命周期状态](附件/Docker知识库/图2.png)

```
docker create --name job alpine:latest echo done
docker start job
docker stop job                  # 〔原 PDF 缺字〕
docker restart job
docker pause job && docker unpause job
docker rm job                    # 〔原 PDF 缺字〕
```

养成清理习惯实验环境会快速积累停止的容器、悬空镜像与构建缓存。先用 docker system df 观察占用，再有选择地清理。

## 03 镜像管理与分发

镜像由内容寻址的只读层构成；标签是便于人类使用的引用，而 digest 才能唯一定位内容。

### 3.1 镜像引用

常见格式为 registry/namespace/repository:tag。省略 Registry 时通常使用 Docker Hub；省略 tag 时默认使用latest，但 latest 并不代表“最新且稳定”。生产部署应使用明确版本，要求可复现时可固定 digest。

```
docker pull nginx:1.27-alpine
docker image ls
docker image inspect nginx:1.27-alpine
docker history nginx:1.27-alpine
docker tag myapp:local registry.example.com/team/myapp:1.4.2
docker push registry.example.com/team/myapp:1.4.2
```

### 3.2 标签、digest 与可追溯性

| 方式 | 示例 | 特点 |
| --- | --- | --- |
| 浮动标签 | myapp:latest | 容易使用，但可能指向变化的内容 |
| 语义版本 | myapp:1.4.2 | 清晰表达发布版本；标签仍可被覆盖 |
| Digest | myapp@sha256:… | 内容不可变，适合严格复现与审计 |

### 3.3 导入、导出与离线传输

```
docker save -o myapp.tar myapp:1.4.2   # 〔原 PDF 缺字〕
docker load -i myapp.tar
docker export -o rootfs.tar container_name # 〔原 PDF 缺字〕
docker import rootfs.tar imported:latest
```

save 与 export 不等价镜像迁移通常使用 save/load；export/import 会丢失镜像历史、层结构和大部分配置。

### 3.4 清理策略

```
docker image prune               # 〔原 PDF 缺字〕
docker image prune -a            # 〔原 PDF 缺字〕
docker builder prune             # 〔原 PDF 缺字〕
docker system df                 # 〔原 PDF 缺字〕
```

不要在不清楚共享主机用途时直接使用全局清理命令。清理前确认镜像是否承担快速回滚、离线启动或 CI 缓存作用。

## 04 Dockerfile 与镜像构建

一个好的 Dockerfile 应当可复现、缓存友好、体积适中，并以非 root 用户运行应用。

### 4.1 常用指令

| 指令 | 作用 | 实践建议 |
| --- | --- | --- |
| FROM | 指定基础镜像 | 使用明确版本；必要时固定 digest |
| WORKDIR | 设置工作目录 | 优于在 RUN 中反复 cd |
| COPY | 复制构建上下文文件 | 先复制依赖清单以提高缓存命中 |
| RUN | 构建阶段执行命令 | 合并相关步骤并清理包管理器缓存 |
| ENV / ARG | 运行时变量 / 构建参数 | 不要用于传递秘密 |
| USER | 切换运行用户 | 生产镜像优先使用非 root 用户 |
| EXPOSE | 记录预期监听端口 | 只是元数据，不会自动发布端口 |
| ENTRYPOINT / CMD | 定义入口和默认参数 | 理解 exec 格式与 shell 格式差异 |
| HEALTHCHECK | 定义容器健康检查 | 检查真实服务能力，控制频率和超时 |

### 4.2 多阶段构建示例

```
# syntax=docker/dockerfile:1
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build
FROM nginx:alpine AS runtime
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
HEALTHCHECK --interval=30s --timeout=3s \
  CMD wget -q -O- http://127.0.0.1/ || exit 1
```

构建阶段保留编译器与开发依赖，运行阶段只包含静态产物和 Web 服务器，因此最终镜像更小、攻击面更低。

### 4.3 缓存优化顺序

- 变化少、下载成本高的步骤放前面；频繁变化的源码复制放后面。
- 使用 .dockerignore 排除 .git、node_modules、日志、构建产物和本地秘密。
- 利用 BuildKit 缓存挂载减少包管理器重复下载。
- 同一 RUN 中安装并清理临时文件，避免垃圾进入早期只读层。

```
docker build -t myapp:dev .
docker build --no-cache -t myapp:clean .
docker build --target build -t myapp:build-stage .
docker build --progress=plain -t myapp:debug .
```

### 4.4 ENTRYPOINT 与 CMD

exec 格式 ["binary", "arg"] 会让应用直接成为 PID 1，更容易正确接收停止信号。shell 格式经由 /bin/sh -c 启动，适合需要 shell 展开的少数场景，但要特别处理信号转发。

PID 1 责任容器主进程需要接收 SIGTERM、正确退出并回收子进程。应用不具备这些能力时，可评估使用 docker run --init。

## 05 容器运行与日常操作

运行参数决定端口、环境、资源、重启行为和权限边界；把关键参数写进 Compose 或部署配置，避免只存在于命令历史中。

### 5.1 观察与交互

```
docker ps -a
docker inspect app
docker logs -f --tail 200 app
docker exec -it app sh
docker top app
docker stats --no-stream
docker cp app:/var/log/app.log ./app.log
```

### 5.2 环境变量与配置

```
docker run --env APP_ENV=production --env-file .env myapp:1.4.2
# 〔原 PDF 缺字〕
docker run --mount type=bind,src=./config,dst=/app/config,readonly myapp:1.4.2
```

### 5.3 重启策略

| 策略 | 行为 | 适合 |
| --- | --- | --- |
| no | 默认，不自动重启 | 一次性任务、手工调试 |
| on-failure[:N] | 非 0 退出时重启，可限制次数 | 可恢复的批处理任务 |
| always | 停止后也会重启，包括守护进程重启后 | 长期服务；手工 stop 后行为需理解 |
| unless-stopped | 类似 always，但手工停止后不随守护进程重启 | 常见单机长期服务 |

### 5.4 资源限制

```
docker run -d --name api \
  --cpus 1.5 \
  --memory 768m \
  --pids-limit 256 \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  myapi:1.4.2
```

资源限制应来自压测和运行数据。内存限制过低会触发 OOM；没有限制则可能让单个容器挤占宿主机资源。

### 5.5 停止与删除

docker stop 先发送停止信号并等待超时，再强制终止。docker kill 默认立即发送 SIGKILL。除非进程失去响应，优先使用 stop，让应用完成连接排空、事务提交和日志刷新。

## 06 Docker Compose 编排

Compose 用一个 YAML 文件定义多容器应用、网络、数据卷、依赖关系与运行参数，是本地开发和单机部署的重要工具。

### 6.1 完整示例

```
services:
  api:
    build: .
    ports:
      - "8080:8080"
    environment:
      DATABASE_URL: postgres://app:${DB_PASSWORD}@db:5432/app
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
    networks: [backend]
  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: app
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks: [backend]
volumes:
  db-data:
networks:
  backend:
```

### 6.2 常用命令

```
docker compose config                 # 〔原 PDF 缺字〕
docker compose up -d --build
docker compose ps
docker compose logs -f api
docker compose exec api sh
docker compose restart api
docker compose down                    # 〔原 PDF 缺字〕
docker compose down -v                 # 〔原 PDF 缺字〕
```

### 6.3 depends_on 不等于业务就绪

Compose 可以根据健康检查控制启动顺序，但应用仍应对依赖短暂不可用负责。数据库可能重启、网络可能抖动，因此API 需要实现带上限的重试、退避和清晰的失败日志。

配置先校验提交或部署前运行 docker compose config。它能发现 YAML 合并、变量替换和字段拼写问题，也能显示 Compose 实际采用的最终配置。

### 6.4 Profiles 与多环境

可用 profiles 控制调试工具、管理后台等可选服务。环境差异优先通过变量或小型 override 文件表达；避免复制出多套逐渐漂移的 Compose 文件。不要把生产密码提交到 .env。

## 07 网络与服务发现

用户自定义 bridge 网络提供基于服务名的 DNS 解析；端口发布用于跨越容器网络边界。

### 7.1 网络驱动

| 驱动 | 用途 | 关键点 |
| --- | --- | --- |
| bridge | 单机容器互联，默认常用 | 推荐创建用户自定义网络以获得服务发现和更清晰隔离 |
| host | 容器直接使用宿主机网络栈 | 隔离更少，端口不再通过 -p 映射；平台支持存在差异 |
| none | 禁用外部网络 | 适合无需网络的一次性计算 |
| overlay | 跨主机容器网络 | 通常与 Swarm 等编排能力配合 |
| macvlan | 让容器像物理网络中的独立设备 | 需要网络侧规划，配置复杂度较高 |

### 7.2 用户自定义网络

```
docker network create app-net
docker run -d --name db --network app-net postgres:17-alpine
docker run --rm --network app-net alpine ping -c 2 db
docker network inspect app-net
docker network disconnect app-net db
```

### 7.3 端口发布与监听地址

```
-p 8080:80                 # 〔原 PDF 缺字〕
-p 127.0.0.1:8080:80       # 〔原 PDF 缺字〕/〔原 PDF 缺字〕
-p 8443:443/tcp            # 〔原 PDF 缺字〕
```

最小暴露面容器间通信直接使用服务名和容器端口，无需把每个服务发布到宿主机。只发布真正需要从外部访问的入口。

### 7.4 常见误区

- 容器内的 localhost 指向该容器自己，不是宿主机，也不是另一个容器。
- EXPOSE 只是镜像元数据；真正发布端口仍需 -p 或 Compose ports。
- 服务名解析依赖同一用户自定义网络；默认 bridge 的体验不同。
- 连接失败时依次检查：应用监听地址、容器端口、网络成员、DNS、发布端口、防火墙。

## 08 数据卷、绑定挂载与备份

容器可写层适合临时数据；需要保留或共享的数据应进入 volume 或明确管理的 bind mount。

### 8.1 三类存储

| 类型 | 生命周期与位置 | 适合场景 |
| --- | --- | --- |
| Container layer | 随容器存在，删除容器即丢失 | 缓存、临时文件、可重建数据 |
| Volume | 由 Docker 管理，独立于容器 | 数据库、持久数据、跨容器共享 |
| Bind mount | 映射宿主机明确路径 | 开发源码、配置文件、需要宿主可见的内容 |
| tmpfs | 仅在内存中，容器停止即消失 | 临时秘密、敏感短期数据、高速临时文件 |

### 8.2 推荐使用 --mount

```
docker volume create db-data
docker run -d --name db \
  --mount type=volume,src=db-data,dst=/var/lib/postgresql/data \
  postgres:17-alpine
docker run --rm \
  --mount type=bind,src=${PWD}/config,dst=/app/config,readonly \
  myapp:1.4.2
```

--mount 语义明确，对路径缺失等错误通常更直接；-v 更短，但在绑定挂载时可能隐式创建目录，容易掩盖路径错误。

### 8.3 数据库备份思路

卷快照并不自动保证数据库一致性。优先使用数据库原生备份工具，或在快照前执行一致性冻结。备份必须定期做恢复演练，否则只是未经验证的文件。

```
# PostgreSQL 〔原 PDF 缺字〕
docker exec db pg_dump -U app -d app -Fc > app.dump
# 〔原 PDF 缺字〕
docker exec -i db pg_restore -U app -d app_test --clean < app.dump
```

### 8.4 权限与所有权

绑定挂载将宿主机权限带入容器。出现 Permission denied 时，先用 docker inspect 确认挂载，再检查容器进程UID/GID 与宿主路径权限，不要直接用 777 掩盖问题。跨平台开发还要考虑换行符、大小写敏感和文件共享性能。

删除卷是数据操作执行 docker compose down -v、docker volume rm 或 prune 前，先确认数据所有者、备份状态和恢复路径。

## 09 日志、监控与健康检查

容器是否在运行只是第一层信号；可运维系统还需要结构化日志、资源指标、健康状态和业务级监控。

### 9.1 日志策略

- 应用日志写入 stdout/stderr，由容器运行时或日志采集器接管。
- 使用结构化 JSON 日志，包含时间、级别、服务、请求 ID 和错误上下文。
- 配置日志轮转或集中采集，避免单个日志文件耗尽宿主磁盘。
- 日志中禁止输出密码、令牌、完整连接串和敏感个人数据。

```
docker logs --since 30m --timestamps api
docker logs -f --tail 100 api
docker inspect --format '{{.HostConfig.LogConfig.Type}}' api
```

### 9.2 资源观察

```
docker stats
docker stats --no-stream --format   'table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.NetIO}}'
docker system df -v
docker events --since 10m
```

### 9.3 健康检查设计

| 检查 | 回答的问题 | 示例 |
| --- | --- | --- |
| 存活 Liveness | 进程是否卡死，需要重启吗？ | 轻量本地端点、事件循环响应 |
| 就绪 Readiness | 现在能接收流量吗？ | 关键依赖、连接池、启动迁移是否完成 |
| 启动 Startup | 慢启动服务是否仍在正常初始化？ | 模型加载、缓存预热、数据迁移 |

Docker 原生 HEALTHCHECK 提供单一健康状态。更复杂的存活/就绪区分通常由编排平台表达。健康检查应有超时、低成本且不产生副作用；不要每几秒执行昂贵全链路查询。

健康不等于可用健康检查只是局部信号。还应监控错误率、延迟、吞吐、队列积压、磁盘空间和依赖可用性，并设置可行动的告警。

## 10 安全与供应链

安全目标是缩小攻击面、减少权限、保护秘密、验证来源并保持可更新性。

### 10.1 镜像安全

- 从可信来源选择最小且维护活跃的基础镜像，固定明确版本。
- 在 CI 中扫描操作系统包和应用依赖漏洞，并定义阻断阈值与例外流程。
- 生成 SBOM，保留镜像 digest、源码提交、构建任务和制品之间的关联。
- 及时重建镜像以吸收安全更新；不要把“镜像不可变”理解为永不升级。
- 对发布镜像进行签名或来源证明，在部署侧验证策略。

### 10.2 运行时最小权限

```
docker run -d --name api \
  --user 10001:10001 \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  --cap-drop ALL \
  --security-opt no-new-privileges:true \
  --pids-limit 256 \
  myapi:1.4.2
```

能力应按应用实际需求逐项添加。不要为了方便使用 --privileged，也不要随意挂载 Docker socket；能够访问 socket 的进程通常等同于拥有宿主机的高权限控制能力。

### 10.3 秘密管理

| 做法 | 风险 | 建议 |
| --- | --- | --- |
| 写入 Dockerfile / ENV | 永久进入镜像层或元数据 | 禁止 |
| 构建参数 ARG | 可能进入历史和构建日志 | 不要传秘密；改用 BuildKit secret mount |
| 提交 .env | 进入版本库并长期扩散 | 加入忽略规则；使用秘密管理系统 |
| 运行时文件注入 | 需管理权限和轮换 | 使用只读、最小可见范围，并支持轮换 |

### 10.4 主机与守护进程

- 限制谁能加入 docker 组或访问远程 Engine API。
- 不要在未认证、未加密的网络接口上暴露 Docker API。
- 及时更新宿主机内核、Docker Engine 和相关插件。
- 对生产主机实施最小服务、网络过滤、审计和时间同步。
- 评估 rootless 模式，但验证端口、存储、网络和性能限制是否满足场景。

高风险操作--privileged、宿主根目录挂载、设备直通、Docker socket 挂载都会显著削弱隔离。每一项都应有明确理由、最小范围和审计记录。

## 11 生产实践与交付清单

Docker 负责打包和运行容器，但高可用、调度、流量治理和自动恢复往往需要更完整的平台能力。

### 11.1 生产就绪检查

| 领域 | 必须回答的问题 |
| --- | --- |
| 镜像 | 是否固定版本/digest？可追溯到源码？已扫描并保留 SBOM？ |
| 进程 | 是否正确处理 SIGTERM？退出码有意义？启动和关闭时间可控？ |
| 权限 | 是否非 root、只读根文件系统、最小 capabilities？ |
| 资源 | CPU、内存、PID、临时磁盘是否有限制？是否来自压测数据？ |
| 健康 | 是否有低成本健康检查？失败后行为明确？应用能处理依赖抖动？ |
| 数据 | 持久数据位置明确？备份可恢复？升级和迁移可回滚？ |
| 日志监控 | 日志会轮转/采集？有核心指标、仪表盘和告警？ |
| 网络 | 只暴露必要端口？TLS 在哪里终止？访问控制和 DNS 策略清楚？ |
| 发布 | 滚动/蓝绿/金丝雀策略明确？有回滚镜像和回滚触发条件？ |

### 11.2 发布与回滚

- 构建一次，多环境提升同一个不可变镜像，不在生产机上临时修改。
- 数据库迁移应向前/向后兼容，避免应用回滚后无法读取新结构。
- 发布前定义观测窗口和失败阈值；发布后核对版本、健康、错误率与延迟。
- 回滚应是经过演练的流程，而不是现场手工拼命令。

### 11.3 Docker Compose 的边界

Compose 很适合开发、集成测试、演示和受控的单机应用。若业务要求跨主机调度、自动扩缩容、服务级滚动更新、复杂策略和强高可用，应评估 Kubernetes、云容器服务或其他编排平台。选择取决于可靠性要求和团队运维能力，而不是技术流行度。

不要把容器当服务器容器应可替换、可重建。手工进入容器安装软件或修改配置会制造不可追溯漂移；修复应进入 Dockerfile、配置仓库和发布流程。

## 12 系统化排障

先定义症状和时间范围，再沿“配置 → 状态 → 日志 → 资源 → 网络 → 存储”逐层收集证据。

### 12.1 通用排障顺序

- 确认期望：应该运行哪个镜像、端口、变量、挂载和网络？
- 检查状态：docker ps -a、inspect 中的 State、ExitCode、OOMKilled、Health。
- 查看日志：容器日志与 Docker daemon 日志，限定时间窗口。
- 检查资源：CPU、内存、PID、磁盘空间和 inode。
- 验证网络：监听地址、DNS、容器网络、端口发布和防火墙。
- 验证存储：挂载源、目标、读写模式、UID/GID、剩余空间。
- 最小化复现：保留证据后用更少参数或干净环境复现。

```
docker ps -a --no-trunc
docker inspect --format   'status={{.State.Status}} exit={{.State.ExitCode}} oom={{.State.
OOMKilled}}' app
docker logs --since 15m --timestamps app
docker stats --no-stream app
docker events --since 15m
docker system df
```

### 12.2 症状速查

| 症状 | 优先检查 | 常见原因 |
| --- | --- | --- |
| 容器立即退出 | ExitCode、日志、Entrypoint/Cmd | 主进程完成、参数错误、文件缺失、权限不足 |
| 不断重启 | RestartCount、日志、健康检查 | 启动失败、依赖不可用、配置错误、OOM |
| 端口无法访问 | 应用监听地址、-p、网络、防火墙 | 只监听 127.0.0.1、端口写反、服务未就绪 |
| 服务名解析失败 | 是否同一自定义网络、名称 | 网络未连接、名称拼错、DNS 配置异常 |
| 写文件失败 | Mounts、只读标记、UID/GID、磁盘 | 权限不匹配、read-only、空间/inode 耗尽 |
| 被 OOM 杀死 | OOMKilled、内存曲线、限制 | 内存泄漏、峰值超限、并发过高 |
| 磁盘暴涨 | system df、日志目录、卷 | 日志未轮转、构建缓存、停止容器与旧镜像堆积 |
| 构建缓存失效 | Dockerfile 顺序、上下文变化 | 过早 COPY 全部源码、时间戳/锁文件变化 |

### 12.3 进入容器的原则

docker exec 适合临时观察，但最小镜像可能没有 shell 或调试工具。可用同网络、同命名空间的临时调试容器收集信息。诊断完成后，将必要的可观测性加入镜像或平台，不要把手工修复当成长期方案。

### 12.4 保留现场

在删除或重建前，记录容器 ID、镜像 digest、inspect 输出、关键日志、事件时间线和宿主资源状态。生产故障中，“先重启再说”可能恢复服务，但也会销毁定位根因所需的证据。

先恢复还是先取证由影响面和恢复目标决定。高影响事件可先执行已验证的恢复动作，但应尽可能并行保留最小证据集，并在事后完成根因分析。

## 13 命令速查表

按对象分类的高频命令。执行删除和 prune 类命令前务必确认作用范围。

### 13.1 容器

| 任务 | 命令 |
| --- | --- |
| 列出容器 | docker ps -a |
| 运行容器 | docker run -d --name NAME IMAGE |
| 查看日志 | docker logs -f --tail 200 NAME |
| 进入容器 | docker exec -it NAME sh |
| 查看详情 | docker inspect NAME |
| 看资源 | docker stats NAME |
| 停止/启动 | docker stop NAME / docker start NAME |
| 删除 | docker rm NAME / docker rm -f NAME |

### 13.2 镜像与构建

| 任务 | 命令 |
| --- | --- |
| 列出镜像 | docker image ls |
| 拉取/推送 | docker pull IMAGE / docker push IMAGE |
| 构建 | docker build -t NAME:TAG . |
| 查看历史 | docker history IMAGE |
| 查看详情 | docker image inspect IMAGE |
| 打标签 | docker tag SRC DEST |
| 删除镜像 | docker image rm IMAGE |
| 查看空间 | docker system df -v |

### 13.3 Compose、网络与存储

| 任务 | 命令 |
| --- | --- |
| 校验 Compose | docker compose config |
| 启动/停止项目 | docker compose up -d / docker compose down |
| 查看项目日志 | docker compose logs -f SERVICE |
| 列出网络/卷 | docker network ls / docker volume ls |
| 检查网络/卷 | docker network inspect NET / docker volume inspect VOL |
| 创建网络/卷 | docker network create NET / docker volume create VOL |

危险度较高docker system prune -a --volumes 会大范围删除未使用对象和数据卷。除非已明确列出目标、确认数据所有权和备份，否则不要把它当作日常清理命令。

## 14 术语、学习路线与参考资料

用统一术语沟通，用小而完整的练习巩固从构建到运行、观测和恢复的闭环。

### 14.1 术语表

| 术语 | 解释 |
| --- | --- |
| Build context | 传给构建器的一组文件；由命令末尾路径决定，可用 .dockerignore 缩小 |
| Layer | 镜像的只读内容层；层可在镜像间复用并缓存 |
| Tag | 指向镜像内容的可读标签，可变 |
| Digest | 基于内容计算的不可变标识 |
| Namespace | 提供进程、网络、挂载等视图隔离的内核机制 |
| cgroup | 统计并限制 CPU、内存、PID 等资源的内核机制 |
| OCI | 定义镜像格式和容器运行时等开放标准的组织与规范 |
| BuildKit | 现代 Docker 构建后端，支持并行、缓存、secret mount 等能力 |
| SBOM | 软件物料清单，记录镜像中包含的软件组件 |

### 14.2 建议练习路线

- 用 nginx 启动静态站点，练习端口映射、日志、停止和清理。
- 为一个小型 API 编写 Dockerfile，使用多阶段构建、非 root 用户和健康检查。
- 用 Compose 连接 API 与数据库，增加命名卷、依赖健康检查和内部网络。
- 故意制造端口错误、权限错误、OOM 和依赖不可用，按第 12 章流程排查。
- 完成镜像扫描、SBOM、版本标签、发布与回滚演练。
- 备份数据库并恢复到全新卷，记录恢复时间与依赖条件。

最后一条原则把容器当作可替换制品，把配置当作代码，把数据当作需要备份和验证恢复的资产，把安全与可观测性当作发布条件。

### 14.3 官方参考入口

以下入口用于核对当前版本行为和继续深入。PDF 中保留完整地址，便于复制或搜索：

| 主题 | 地址 |
| --- | --- |
| Docker 文档 | https://docs.docker.com/ |
| Dockerfile 参考 | https://docs.docker.com/reference/dockerfile/ |
| Docker CLI 参考 | https://docs.docker.com/reference/cli/docker/ |
| Docker Compose | https://docs.docker.com/compose/ |
| Docker Build | https://docs.docker.com/build/ |
| Docker Engine 安全 | https://docs.docker.com/engine/security/ |
| OCI 规范 | https://opencontainers.org/ |

— Docker 知识库 · 结束 —
