# Building on iOS
*It's a bit ironic... that you use Procursus to build on Procursus.*

Building packages on iOS is fairly simple. Before starting, make sure you have decent amount of space on your device, and there are several dependencies that take up more storage that usual on minimal storage devices; have at least 16 GB.

## Installing dependencies
In order to install dependencies, you'll need to setup your device with Procursus. This can be done with jailbreaks that package Sileo (e.g Chimera, Odyssey, etc)

Then, you'll need to install all of Procursus dependencies. You can do so by downloading [this](https://gist.github.com/TheRealKeto/e2972c3be9226f7412fb107653dc7a34) control file, and packing it into a Debian package. If you'd like to use APT, the following command will get all of the dependencies for you.
```
$~ sudo apt install autoconf automake autopoint bison cmake docbook-xml docbook-xsl fakeroot flex gawk git gnupg groff ldid libtool make odcctools openssl patch pkg-config po4a python3 sed tar triehash wget xz-utils zstd
```

## Getting set up
Once your device is setup, install Git with your package manager, and clone the project to your device
```
$~ git clone --recursive https://github.com/ProcursusTeam/Procursus.git
```

As of 5/19/2021, you'll need to checkout the ``as2`` branch, as that is where most development is taking place. Your branches must be made from this development branch.

### Getting your SDKs
To build packages on Procursus, you will need two SDKs (iOS and macOS). Thankfully, there are public repositories which provide SDKs
- [xybp888/iOS-SDKs](https://github.com/xybp888/iOS-SDKs) for iOS SDKs
- [phracker/MacOSX-SDKs](https://github.com/phracker/MacOSX-SDKs) for macOS SDKs

Make sure to download an SDK from each linked repository (preferably the latest of each) using Git, and place them in ``/usr/share/SDKs``. You might want to exclude/remove the SDK version from the folder name, or else Procursus will not detect them. 

## Actually building
It's a bit of a hit and miss when it comes to building Procursus packages on iOS. However, the only documented variables you will need to set are the following
- ``MEMO_TARGET``: Type of architecture (e.g iphoneos-arm64 in most cases)
- ``MEMO_CFVER``: CoreFoundation version number (e.g 1500 for iOS 12, 1600 for iOS 13)

A package that should always compile after setting up Procursus is ``bash``. Like with other systems, packages, such as those that need ``golang``, ``python``, or ``nodejs`` might not compile; it's preferred that you switch to macOS if this is the case for you.

Congrats! You got through reading this entire page. Now, go on and make your own contributions to Procursus! 