## 背景
在Docker中，执行docker pull xxx的时候，Docker会从公有仓库中下载镜像，但是这种镜像是公开的，没办法自定义个性化。建立私有仓库后，部署更轻松。

## 前期准备
- 利用宝塔nginx proxy的方式建立，证书和密码登录保护。

## Docker Registry的部署
- 建立文件
  - mkdir /docker/date （私有库数据存储）

- 运行容器
  - `docker run -d -p 127.0.0.1:5000:5000 --restart=always --name registry -v /ea-docker/date:/var/lib/registry  registry`

- 宝塔建立一个网站
  - 例：`hub.do.com`
  - 在设置中选择反向代理 填入`http://127.0.0.1:5000`。点击启用反向代理
  - 在设置中选择网站目录 点击密码访问
  - 在设置中选择SSL 设置证书

- 至此完成汽油仓库部署可以使用 `https://hub.do.com/v2/_catalog` 查看私有仓库的镜像

## 登陆私有库
- `docker login hub.do.com`
## 创建caddy 镜像
- Dockerfile
```
FROM abiosoft/caddy:builder as builder

ARG version="0.11.5"
ARG plugins="git,filebrowser,cors,realip,expires,cache"

# process wrapper
RUN go get -v github.com/abiosoft/parent

RUN VERSION=${version} PLUGINS=${plugins} ENABLE_TELEMETRY=false /bin/sh /usr/bin/builder.sh

#
# Final stage
#
FROM alpine:3.8
LABEL maintainer "Abiola Ibrahim <abiola89@gmail.com>"

ARG version="0.11.5"
LABEL caddy_version="$version"

# Let's Encrypt Agreement
ENV ACME_AGREE="false"

# Telemetry Stats
ENV ENABLE_TELEMETRY="false"

RUN apk add --no-cache openssh-client git

# install caddy
COPY --from=builder /install/caddy /usr/bin/caddy

# validate install
RUN /usr/bin/caddy -version
RUN /usr/bin/caddy -plugins

EXPOSE 80 443 2015
VOLUME /root/.caddy /srv
WORKDIR /srv

COPY Caddyfile /etc/Caddyfile  ##放入自定义配置文件
COPY index.html /srv/index.html  ##放入自定义网页文件
COPY do.com.crt /etc/do.com.crt  ##放入自定义证书
COPY do.com.key /etc/do.com.key ##放入自定义证书

# install process wrapper
COPY --from=builder /go/bin/parent /bin/parent

ENTRYPOINT ["/bin/parent", "caddy"]
CMD ["--conf", "/etc/Caddyfile", "--log", "stdout", "--agree=$ACME_AGREE"]
```
## 创建vnet 镜像
- vnet 由于作者没有提供在最小镜像alpine中运行的预编译版本 所以现在有两种Dockerfile 一种从源代码编译 一种从Releases获取更新
  - Dockerfile 源码编译 最小镜像 8M
```
FROM golang as builder
RUN apt update && apt install git -y
RUN git clone https://github.com/rc452860/vnet.git /usr/local/go/src/github.com/rc452860/vnet
RUN cd /usr/local/go/src/github.com/rc452860/vnet/cmd/server/ && \
go build --ldflags '-linkmode external -extldflags "-static"'
FROM alpine:3.8
ARG TZ="Asia/Shanghai"
ENV TZ ${TZ}
RUN apk upgrade --update \
&& apk add bash tzdata \
&& ln -sf /usr/share/zoneinfo/${TZ} /etc/localtime \
&& echo ${TZ} > /etc/timezone \
&& rm -rf /var/cache/apk/*
COPY --from=builder /usr/local/go/src/github.com/rc452860/vnet/cmd/server/ /vnet
ADD ./hkt/config.json /root/config.json ##个性化操作
WORKDIR /vnet
CMD ./server
```

   - Dockerfile 从Releases获取更新 60M
```
FROM ubuntu:16.04
ARG TZ="Asia/Shanghai"
ENV TZ ${TZ}
RUN apt-get update \
&& apt install tzdata
RUN ln -sf /usr/share/zoneinfo/${TZ} /etc/localtime \
&& echo ${TZ} > /etc/timezone
RUN wget -O vnet "https://github.com/rc452860/vnet/releases/download/v0.0.5/vnet_linux_amd64"
ADD ./hkt/config.json /root/config.json   ##个性化操作
RUN chmod +x /root/vnet
CMD ./vnet    
```
- 创建vnet目录 创建Dockerfile文件写入上面的例子 创建镜像
 - `docker build -t 127.0.0.1:5000/vnet:hkt .`

- 可以在vnet目录下创建个性化的config.json 比如创建HKT目录放置配置好的hkt服务器用的config.json文件

## 上传vnet镜像到私有仓库中
- `docker push 127.0.0.1:5000/vnet:hkt`

- 使用`curl http://127.0.0.1:5000/v2/_catalog`查看镜像
  - 返回值 `{"repositories":["vnet"]}`

- 使用`curl http://127.0.0.1:5000/v2/vnet/tags/list`查看分支
  - 返回值 `{"name":"vnet","tags":["hkt"]}`

## 下载镜像
  - 登陆自己的私有仓库
    - `docker login hub.do.com` 

  - 部署容器
    - `docker run -d -name=vnet --network=host hub.do.com/vnet:hkt` 



