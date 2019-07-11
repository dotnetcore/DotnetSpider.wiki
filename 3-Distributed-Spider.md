### 1. Install docker

https://docs.docker.com/install/

### 2. Install kafka

#### pull images
```
$ docker pull wurstmeister/zookeeper
$ docker pull wurstmeister/kafka
```

#### config docker-compose.yml

```
$ mkdir ~/kafka
$ cd ~/kafka
$ vi docker-compose.yml
```
paste below codes

```
version: '2'
services:
  zookeeper:
    image: wurstmeister/zookeeper
    ports:
      - "2181:2181"
  kafka:
    image: wurstmeister/kafka
    ports:
      - "9092"
    environment:
      KAFKA_ADVERTISED_HOST_NAME: "192.168.31.6"
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ~/kafka/data:/kafka
```
#### start docker compose

```
$ docker-compose up -d
```

if you need more broke

```
$ docker-compose scale kafka=3
```

### 3. Install mysql

```
$ docker run --name mysql -d -p 3306:3306 --restart always -e MYSQL_ROOT_PASSWORD=1qazZAQ! mysql:5.7
```

### 4. Docker remote api for mac (if you work on mac)

```
$ docker run -d  --restart always --name socat -v /var/run/docker.sock:/var/run/docker.sock -p 2376:2375 bobrik/socat TCP4-LISTEN:2375,fork,reuseaddr UNIX-CONNECT:/var/run/docker.sock
```
