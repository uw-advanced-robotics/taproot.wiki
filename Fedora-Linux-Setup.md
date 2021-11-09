# Fedora Linux Setup

1. Install system dependencies as follows:
    ```
    sudo dnf install python pip scons git doxygen make automake gcc gcc-c++ stlink \ 
                openocd kernel-devel boost-devel python3-virtualenv \
                arm-none-eabi-gcc-cs arm-none-eabi-gcc-cs-c++
    ```

1. Download and install [VSCode](https://code.visualstudio.com/download).

Visit the README of the repo you are working in to find next steps. You'll want to:
- Clone your repository
- Build the project and run the tests to confirm your environment is set up correctly
