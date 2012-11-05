## Install necessitas
See: [necessitas SDK install wiki](http://community.kde.org/Necessitas/InstallSDK#Installing_on_Linux)

## Install cmoss
`git clone git://github.com/lotodore/cmoss.git`

edit the file build-all.sh in build-droid/  
```
ANDROID_API_LEVEL="8"  
ARM_TARGET="armv5"
```
remove the lines BELOW:  
```
# Build protobuf
${TOPDIR}/build-droid/build-protobuf.sh > "${LOGPATH}-protobuf.log"
```
up to `# Remove junk`

After this do:  
`./build-all.sh /your/path/to/necessitas/android-ndk-r6b/`  
(At the end of the script, there will be a link error, but it should say '**** Android c/c++ open source build completed ****')

Next step in cmoss/bin/droid/lib/armv5  
```
rm -f *.so
rm -f *.la
```

## check out pokerth sources
git clone https://github.com/pokerth/pokerth.git pokerth-android-src/

## qmake command additions for Android build
CONFIG+=gui_800x480 PREFIX+=/your/path/to/necessitas/cmoss/bin/droid