## v2ray 与  ssrmu 版本选择问题
[请看这里](https://github.com/kszym2002/ssrpanel-be/wiki/ssrmu-%E4%B8%8E-v2ray-%E5%AE%B9%E5%99%A8%E6%9B%B4%E6%96%B0%E6%97%A5%E5%BF%97-%E4%B8%8E%E7%89%88%E6%9C%AC%E9%80%89%E6%8B%A9)

## 更新日志
- 2018/12/21
     - ssrpanel-v2ray go版本 启用新的分支 easonsummer/ssrpanel-v2ray-docker:go

- 2018/12/16
     - ssrpanel-v2ray 版本升级到 0.0.3 启用新的分支 easonsummer/ssrpanel-v2ray-docker:0.0.3


## 前期准备
- [bbr的正确开启方式](https://www.dcc.cat/bbr/) 用一键包只会抓取最新内核 错误比较多（centos 可能需要自己寻找方式）
- ubuntu、debian、centos7 的系统 执行 `curl -fsSL get.docker.com | sh`
- centos6 的系统 使用 [vinga](https://github.com/kszym2002/ssrpanel-be/wiki/Centos%E5%AE%89%E8%A3%85docker-ce%E6%95%99%E7%A8%8B) 大佬的方法进行安装
- 安装docker-compose 执行
    - `curl -L "https://github.com/docker/compose/releases/download/1.23.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`
    - `chmod +x /usr/local/bin/docker-compose`
- centos 安装docker-compose 执行

```
yum -y install epel-release
yum -y install python-pip
pip install docker-compose
```
- 下载 go 版 [nginx-go.zip](https://github.com/kszym2002/ssrpanel-be/releases/download/nginx-go/nginx-go.zip)

- 下载 0.0.3 [nginx-0.0.3.zip](https://github.com/kszym2002/ssrpanel-be/releases/download/nginx-0.0.3/nginx-0.0.3.zip)

- 下载 [nginx.zip](https://github.com/kszym2002/ssrpanel-be/releases/download/nginx/nginx.zip) 

- 解压
    - `wget https://github.com/kszym2002/ssrpanel-be/releases/download/nginx-0.0.3/nginx-0.0.3.zip`
    - `unzip nginx-0.0.3.zip -d nginx`

## docker-compose 使用说明
- 进入实例目录
     
`cd /root/nginx`

- 部署全部容器
     
`docker-compose up -d`

- 只部署ssrmu容器

`docker-compose up -d ssrmu`

- 查询全部容器log
    
 `docker-compose logs`

- 查询部分容器log
     
`docker-compose logs v2ray/ssrmu`

- 重启全部容器
     
`docker-compose restart`

- 重启部分容器
     
`docker-compose restart v2ray/ssrmu/nginx`

- 更新容器到最新
```
docker-compose down
docker-compose pull
docker-compose up -d
 ```     
- 卸载全部容器
     
`docker-compose down`
     
## 配置修改
**v2ray**
- go config.json(ws+tls) 样式已经给出 990\7781端口 不要修改

- config.json
    - 已经配置好 `WS`方式 端口`990`  WS路径为`/panda` [传入端口`7781(0.0.3以上不用管)]`
    - 勿更改`990`端口，此端口不在公网出现不占用你公网端口 
    - 传入端口修改后 请记得之后出现这个端口都要相应更改
    - WS路径更改的 请相应更新 `……/nginx-vhost.d-default_location` 配置下`location /panda`


<img align="right" src="https://github.com/kszym2002/ssrpanel-be/blob/master/p1.png"/>


- go 没有config.properties
- config.properties
    - `v2ray.grpc.port=7781` 与修改后的传入端口一致 (0.0.3以上不用管)
    - `v2ray.alter-id=16` 与前端一致
    - `node.id=1` 与前端ID一致
    - `node.traffic-rate=1.0` 与前端流量比一致
    - 数据库部分修改成自己的






- docker-compose.yml
    - 当你的传入端口发生改变 请修改 (0.0.3以上不用管)
        - `ports:`
        - `- "7781:7781"`





**nginx**

**nginx-ssl**

- 两个容器不用作 任何调整 除非你想更换端口






**html-2048**
- docker-compose.yml 
     需要更改如下变量，自动签发证书，自动续订。默认证书RSA 4096bit
 ```
               environment:
                 LETSENCRYPT_HOST: domin.com
                 LETSENCRYPT_EMAIL: email
                 VIRTUAL_HOST: domin.com
 ```














**ssrmu**
- user-config 
    - `"redirect": ["127.0.0.1:443"]` 默认反代443端口 访问ssr端口自动跳转2048小游戏
    - 需要单端口多用户 自行修改配置 
- usermysql.json
    - 修改成自己的数据库
- dns.conf
    - 可以自定义成自己喜欢的DNS






**网页容器推荐**
- 推荐一些容器 替换 html-2048 小游戏
   - aria2-webui 

      ```
        aria2-webui:
          image: xujinkai/aria2-with-webui
          environment:
            LETSENCRYPT_HOST: domin.com
            LETSENCRYPT_EMAIL: email
            VIRTUAL_HOST: domin.com
          volumes:
            - ./certs:/etc/nginx/certs
          depends_on:
            - v2ray
            - nginx
       ```
    - html5-speedtest
      ```
        speedtest-webui:
          image: ilemonrain/html5-speedtest:alpine
          environment:
             LETSENCRYPT_HOST: domin.com
             LETSENCRYPT_EMAIL: email
             VIRTUAL_HOST: domin.com
          volumes:
            - ./certs:/etc/nginx/certs
          depends_on:
            - v2ray
            - nginx
       ```
    - tetris (俄罗斯方块)
      ```
        tetris:
          image: uzyexe/tetris
          environment:
             LETSENCRYPT_HOST: domin.com
             LETSENCRYPT_EMAIL: email
             VIRTUAL_HOST: domin.com
          volumes:
            - ./certs:/etc/nginx/certs
          depends_on:
            - v2ray
            - nginx
       ```

    - snake (贪吃蛇)
       ```
        snake:
          image: stembolt/battle_snake
          environment:
             VIRTUAL_PORT: 4000
             LETSENCRYPT_HOST: domin.com
             LETSENCRYPT_EMAIL: email
             VIRTUAL_HOST: domin.com
          volumes:
            - ./certs:/etc/nginx/certs
          depends_on:
            - v2ray
            - nginx
       ```




     