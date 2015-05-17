## 1. Prerequisites
[Install docker](https://docs.docker.com/installation/ubuntulinux/)

Add your unix user to the [docker group](https://docs.docker.com/installation/ubuntulinux/#create-a-docker-group)

Create unix user for our buildbot on the host machine:
```
sudo groupadd -g 1066 buildbot
sudo useradd -u 1066 -g 1066 -r -m buildbot
```

Add your unix user to the docker group (you may need to relogin afterwards):

```
sudo usermod -G docker -a <username>
```

Create an output directory for the buildbot. This directory can be anywhere as long as its writable by unix user or group 1066.

```
mkdir -p $HOME/qfusion/builds
chown :buildbot $HOME/qfusion/builds
chmod 0775 $HOME/qfusion/builds
```

## 2. debian8 Dockerfile
```
FROM debian:jessie
MAINTAINER Victor Luchits <vluchits@gmail.com>
COPY qfusion-dev_0.2_all.deb /opt/
RUN apt-get update && apt-get install -y \
    gdebi-core \
    git \
    sudo && \
    gdebi -n /opt/qfusion-dev_0.2_all.deb
RUN groupadd -g 1066 buildbot && useradd -u 1066 -g 1066 -r -m buildbot
VOLUME /home/buildbot/tar_gz
USER buildbot
RUN sudo -u buildbot git clone https://github.com/Warsow/qfusion.git && \
    cd qfusion/source && \
    cmake -DQFUSION_TAR_GZ_OUTPUT_DIRECTORY=/home/buildbot/tar_gz .
```

## 3. debian8:i386 Dockerfile
```
FROM 32bit/debian:jessie
MAINTAINER Victor Luchits <vluchits@gmail.com>
COPY qfusion-dev_0.2_all.deb /opt/
RUN apt-get update && apt-get install -y \
    gdebi-core \
    git \
    sudo && \
    gdebi -n /opt/qfusion-dev_0.2_all.deb
RUN groupadd -g 1066 buildbot && useradd -u 1066 -g 1066 -r -m buildbot
VOLUME /home/buildbot/tar_gz
USER buildbot
RUN sudo -u buildbot git clone https://github.com/Warsow/qfusion.git && \
    cd qfusion/source && \
    cmake -DCMAKE_TOOLCHAIN_FILE=cmake/i386-linux-gnu.cmake -DQFUSION_TAR_GZ_OUTPUT_DIRECTORY=/home/buildbot/tar_gz .
```

## 4. debian8:win32-x86 Dockerfile
```
FROM 32bit/debian:jessie
MAINTAINER Victor Luchits <vluchits@gmail.com>
RUN apt-get update && apt-get install -y \
    cmake \
    git \
    mingw-w64 \
    sudo
RUN groupadd -g 1066 buildbot && useradd -u 1066 -g 1066 -r -m buildbot
VOLUME /home/buildbot/tar_gz
USER buildbot
RUN sudo -u buildbot git clone https://github.com/Warsow/qfusion.git && \
    cd qfusion/source && \
    cmake -DCMAKE_TOOLCHAIN_FILE=cmake/i686-mingw.cmake -DCMAKE_C_FLAGS=-m32 -DCMAKE_CXX_FLAGS=-m32 -DQFUSION_TAR_GZ_OUTPUT_DIRECTORY=/home/buildbot/tar_gz .
```

## 5. debian8:win32-x86_64 Dockerfile
```
FROM debian:jessie
MAINTAINER Victor Luchits <vluchits@gmail.com>
RUN apt-get update && apt-get install -y \
    cmake \
    git \
    mingw-w64 \
    sudo
RUN groupadd -g 1066 buildbot && useradd -u 1066 -g 1066 -r -m buildbot
VOLUME /home/buildbot/tar_gz
USER buildbot
RUN sudo -u buildbot git clone https://github.com/Warsow/qfusion.git && \
    cd qfusion/source && \
    cmake -DCMAKE_TOOLCHAIN_FILE=cmake/x64_64-mingw.cmake -DQFUSION_TAR_GZ_OUTPUT_DIRECTORY=/home/buildbot/tar_gz .
```

## 6. command
```
docker run -i -t -v $HOME/qfusion/builds:/home/buildbot/tar_gz -w /home/buildbot/qfusion/source warsow/qfusion-arch /bin/bash -c "make && make tar_gz"
```