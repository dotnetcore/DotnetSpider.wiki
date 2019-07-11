### 1. Install docker

https://docs.docker.com/install/

### 2. Install docker compose

### 3. Install mysql

```
$ docker run --name mysql -d -p 3306:3306 --restart always -e MYSQL_ROOT_PASSWORD=1qazZAQ! mysql:5.7
```

### 4. Docker remote api for mac (if you work on mac)

```
$ docker run -d  --restart always --name socat -v /var/run/docker.sock:/var/run/docker.sock -p 2376:2375 bobrik/socat TCP4-LISTEN:2375,fork,reuseaddr UNIX-CONNECT:/var/run/docker.sock
```

### 5. Prepare directory and config file

```
$ mkdir -p ~/dotnetspider/portal
$ curl https://raw.githubusercontent.com/dotnetcore/DotnetSpider/master/docker-compose.yml -o ~/dotnetspider
$ curl https://raw.githubusercontent.com/dotnetcore/DotnetSpider/master/src/DotnetSpider.Portal/appsettings.json -o ~/dotnetspider/portal
```
change "zousong.com" to your ip address in the docker-compose.yml

### 6. Start docker compose

```
$ docker-compose up -d
```

if you need more broke

```
$ docker-compose scale kafka=3
```

### 7. Usage




