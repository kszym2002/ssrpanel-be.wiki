容器推荐
- [cloudflare-ddns](https://hub.docker.com/r/oznu/cloudflare-ddns)

   ```
  docker run \
  -e EMAIL=user@example.com \   #cloudflare邮箱
  -e API_KEY=xxxxxxx \         #cloudflare-ddns API KEY
  -e ZONE=example.com \        #根域名
  -e SUBDOMAIN=subdomain \     #子域名
  oznu/cloudflare-ddns
    ```

- [aliyun-ddns](https://hub.docker.com/r/chenhw2/aliyun-ddns-cli)

    ```
   docker run -d \
    -e "AKID=[ALIYUN's AccessKey-ID]" \           #aliyun API
    -e "AKSCT=[ALIYUN's AccessKey-Secret]" \        #aliyun API
    -e "DOMAIN=ddns.aliyun.win" \            #完整域名
    -e "REDO=600" \          #刷新时间 单位秒
    chenhw2/aliyun-ddns-cli
    ```

- [godaddy-ddns](https://hub.docker.com/r/peteward44/godaddy-ddns/)

- [namecheap-ddns](https://hub.docker.com/r/joshuamorris3/namecheap-ddns-update/)

- [google-ddns](https://hub.docker.com/r/dragoncube/google-domains-ddns/)

- [nameesilo-ddns](https://hub.docker.com/r/muffinking/namesilo_ddns/)