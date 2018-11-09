## 前期准备
- ubuntu、debian的系统 执行 `curl -fsSL get.docker.com | sh`
- centos的系统 使用 [vinga](https://vinga.tech/docker-centos) 大佬的方法进行安装
- 安装docker-compose 执行
    - `curl -L "https://github.com/docker/compose/releases/download/1.23.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`
    - `chmod +x /usr/local/bin/docker-compose`
- 下载 [nginx.zip](https://github.com/kszym2002/ssrpanel-be/releases/download/nginx/nginx.zip) 并且解压
    - `wget https://github.com/kszym2002/ssrpanel-be/releases/download/nginx/nginx.zip`
    - `unzip nginx.zip -d nginx`

## docker-compose 使用说明
- 进入实例目录
     
`cd /root/nginx`

- 部署v2ray+nginx+ws+tls 和 ssrmu
     
`docker-compose up -d`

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
         docker-compose stop
         docker-compose rm
         docker-compose pull
         docker-composer up -d
    ```     

     
## 配置修改
**v2ray**
- config.json
    - 已经配置好 `WS`方式 端口`990`  WS路径为`/panda` 传入端口`7781`
    - 勿更改`990`端口，此端口不在公网出现不占用你公网端口 
    - 传入端口修改后 请记得之后出现这个端口都要相应更改
    - WS路径更改的 请相应更新 `……/nginx-vhost.d-default_location` 配置下`location /panda`


<img align="right" src="https://github.com/kszym2002/ssrpanel-be/blob/master/p1.png"/>



- config.properties
    - `v2ray.grpc.port=7781` 与修改后的传入端口一致
    - `v2ray.alter-id=16` 与前端一致
    - `node.id=1` 与前端ID一致
    - `node.traffic-rate=1.0` 与前端流量比一致
    - 数据库部分修改成自己的






- docker-compose.yml
    - 当你的传入端口发生改变 请修改 
        - `ports:`
        - `- "7781:7781"`





**nginx**


<img align="right" src="https://github.com/kszym2002/ssrpanel-be/blob/master/p2.png"/>


- certs文件夹
    - 存放了证书 `自定义名称.crt` `自定义名称.key` 可以使用acme.sh签发之后做软链到这里 有空会写在容器中完成签发

- docker-compose.yml
    - 只需修改反代的网页容器 实例中为html-2048小游戏容器 
         - environment:
              - `- VIRTUAL_HOST: domin.com`  与你的域名一致
              - `- CERT_NAME: domin.com`   与你的证书名称一致 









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
            VIRTUAL_HOST: domin.com
            CERT_NAME: domin.com 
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
            VIRTUAL_HOST: domin.com
            CERT_NAME: domin.com 
          volumes:
            - ./certs:/etc/nginx/certs
          depends_on:
            - v2ray
            - nginx
       ```




     