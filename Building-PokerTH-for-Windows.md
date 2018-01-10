Executable is built under a Linux system, using a cross-compiler, MXE (M cross environment): http://mxe.cc/

Remarks: 
* Building a release for Windows is a VERY LONG PROCESS. It can easily take over 2h., mostly because of MXE installation and building. 
* This guide describes only how to build a client version. Server version is only built for Linux. 

## Get and build MXE 
Install requirements for MXE... http://mxe.cc/#requirements

For Debian and derivatives (such as Ubuntu):

```
$ sudo apt-get install \     
autoconf automake autopoint bash bison bzip2 flex gettext\
git g++ gperf intltool libffi-dev libgdk-pixbuf2.0-dev \
libtool libltdl-dev libssl-dev libxml-parser-perl make \
openssl p7zip-full patch perl pkg-config python ruby scons \
sed unzip wget xz-utils
```

On 64-bit Debian: 

```
$ sudo apt-get install g++-multilib libc6-dev-i386
```


On Debian 8 or Ubuntu 14.10 (or later)

```
$ sudo apt-get install libtool-bin
```

Download MXE and build necessary packages

```
$ cd /opt
$ git clone https://github.com/mxe/mxe.git mingw ## ./mingw folder created
$ cd mingw
$ sudo make gcc 
$ sudo make qt ## takes a long time, over 1h 
$ sudo make qt5 ## optional, if you are going to build with QT5. It takes ever more time than qt. Be patient xD 
$ sudo make boost
$ sudo make curl
$ sudo make libgsasl
$ sudo make sdl_mixer
$ sudo make tinyxml
$ sudo make tinyxml2
$ sudo make libircclient
$ sudo make protobuf
```

## Get code
Same as version for [Linux](https://github.com/albmed/pokerth/wiki/Linux#get-code)

## (optional) re-compile .proto files
if you get compiler errors concerning protobuf you will have to re-compile the .proto files
```
/opt/mingw/usr/x86_64-pc-linux-gnu/bin/protoc -I=/path/to/pokerth/ --cpp_out=/path/to/pokerth/src/third_party/protobuf/ /path/to/pokerth/pokerth.proto /path/to/pokerth/chatcleaner.proto
```

## Compilation 
First add compiler into PATH variable. Paths might be different depending on your local system. Make sure that both protoc and qmake commands (from MXE) are within path. 

```
$ export PATH=/opt/mingw/usr/x86_64-unknown-linux-gnu/bin:/opt/mingw/usr/bin:$PATH
```

### If you want to use Qt-4

```
$ i686-w64-mingw32.static-qmake-qt4 CONFIG+="client" DEFINES+="BOOST_THREAD_USE_LIB" pokerth.pro  
$ make release
```

### If you want to use Qt-5 (highly recommended) 

```
$ i686-w64-mingw32.static-qmake-qt5 CONFIG+="client" DEFINES+="BOOST_THREAD_USE_LIB" pokerth.pro
$ make release
```

Binary is left in (./release/pokerth.exe) 

Remarks: 
* If game have to be run under Windows XP, it must be built using Qt4 command 
* For Windows Vista and above, Qt 5 is recommended. 

## Installation
Copy executable (binary) and ./pokerth/data in a Windows Folder. 
Run pokerth.exe 

## KNOWN BUGS 
Compilation error ends with a very strage error, probably because of MXE itselft. Nevertheless, executable is built and works as expected. 