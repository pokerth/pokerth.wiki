This step by step tutorial will help you create a **win32 release of the latest PokerTH development build**, under Ubuntu 64 bits.  
To accomplish this task, [mingw](http://www.mingw.org/) is used.

First of all, read carrefully this howto:  
https://github.com/pokerth/pokerth/blob/master/docs/build_mingw_windows.txt

In the following tutorial, replace "user01" by your own username.  

***
**1) In a terminal, I downloaded the pre-requiries:**  
> sudo aptitude install -R autoconf automake bash bison bzip2 cmake flex g++ intltool make sed libtool openssl libssl-dev libxml-parser-perl patch perl pkg-config scons unzip wget xz-utils yasm  

> sudo aptitude install -R g++-multilib

> sudo apt-get install mercurial

> sudo apt-get install subversion

***
**2) Then I went to /opt/ and downloaded the latest development release of mingw with this command:**
> hg clone http://hg.savannah.nongnu.org/hgweb/mingw-cross-env mingw

(and a "/opt/mingw" folder has been created)

***
**3) Within /opt/mingw, I ran:**
> su -

_(to become root)_

> make gcc

_(it took 0h10)_

> make qt

_(it took 1h10)_

> make boost

_(it took 0h10)_

> make curl

_(it took 0h05)_

> make libgsasl

_(it took 0h03)_

> make sdl_mixer

_(it took 0h05)_

> make tinyxml

_(it took 0h01)_

***
**4) I edited the file .profile in my user folder and added this line at the bottom:**
> PATH="/opt/mingw/usr/bin:$PATH"

***
**5) To download the latest source code, within /home/user01/, I ran:**
> git clone http://github.com/pokerth/pokerth.git

(it created a new folder "pokerth")

***
**6) Then:**
> cd /home/user01/pokerth/

> /opt/mingw/usr/bin/./i686-pc-mingw32-qmake DEFINES+=BOOST_THREAD_USE_LIB /home/user01/pokerth/pokerth.pro

> export PATH="/opt/mingw/usr/bin:$PATH"

> make release

***

At this step, you should have compiled the latest development build of PokerTH (for Windows 32 bits), under a Linux system.  
And in the future, if you want to compile another build, just redo the steps 5 and 6.  