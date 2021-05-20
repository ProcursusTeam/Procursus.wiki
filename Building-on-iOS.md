Building packages on iOS is fairly simple. Make sure you have a decent amount of space on your device.

This guide assumes that your device is setup with Procursus already.

1. Install dependencies

    Note that some dependencies will take more space than usual after installation

    You can install dependencies with your prefered package manger or with APT

        $ sudo apt install autoconf automake autopoint bison cmake docbook-xml docbook-xsl dsymutil fakeroot flex gawk git gnupg groff ldid libtool make ncurses-bin odcctools openssl patch pkg-config po4a python3 sed tar triehash wget xz-utils zstd

2. Download SDKs

    An iOS and macOS SDK are needed for building Procursus packages. Use the repositories below to get what you need.

    - [xybp888/iOS-SDKs](https://github.com/xybp888/iOS-SDKs) for iOS SDKs
    - [phracker/MacOSX-SDKs](https://github.com/phracker/MacOSX-SDKs) for macOS SDKs

    After, rename each SDK to **exclude** the version #, and place it inside ``/usr/share/SDKs``

3. Clone the Procursus project

        $ git clone --recursive https://github.com/ProcursusTeam/Procursus.git

    As of 5/19/2021, you're required to use the ``as2`` branch over ``master``

        $ git checkout as2
    
4. Build!

    Building packages require two variables to be specified
    
    - ``MEMO_TARGET``: Architecture target for packages (e.g ``iphoneos-arm64``)
    - ``MEMO_CFVER``: CoreFoundation version # (e.g 1700 for iOS 14)

    Building on iOS is a bit of a hit and miss. To test building, attempt to build ``bash``

        $ make bash-package [OPTIONS]
    
    Like other systems, there are packages that will not build. More specifically, packages that depend on Go, Python, or NodeJS tend to not build for other platforms. Switch to a macOS system if this is the case for you.

Congrats! You got through reading this entire page. Now you're set to make your own contributions to Procursus
