Building on GNU Linux is possible with [cctools-port](https://github.com/tpoechtrager/cctools-port).

While there's no specific Linux distro that you should use, it's recommended that you use a fairly known distro.

The easiest way to setup Procursus on any Linux distro is by using [this script](https://gist.github.com/1Conan/4347fd5f604cfe6116f7acb0237ef155). Download it on your system and run it on your shell.

    $ bash procursus-utils.sh
    $ source procursus-utils.sh

This script will setup everything needed for Procursus (e.g SDK, toolchain, dependencies, etc). If, for whatever reason, the script doesn't work for you, follow the steps below.

1. Install dependencies and download the Procurus project

    Most packages you'll need should be available through APT (or other package manager).

    Once you have dependencies installed, download the Procursus project. As of 5/19/21, you're required to use the ``as2`` branch over ``master``

        $ git clone --recursive https://github.com/ProcursusTeam/Procursus.git
        $ cd Procursus && git checkout as2

2. Download your iOS SDK

    Unlike other build systems, your iOS SDK needs "surgery". It's prefered that you get an SDK for iOS 13 or above.

    Once you get your desired SDK, you'll need to add C++ standard libaries to it

        $ TEMPSDKFOLDER=$(mktemp -d)
        $ mkdir $TEMPSDKFOLDER/tmp
        $ wget https://github.com/okanon/iPhoneOS.sdk/releases/download/v0.0.1/iPhoneOS13.2.sdk.tar.gz -O $TEMPSDKFOLDER/iOSSDK.tar.gz
        $ tar -xf $TEMPSDKFOLDER/iOSSDK.tar.gz -C $TEMPSDKFOLDER/tmp
        $ wget https://cdn.discordapp.com/attachments/688121419980341282/725234834024431686/c.zip -O $TEMPSDKFOLDER/iOSC.zip
        $ unzip -o $TEMPSDKFOLDER/iOSC.zip -d $TEMPSDKFOLDER/tmp/iPhoneOS13.2.sdk/usr/include
        (
        cd $TEMPSDKFOLDER/tmp/
        tar caf ~/iPhoneOS13.2.sdk.tar.xz iPhoneOS13.2.sdk
        )
        $ rm -Rf $TEMPSDKFOLDER

    If you'd like to use a different SDK, you'll need to specify the PATH of the SDK through ``TARGET_SYSROOT``.

3. Setup cctools-port and build an iOS toolchain

        $ git clone --recursive https://github.com/tpoechtrager/cctools-port
    
    You should edit ``TRIPLE`` in ``build.sh`` (line 90) to ``aarch64-apple-darwin``, or whatever toolchain you want to build. It's recommended that you "remove the 11 from Darwin"

        $ cd cctools-port/usage_examples/ios_toolchain
        $ sed -i 's/arm-apple-darwin11/aarch64-apple-darwin/g' build.sh

    After, you can run ``build.sh`` by specifying your SDK path

        $ ./build.sh [SDK] arm64

4. Add your created toolchain to PATH

    This step makes it easier for Procursus to use tools from the created toolchain. It's recommended that you move your created toolchain to your home folder

    The toolchain created is within the "target" folder.

        $ mv target ~/cctools

    You can then add the new path (``~/cctools``) to your shell's configuration profile (e.g ``.profile``, ``.bashrc``, ``.zshrc``)

        if [ -d "$HOME/cctools" ]; then
            PATH="$HOME/cctools/bin:$PATH"
        fi

    Make sure to reload your config file or relogin to a new shell

5. Get your macOS SDK

    Unlike your iOS SDK, you can just download a macOS SDK from [phracker/MacOSX-SDKs](https://github.com/phracker/MacOSX-SDKs), extract it, and move it to ``~/cctools/SDK/``

    It's recommended that you use the latest available SDK in the repository above

        $ wget https://github.com/phracker/MacOSX-SDKs/releases/download/11.3/MacOSX11.3.sdk.tar.xz
        $ tar -xf MacOSX11.3.sdk.tar.xz -C ~/cctools/SDK/
        $ mv ~/cctools/SDK/MacOSX11.3.sdk ~/cctools/SDK/MacOSX.sdk
        $ rm MacOSX11.3.sdk.tar.xz

    If you'd like to use a different SDK, you'll need to specify the PATH of the SDK through ``MACOSX_SYSROOT``.

6. Build!

    To check whether you did everything correctly, attempt to build ``bash``

        $ make bash [OPTIONS]

    If the build is successful, congrats! You should now be able to compile packages from Procursus.

    Similar to other supported platforms, it's likely that some packages (particularly those that need Go, Python, and/or NodeJS) will fail to compile. You'll need a macOS build system if this is the case.

    If you find yourself needing a macOS build system, you can [setup macOS in a KVM](https://github.com/foxlet/macOS-Simple-KVM)

## Using Prebuilt Toolchains
Specifically for Debian Unstable and Buster, you can use prebuilt toolchains, which provide everything you need.

To install a prebuild toolchain

    $ curl -LO https://cameronkatri.com/cameronkatri.gpg
    $ sudo install -o root -g root cameronkatri.gpg /etc/apt/trusted.gpg.d/cameronkatri.gpg
    $ echo -e 'deb https://cameronkatri.com/debian $(lsb_release -cs) main\ndeb-src https://cameronkatri.com/debian $(lsb_release -cs) main' | sudo tee /etc/apt/sources.list.d/cameronkatri.list
    $ sudo apt update
    $ sudo apt install cctools-port ldid

After, download and setup your SDKs with the steps above, and go through the test of building ``bash``.
