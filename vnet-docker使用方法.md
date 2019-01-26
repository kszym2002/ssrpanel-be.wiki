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
        "host": "", //数据库地址
        "user": "", //数据库用户名
        "passwd": "",//数据库密码
        "port": "", //数据库端口号
        "database": "", //数据库表名
        "rate": 0,//流量比例
        "NodeId": 0,//节点号
        "SyncTime": 3000000000 //同步时间
    },
    "shadowsocks_options": {
        "tcp_timeout": 0, //tcp超时
        "udp_timeout": 0  //udp超时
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