-  #### 1. 查找docker hub 可用的版本标签：
```java
https://hub.docker.com/_/orientdb?tab=tags
```

- #### 2. 拉取镜像 docker pull orientdb:3.0.18

- #### 3. docker-compose.yml
```yml
version: "2"
services:
  db:
    image: orientdb:3.0.18
    container_name: orientdb
    hostname: orientdb
    ports:
      - 2424:2424
      - 2480:2480
    volumes:
      - /home/orientdb/config:/opt/orientdb/config
      - /home/orientdb/db:/opt/orientdb/databases
      - /home/orientdb/backup:/opt/orientdb/backup
    restart: unless-stopped
    environment:
      - ORIENTDB_ROOT_PASSWORD=root
      - JVM_OPTS=-Xmx2g -Xms1g 

```
- #### 4. start.sh
```bash
docker run -d --name orientdb -p 2424:2424 -p 2480:2480 \
    -v /home/orientdb/db:/orientdb/databases \
    -v /home/orientdb/backup:/orientdb/backup \
    -e ORIENTDB_ROOT_PASSWORD=root \
    orientdb
```
#### 3和4 任选其中一种

- #### 4. 启动容器 新建目录将docker-compose.yml移动到此目录中，在此目录下执行：
```bash
docker-compose up -d 
```

