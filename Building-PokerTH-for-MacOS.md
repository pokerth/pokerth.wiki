This is not an easy process, anyway ... good luck ;) 

This howto refers to a pokerth client build on a fresh installed OSX 10.12 Sierra:

## Requirements 

* Install Xcode from AppStore and start it (SDL’s needed to be installed for qmake)  
Xcode command line tools have to be installed too - but you will be asked 1st time you try to use git command on command line/terminal in order to clone pokerth git-repository

* Download and Install qt5.9 from qt.io (you will need an account)
* Install HomeBrew:

    ```
    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    ```

* Install protobuf

    ```
    brew install protobuf
    ```

* Install boost 

    ```
    brew install boost
    ```

* Install tinyxml

    ```
    brew install tinyxml
    ``` 

* Install mysql++

    ```
    brew install mysql++
    ```

* Install openssl if not yet installed:

    ```
    brew install openssl
    ```

* Install gsasl.   
There is a known issue with the Mac build of gsasl - so you have to compile it by yourself from ftp://ftp.gnu.org/gnu/gsasl/ (e.g.:libgsasl-1.8.0.tar.gz), extract it and run next commands: 

    ```
    ./configure CC="gcc -arch x86_64 -mmacosx-version-min=10.12" --disable-gs2 --disable-gssapi
    make
    sudo make install
    ```

* Install SDL:
    1. Install 1.2.15 framework from https://www.libsdl.org/download-1.2.php. Any dmg Includes runtime binaries and dev #headers/files. Put the SDL.framework from the dmg file to the `/Library/Frameworks/` folder
    2. Install sdl_mixer1.2.15 framework from https://www.libsdl.org/projects/SDL_mixer/, and put the SDL_mixer.framework from the dmg into the `/Library/Frameworks/` folder

**Remarks:**
* In case your protobuf installed version differs from the one that protocol buffers has been compiled, your compilation will probably fail, due to outdated compiled proto files. In that case, re-generate proto files this way (ignore the warning about syntax as protobuf2 syntax will be used by default), replacing `/path/to/pokerth/` for your full path to pokerth: 

    ```
    protoc -I=/path/to/pokerth/ --cpp_out=/path/to/pokerth/src/third_party/protobuf/ /path/to/pokerth/pokerth.proto /path/to/pokerth/chatcleaner.proto
    ```

* if you get SDL/SDL_whatever file not found errors during compilation do the following: 
    + edit /Library/Frameworks/SDL_mixer.framework/Headers/SDL_mixer.h :
    + remove any "SDL/" path from includes (beware: at the end of the file is a last include) 
* if you get an error during compilation about missing symbols for x86_64 architecture related to sdl, it might be necessary to do the following:
    + open the downloaded sdl dmg file again,
    + check devel-lite folder and copy `SDLmain.h` and `SDLmain.m` to `/Library/Frameworks/SDL.framework/Headers/` replacing the original `SDLmain.h`

## Get code
Same as version for [Linux](https://github.com/pokerth/pokerth/wiki/Building-PokerTH-for-Linux#get-code)

## Compilation
Before building, change Mac OS deployment target in every .pro file to your current OSX version (just search for the string ‘QMAKE_MACOSX_DEPLOYMENT_TARGET’ in every .pro file - for Sierra it’s 10.12):
QMAKE_MACOSX_DEPLOYMENT_TARGET = 10.12

``` 
/Users/$USER/Qt/5.9/clang_64/bin/qmake CONFIG+="client mac" pokerth.pro
make
```

Execute the batch script `mac_post_make.sh` for integrating the necessary qt frameworks to the binary - check if `QT_FW_PATH` and `QT_PLUGIN_PATH` match with your downloaded qt version from qt.io (for me it's `/Users/$USER/Qt/5.9/.....`) - then execute it:

```
sh mac_post_make.sh
```

That’s it - you should now be able to double-click on `pokerth.app` in your pokerth folder and the client should start.
