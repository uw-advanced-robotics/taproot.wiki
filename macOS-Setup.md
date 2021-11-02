The below instructions have been tested on macOS Catalina 10.15.7 on an x86 processor as well as macOS Big Sur on Apple M1.

## One-time setup

Install Homebrew:

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew update
```

Install various system-level dependencies:

```
# install general tools
brew install python3 git

# install ARM (target device) toolchain and tools
brew tap osx-cross/arm
brew install arm-gcc-bin
brew install openocd --HEAD

# install host gcc compiler and boost lib for tests
brew install boost gcc cmake
```

Create a directory to work in (for our team, we recommend `aruw-mcb-workspace`):

```
mkdir aruw-mcb-workspace
cd aruw-mcb-workspace
```

Build and install googletest:

```
git clone --branch release-1.10.0 https://github.com/google/googletest.git
cd googletest
mkdir build
cd build
cmake -DCMAKE_CXX_COMPILER=g++-11 -DCMAKE_C_COMPILER=gcc-11 ../
make
sudo make install
cd ../../ # Do not forget this step
```

Set up a Python virtual environment to work in:
```
sudo pip3 install pipenv
# Note: this is context-sensitive. Your working directory determines the config file location and name. We suggest you use a "workspace" directory.
# Older scons version avoids error in 4.2.0: "AttributeError: 'SConsEnvironment' object has no attribute 'has_key'"
# TODO: identify specific lbuild version
pipenv install scons==3.1.2 lbuild pyelftools
pipenv shell
```

Clone the project you're working in. `aruw-mcb` below is ARUW's controls code; `taproot-template-project`, `taproot-examples`, and other Taproot-based projects should also work.

```
git clone --recursive https://gitlab.com/aruw/controls/aruw-mcb.git
cd aruw-mcb/aruw-mcb-project
```


_If you forget the `--recursive`, run: `git submodule update --init --recursive`._

> **Temporary step: hotwire Taproot test environment to target macOS**
>
> Edit `taproot/modm_project_files/sim-modm/project.xml.in` to replace `hosted-linux` with `hosted-darwin`. Then run `lbuild build` in your project.
>
> It will make a handful of small changes to files in your project. Keep these around locally, but _do not_ commit them to your git repository. You can freely reset this or 

Verify that the project builds:
```
scons build
scons run-tests
```

## Returning to your workspace environment

To be able to build Taproot projects, you will need to do the below **every time** you open a new terminal.

```
# enter your workspace directory, with the name you chose originally
cd ~/aruw-mcb-workspace
# start a shell for this workspace
pipenv shell
```

It should look like the following:

```
aruw@my-mac ~ % cd aruw-mcb-workspace
aruw@my-mac aruw-mcb-workspace % pipenv shell
Launching subshell in virtual environment...
[...]
(aruw-mcb-workspace) aruw@my-mac aruw-mcb-workspace %
```

Note the `(aruw-mcb-workspace)` indicator before the prompt. This shows the Python "virtual environment" that is active -- this is the environment you just set up, and commands like `scons` and `lbuild` which you need for Taproot development are only available inside it.
