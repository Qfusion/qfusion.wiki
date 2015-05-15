## 1. Prerequisites
Docker

## 2. debian8 Dockerfile
```
FROM debian:jessie
MAINTAINER Victor Luchits <vluchits@gmail.com>
WORKDIR /root
COPY qfusion-dev_0.2_all.deb /opt/
RUN apt-get update && apt-get install -y \
    gdebi-core \
    git && \
    gdebi -n /opt/qfusion-dev_0.2_all.deb
RUN git clone https://github.com/Warsow/qfusion.git && \
    cd qfusion/source && \
    cmake .
```

## 3. debian8:i386 Dockerfile
```
FROM 32bit/debian:jessie
MAINTAINER Victor Luchits <vluchits@gmail.com>
WORKDIR /root
COPY qfusion-dev_0.2_all.deb /opt/
RUN apt-get update && apt-get install -y \
    gdebi-core \
    git && \
    gdebi -n /opt/qfusion-dev_0.2_all.deb
RUN git clone https://github.com/Warsow/qfusion.git && \
    cd qfusion/source && \
    cmake -DCMAKE_TOOLCHAIN_FILE=cmake/i386-linux-gnu.cmake .
```