## Introduction
This little guide describes how to compile and build PokerTH 1.1.X across different platforms and targets (server & client) 
### Conventions:
* Commands are marked with "$" at the beginning of the line, which only means terminal prompt. Don't type "$" key! ;) 

### Compilation:
* Currently, PokerTH admits c++11 compilation mode, which IMHO I'd would always use it. However, this guide does not use it, by default. To make it compile using c++11 mode, just add to CONFIG variable while running qmake (ie: qmake <OPTIONS> CONFIG+="c++11 [OPTIONS]" [...])
(GCC 6.X uses c++14 mode, by default, so it's not necessary to alter CONFIG variable)

[Linux](https://github.com/pokerth/pokerth/wiki/Building-PokerTH-for-Linux) | [Windows](https://github.com/pokerth/pokerth/wiki/Building-PokerTH-for-Windows) | [Android](https://github.com/pokerth/pokerth/wiki/Building-PokerTH-for-Android) | [MacOS](https://github.com/pokerth/pokerth/wiki/Building-PokerTH-for-MacOS)
