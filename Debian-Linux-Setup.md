This guide is designed for Ubuntu 18.04 and 20.04 LTS.

1. Run the following commands in a terminal:
    ```
    sudo apt-get install python3 python3-pip scons git
    sudo apt-get --no-install-recommends install doxygen
    sudo apt-get install openocd
    sudo apt-get install gcc build-essential libboost-all-dev
    pip3 install scons==3.1.2 lbuild pyelftools
    ```
1. Add lbuild to your path:
    - Open `~/.bashrc` with a text editor.
    - Scroll down to the end of the file and type this:
        ```
        PATH="$HOME/.local/bin:$PATH"
        export PATH
        ```
    - Save the new updates.
1. Download and untar the [latest
   version](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads)
   of the arm-none-eabi toolchain.
1. Add the new compiler and tools to your PATH so they're accessible in every terminal.

   Run the following command, replacing `path/to/gcc-arm-none-eabi-9-2020-q2-update` with your own path to the
   toolchain.

   ```
   echo  'export PATH="path/to/gcc-arm-none-eabi-9-2020-q2-update/bin:$HOME/.local/bin:$PATH:$PATH"' >> ~/.bashrc
   ```

1. If running on Ubuntu 18.04 LTS, an additional step must be taken to ensure Python 3 is used.
   Run the following command:
   ```
   echo 'alias scons="/usr/bin/env python3 $(which scons)"' >> ~/.bashrc
   ```
1. Download and compile the latest version of openocd (`apt-get install openocd` is insufficient).

   Run the following commands:

   ```
   git clone https://github.com/ntfreak/openocd.git
   cd openocd
   ./bootstrap
   ./configure
   make
   sudo make  install
   ```

1. Install the ST-Link V2 driver. This is done through the terminal. The following instructions
   were taken and partially modified from [this
   site](https://freeelectron.ro/installing-st-link-v2-to-flash-stm32-targets-on-linux/).
   ```
   sudo apt-get install git make cmake libusb-1.0-0-dev
   sudo apt-get install gcc build-essential
   cd
   mkdir stm32
   cd stm32
   git clone https://github.com/texane/stlink
   cd stlink
   cmake .
   make
   sudo make install
   cd bin
   sudo cp st-* /usr/local/bin
   cd ..
   sudo cp config/udev/rules.d/49-stlinkv* /etc/udev/rules.d/ 
   sudo udevadm control --reload
   ```
1. Download and install [VSCode](https://code.visualstudio.com/download).

1. Visit the README of the repo you are working in to find next steps. You'll want to:
   - Clone your repository
   - Build the project and run the tests to confirm your environment is set up correctly
