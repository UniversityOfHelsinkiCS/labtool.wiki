In order to deploy this project you need to a have a system with docker and docker-compose available and a job scheduler such as Vixie Cron to be able to automatically update the docker container images. 

Dockerhub builds automatically the frontend and backend images for both master and dev with tags production and dev respectively. This autobuild is done regardless of the results of Travis build. 

Since our project codebase is organized by having master, dev and feature branches where features are merged into dev via pull requests and dev branch into master with supervision, then it should not be possible that any broken code ends up in our master branch. Hence, there is not currently any need for a more sophisticated build chain (e.g. building the docker container images in Travis and pushing them to Dockerhub only if the tests pass).

### docker-compose.yml

[docker-compose.yml](https://raw.githubusercontent.com/labtool/labtool/master/docker-compose.yml)

Current actual working docker-compose.yml file without the TOKEN value:
```sh
version: '2'
services:
  web:
    environment:
      - BACKEND_LOGIN_URL=https://svm-61.cs.helsinki.fi/labtool-backend/login
      - PUBLIC_URL=https://svm-61.cs.helsinki.fi/labtool/
      - NODE_ENV=production
    image: labtool/labtool:test
    ports:
     - "6000:3000"
    depends_on:
     - backend
     - db
  backend:
    environment:
      - TOKEN=<CHANGEME>
      - NODE_ENV=production
    image: labtool/labtool-backend:test
    ports:
      - "6001:3001"
    depends_on:
      - db
  db:
    environment:
      PGDATA: /data/pg10.1_labtool_2018k
    volumes:
      - /data/pg10.1_labtool_2018k:/data/pg10.1_labtool_2018k
    image: postgres:10.1
    restart: unless-stopped
```
*note that in this example we are choosing test tag from both [frontend](https://hub.docker.com/r/labtool/labtool/tags/) and [backend](https://hub.docker.com/r/labtool/labtool-backend/tags/) tags. 

Make sure that the update.sh is executable by root. This because root privileges are a requirement for running docker containers.

### Startup and update shell script
```sh
#!/bin/sh
PATH=/usr/local/bin:/usr/sbin:/usr/sbin:/usr/bin:/sbin:/bin

# CHANGE ME
DOCKER_COMPOSE_YML_DIR=/root/ohtuprojekti_2018k


cd $DOCKER_COMPOSE_YML_DIR
DCOMPOSE=`which docker-compose`
DOCKER=`which docker`

FRONT_ENV=`grep "image: labtool/labtool:" docker-compose.yml| awk -F ":" '{print $2":"$3}'`
BACK_ENV=`grep "image: labtool/labtool-backend:" docker-compose.yml| awk -F ":" '{print $2":"$3}'`

# COULD CHECK THESE BEFORE EXECUTING COMMANDS
echo $DCOMPOSE
echo $DOCKER
echo $FRONT_ENV
echo $BACK_ENV

$DCOMPOSE down

$DOCKER pull $FRONT_ENV
$DOCKER pull $BACK_ENV

$DCOMPOSE up

``` 

### Cronjob

Crontab lines in this case to start at system startup and daily at 4 AM restart with automatic update:
```sh
@reboot    /root/ohtuprojekti_2018k/update.sh >/dev/null 2>&1
0 4 * * *  /root/ohtuprojekti_2018k/update.sh >/dev/null 2>&1
```

### proxy_pass in nginx.conf

under http server create two locations as following:
```sh
location /labtool/ {
    proxy_pass http://localhost:6000/;
}
location /labtool-backend/ {
    proxy_pass http://localhost:6001/;
}
```

### SSL certificate

The above configuration is subject to change. 

Work in launch sequence and ready to explode. Either official SSL certificates for yet nonexistent CNAMEs or letsencrypt free 90d certificates. 
