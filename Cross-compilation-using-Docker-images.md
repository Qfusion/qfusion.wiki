## 1. Prerequisites
Docker

## 2.
```
docker pull debian:jessie
```

## 3. debian8:amd64 Dockerfile
```
FROM debian:jessie
MAINTAINER Victor Luchits <vluchits@gmail.com>
WORKDIR /root
COPY qfusion-dev_0.2_all.deb /opt/
RUN apt-get update && apt-get install -y \
    gdebi-core \
    git && \
    gdebi -n /opt/qfusion-dev_0.2_all.deb
RUN git clone https://github.com/Warsow/qfusion.git && cd qfusion/source && cmake .
```