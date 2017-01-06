# streamcat-devops
All devops related scripts.

## Create Swarm Manager
```
docker swarm init --advertise-addr 10.138.80.35

# Generate command to run on worker nodes.
docker swarm join-token worker
```

## Create Network
```
docker network create --driver overlay --opt encrypted streamcat-network
docker network inspect streamcat-network
```

## Create Volume
* https://docs.docker.com/engine/reference/commandline/volume_create/
```
docker volume create --name sqlite --driver local
docker volume create --name pg --driver local
```

## Create Services connected to network
```
docker service create --name streamcat-nginx \
  --replicas 1 \
  --network streamcat-network \
  --mount type=bind,src=/opt/letsencrypt,dst=/le-root \
  --mount type=bind,src=/etc/letsencrypt,dst=/etc/letsencrypt \
  --publish 80:80 \
  --publish 443:443 \
  streamcat/streamcat-nginx:latest
```

Be sure to setup LetsEncrypt. See below.

```
docker service create --name streamcat-rtmp \
  --replicas 1 \
  --network streamcat-network \
  --mount type=bind,src=/opt/letsencrypt,dst=/le-root \
  --mount type=bind,src=/etc/letsencrypt,dst=/etc/letsencrypt \
  --publish 80:80 \
  --publish 443:443 \
  --publish 1935:1935 \
  streamcat/streamcat-rtmp:latest
```

```
docker service create --name streamcat-api \
  --replicas 1 \
  --network streamcat-network \
  --mount src=sqlite,dst=/opt/sqlite \
  --env DATABASE=postgres://postgres:@postgres:5432/streamcat?sslmode=disable \
  --env STREAM_THUMBNAIL_URL=http://live.streamcat.tv/live/%s.png \
  --env STREAM_SERVER_RTMP_URL=rtmp://live.streamcat.tv/stream \
  --env STREAM_SERVER_LIVE_URL=http://streamcat.tv/%s \
  --env STREAM_VIDEO_URL=http://live.streamcat.tv/live/%s.m3u8 \
  --env RTMP_HOST=http://live.streamcat.tv \
  streamcat/streamcat-api:latest
```

```
docker service create --name streamcat-web \
  --replicas 1 \
  --network streamcat-network \
  --env STREAM_API_HOST=http://api.streamcat.tv \
  --env STREAM_API_V1_HOST=http://api.streamcat.tv/v1 \
  streamcat/streamcat-web:latest
```

## Visualizer
* https://github.com/ManoMarks/docker-swarm-visualizer
```
docker service create \
  --replicas 1 \
  --name=viz \
  --network streamcat-network \
  --constraint=node.role==manager \
  --mount=type=bind,src=/var/run/docker.sock,dst=/var/run/docker.sock \
  manomarks/visualizer
```

## PostgreSQL Database
```
docker service create --name postgres \
  --replicas 1 \
  --network streamcat-network \
  --publish 5432:5432 \
  --mount src=pg,dst=/var/lib/postgresql/data/pgdata \
  --env PGDATA=/var/lib/postgresql/data/pgdata \
  postgres:alpine
```

## Updating Service Images
```
docker service update streamcat-nginx --image streamcat/streamcat-nginx:latest
```

or
* http://stackoverflow.com/questions/38937102/docker-swarm-service-force-update-of-latest-image-already-running
```
docker service update --container-label-add last_deployed=$(date -u +%Y-%m-%dT%H:%M:%S) container_name
```

## Create Lets Encrypt Certificate
* On the Docker host, create `/opt/letsencrypt` for the webroot.
```
mkdir -p /opt/letsencrypt
letsencrypt certonly --webroot -w /opt/letsencrypt -d streamcat.tv -d www.streamcat.tv -d api.streamcat.tv
```

This will request a certificate from letsencrypt, validate the webroot's `.well-known/acme-challenge`, then create the cert, chain, fullchain and privkey files under `/etc/letsencrypt/live/streamcat.tv/`.

It is important that you mount the volumes below to the `streamcat-nginx` container:
```
--mount type=bind,src=/opt/letsencrypt,dst=/le-root \
--mount type=bind,src=/etc/letsencrypt,dst=/etc/letsencrypt
```

or alternatively, you can use the standalone server:
```
letsencrypt certonly --standalone -d example.com -d www.example.com
```

This is useful if you don't yet have the nginx container running. For example, nginx will crash if the certs don't exist in the mounted directory.


#### Schedule a task to auto-renew certificate.
* https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-16-04#step-6-set-up-auto-renewal

## Docker service logs
* Ubuntu (old using upstart ) - /var/log/upstart/docker.log
* Ubuntu (new using systemd ) - journalctl -u docker.service
* Boot2Docker - /var/log/docker.log
* Debian GNU/Linux - /var/log/daemon.log
* CentOS - /var/log/daemon.log | grep docker
* CoreOS - journalctl -u docker.service
* Fedora - journalctl -u docker.service
* Red Hat Enterprise Linux Server - /var/log/messages | grep docker
* OpenSuSE - journalctl -u docker.service
* OSX - ~/Library/Containers/com.docker.docker/Data/com.docker.driver.amd64-linux/log/d‌​ocker.log

http://stackoverflow.com/questions/30969435/where-is-the-docker-daemon-log

## UFW/IPTables with Docker
* https://github.com/docker/docker/issues/4737

## Add User
```
useradd -m -d /home/dkr -s /bin/bash -U dkr
passwd dkr
usermod -a -G docker dkr
su -l dkr
```
* https://www.digitalocean.com/community/tutorials/how-to-use-the-digitalocean-docker-application

## TODO
* Dockerize Lets Encrypt flow

## Resources
* https://docs.docker.com/engine/swarm/
* https://docs.docker.com/engine/swarm/networking/
* https://www.nginx.com/blog/free-certificates-lets-encrypt-and-nginx/
* https://github.com/BradJonesLLC/docker-nginx-letsencrypt
* https://certbot.eff.org/#ubuntuxenial-nginx
* https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-16-04
* https://clusterhq.com/2016/01/08/tutorial-flocker-volume-driver-postgres/
* https://github.com/ddrozdov/docker-compose-swarm-mode
* https://github.com/ClusterHQ/flocker
