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
$ mkdir ~/kafka & cd ~/kafka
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
      KAFKA_ADVERTISED_LISTENERS: 192.168.31.6
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ~/kafka:/kafka
```
#### start docker compose

```
$ docker-compose up -d
```

if you need more broke

```
$ docker-compose scale kafka=3
```

