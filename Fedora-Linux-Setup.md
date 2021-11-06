# Fedora Linux Setup

1. Install system dependencies as follows:
    ```
    sudo dnf install python pip scons git doxygen make automake gcc gcc-c++ stlink \ 
                openocd kernel-devel boost-devel python3-virtualenv \
                arm-none-eabi-gcc-cs arm-none-eabi-gcc-cs-c++
    ```

    Some users have reported requiring the `pyelftools` package to be installed globally as well. If
    using the "virtual environment" method described below, run the following before continuing:

    ```
    pip install pyelftools
    ```

1. (Optional) Set up a virtual environment

    Rather than installing Python packages globally (for the whole system or for a particular user), you may prefer to install them within a virtual environment to quarantine this project's dependencies. See [here](https://docs.python.org/3/tutorial/venv.html) for more details.

    - Run the following commands to create the virtual environment in your documents folder:
    ```
    cd ~/Documents
    virtualenv taproot_venv
    ```
    This will create a folder called `taproot_venv`. Inside of it are the files we need to "activate" our virtual environment -- this will change some variables so that certain binaries and libraries in our virtual enrironment are used instead of the system-level equivalents. If you are using bash or zsh, run:
    ```
    source taproot_venv/bin/activate
    ```
    If you are using the fish shell, run:
    ```
    source taproot_venv/bin/activate.fish
    ```
    You will need to activate the virtual environment every time you want to work with taproot. In order to deactivate the venv, regardless of what shell you are using, simply run `deactivate`.

1. Install more dependencies by running:
    ```
    pip install modm gdbgui lbuild pyelftools
    ```
1. Download and install [VSCode](https://code.visualstudio.com/download).
