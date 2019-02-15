## 版本
easonsummer/vnet-docker  最新版本现在是0.0.5

easonsummer/vnet-docker:0.0.4 旧版

## 取出config.json
- 方法1


`docker run -d --network=host --name=vnet easonsummer/vnet-docker`



`docker cp vnet:/vnet/config.json /vnet/config.json` //后面一个/vnet/config.json 可以自定义

`docker rm -f vnet`


- 方法2
   - 也可以直接下载


`wget https://github.com/kszym2002/dockerfiles/raw/master/vnet-docker/config.json`

## 编辑config.json
```
{
    "mode": "db",
    "dbconfig": {
        "host": "",
        "user": "",
        "passwd": "",
        "port": "3306",
        "database": "",
        "rate": 1,
        "NodeId": 0,
        "sync_time": 3000,
        "online_sync_time": 60000,
        "level": -1
    },
    "shadowsocks_options": {
        "connect_timeout": 3000,
        "tcp_switch": "true",
        "udp_switch": "true"
    },
    "dns_options": {
        "dns1": "8.8.8.8:53",
        "dns2": "8.8.4.4:53",
        "ipv4_prefer": false
    }
}
```
## 运行vnet
`docker run -d --network=host -v /vnet/config.json:/vnet/config.json --name=vnet --restart=always --log-opt max-size=10m --log-opt max-file=3 easonsummer/vnet-docker`

## vnet docker-compose.yml 写法

```
 vnet:
    image: easonsummer/vnet-docker
    restart: always
    network_mode: "host"
    volumes:
      - ./vnet/config.json:/vnet/config.json
    logging:
      options:
        max-size: "10m"
        max-file: "3"

```