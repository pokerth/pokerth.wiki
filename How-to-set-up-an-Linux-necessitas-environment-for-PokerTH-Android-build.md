## Install necessitas
See: [necessitas SDK install wiki](http://community.kde.org/Necessitas/InstallSDK#Installing_on_Linux)

## Install cmoss
git clone git://github.com/lotodore/cmoss.git
in build-droid die build-all.sh editieren
diese Zeilen ändern:
ANDROID_API_LEVEL="8"
ARM_TARGET="armv5"
die Zeilen (bzw. Skriptaufrufe) UNTERHALB von
´# Build tinyxml
${TOPDIR}/build-droid/build-tinyxml.sh > "${LOGPATH}-tinyxml.log"´

bis ´# Remove junk´ entfernen (sind broken leider, weil der maintainer immer nur unter mac
testet) Dann:
./build-all.sh /your/path/to/necessitas/android-ndk-r6b/
(mit eurem necessitas pfad)
und dann unter cmoss/bin/droid/lib/armv5
rm -f *.so
rm -f *.la

## qmake command additions for Android build
CONFIG+=gui_800x480 PREFIX+=/your/path/to/necessitas/cmoss/bin/droid