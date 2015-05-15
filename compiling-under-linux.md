> **Note**: This guide was [adapted from the warsow wiki](http://www.warsow.net/wiki/CompilingOnLinux) and might be outdated

***

# 1. Compiling on Ubuntu 12.04 and 12.10

## 1.1. Download source code from this repository
Most easy option: use "download as .zip" button

## 1.2. Install dependencies
Copy and paste the following in a terminal window (you will need administrator rights)

```
sudo apt-get install build-essential zlib1g-dev libcurl4-openssl-dev libopenal-dev libxxf86vm-dev libxinerama-dev libxcb-xinerama0-dev libxrandr-dev libjpeg-dev libpng12-dev libvorbis-dev libsdl1.2-dev libfreetype6-dev libtheora-dev libxi-dev
```

## 1.3. Install gcc 4.6 (12.10 only)
> **Note**: this is probably outdated as the current code is likely compatible to newer gcc versions

```
sudo apt-get install gcc-4.6 g++-4.6
```

## 1.4. Compiling
* If you're using 12.04, typing 'make' in source dir should result in working binaries under release/<arch>/ directory
* If you're using 12.10, you need to change to gcc 4.6 instead of 4.7 (gcc 4.7 broke abi compatibility! Using gcc 4.7 not recommended with current release)
* Copy the compiled wsw_* and warsow* binaries together with libs/ directory over unified zip installation. Do not copy basewsw/*.so files

### 1.4.1. Setup alternative gcc version (12.10 only)
First install alternative versions:

```
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.7 20
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.6 10
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.7 20
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.6 10
sudo update-alternatives --install /usr/bin/cc cc /usr/bin/gcc 30
sudo update-alternatives --set cc /usr/bin/gcc
sudo update-alternatives --install /usr/bin/c++ c++ /usr/bin/g++ 30
sudo update-alternatives --set c++ /usr/bin/g++`
```

Now you can use following commands to swap between gcc 4.6 and 4.7 as needed:

```
sudo update-alternatives --config gcc
sudo update-alternatives --config g++
```
# 2. Compiling on Debian 8

## 2.1. Install dependencies
```
sudo apt-get install git gdebi-core
FILE=`mktemp`; wget "https://github.com/Warsow/qfusion/raw/master/debian/qfusion-dev_0.2_all.deb" -qO $FILE && sudo gdebi $FILE; rm $FILE
```

## 2.2. Clone git repository
```
git clone git@github.com:Warsow/qfusion.git
```

## 2.3. Run cmake
```
cd qfusion/source && cmake .
```

## 2.4. Run make
```
make
```

Select 4.6 for compiling qfusion.