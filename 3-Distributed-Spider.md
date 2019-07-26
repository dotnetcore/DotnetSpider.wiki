### 1. Add hosts

```
{your docker host id}   my.com kafka1 kafka2 kafka3
```
### 2. Install docker

https://docs.docker.com/install/

### 3. Install docker compose

[https://github.com/docker/compose/releases](https://github.com/docker/compose/releases)

### 4. Install mysql

```
$ docker run --name mysql -d -p 3306:3306 --restart always -e MYSQL_ROOT_PASSWORD=1qazZAQ! mysql:latest
```

### 5. Docker remote api for mac (if you work on mac)

```
$ docker run -d  --restart always --name socat -v /var/run/docker.sock:/var/run/docker.sock -p 2376:2375 bobrik/socat TCP4-LISTEN:2375,fork,reuseaddr UNIX-CONNECT:/var/run/docker.sock
```

### 6. Kafka

```
$ mkdir ~/dotnetspider
$ curl https://raw.githubusercontent.com/dotnetcore/DotnetSpider/master/docker/kafka.yml -o ~/dotnetspider/kafka.yml
$ curl https://raw.githubusercontent.com/dotnetcore/DotnetSpider/master/docker/reset_kafka.sh -o ~/dotnetspider/reset_kafka.sh
$ cd ~/dotnetspider && sh reset_kafka.sh
```

### 7. DotnetSpider.Portal

```
$ curl https://raw.githubusercontent.com/dotnetcore/DotnetSpider/master/src/DotnetSpider.Portal/docker-compose.yml -o ~/dotnetspider/dotnetspider.portal.yml
$ docker-compose -f ~/dotnetspider/dotnetspider.portal.yml up -d
```

### 8. DotnetSpider.DownloaderAgent

```
$ curl https://raw.githubusercontent.com/dotnetcore/DotnetSpider/master/src/DotnetSpider.DownloaderAgent/docker-compose.yml -o ~/dotnetspider/dotnetspider.agent.yml
$ docker-compose -f ~/dotnetspider/dotnetspider.agent.yml up -d
```

### 9. Try run the sample spider

```
a. request http://localhost:7896
b. click the "任务" menu
c. click "run" and "ok" then see the status after click "history"
```

### 10. Check logs

check if agent download Reqeusts balance via logs follow below commands
```
$ docker logs test-agent1
$ docker logs test-agent2
```




