## 1. Prerequisites
[Install docker](https://docs.docker.com/installation/ubuntulinux/)

Add your unix user to the [docker group](https://docs.docker.com/installation/ubuntulinux/#create-a-docker-group)

Clone qfusion git repository

Create unix user for our buildbot on the host machine:
```
sudo groupadd -g 1066 buildbot
sudo useradd -u 1066 -g 1066 -r -m buildbot
```

Add your unix user to the buildbot group (you may need to relogin afterwards):

```
sudo usermod -G buildbot -a <username>
```

Create an output directory for the buildbot. This directory can be anywhere as long as its writable by unix user or group 1066.

```
mkdir -p $HOME/qfusion/builds
chown :buildbot $HOME/qfusion/builds
chmod 0775 $HOME/qfusion/builds
```

## 2. Creating Docker images

The following commands are supposed to be run in qfusion git repository root.

x86_64
```
cd docker/x86_64
cp -f ../../qfusion-dev_0.2_all.deb .
docker build -t warsow/qfusion-x86_64:v02 .
```

x86
```
cd docker/x86
cp -f ../../qfusion-dev_0.2_all.deb .
docker build -t warsow/qfusion-x86:v02 .
```

win32_x86_64
```
cd docker/win32_x86_64
cp -f ../../qfusion-dev_0.2_all.deb .
docker build -t warsow/qfusion-win32_x86_64:v02 .
```

win32_x86
```
cd docker/win32_x86
cp -f ../../qfusion-dev_0.2_all.deb .
docker build -t warsow/qfusion-win32_x86:v02 .
```

## 3. Compilation

x86_64
```
docker run -i -t -v $HOME/qfusion/builds:/home/buildbot/tar_gz -w /home/buildbot/qfusion/source warsow/qfusion-x86_64 /bin/bash -c "git pull && make && make tar_gz"
```

x86
```
docker run -i -t -v $HOME/qfusion/builds:/home/buildbot/tar_gz -w /home/buildbot/qfusion/source warsow/qfusion-x86 /bin/bash -c "git pull && make && make tar_gz"
```

win32_x86_64
```
docker run -i -t -v $HOME/qfusion/builds:/home/buildbot/tar_gz -w /home/buildbot/qfusion/source warsow/qfusion-win32_x86_64 /bin/bash -c "git pull && make && make tar_gz"
```

win32_x86
```
docker run -i -t -v $HOME/qfusion/builds:/home/buildbot/tar_gz -w /home/buildbot/qfusion/source warsow/qfusion-win32_x86 /bin/bash -c "git pull && make && make tar_gz"
```