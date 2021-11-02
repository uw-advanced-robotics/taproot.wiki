1. Download/install the following tools:
   - **Python 3.8 or greater**

     Note: **Do not** use Python 3.10. Many packages lack pre-built binaries for it.

     Check **Add Python 3.X to PATH**.

     Official download: https://www.python.org/downloads/
  
   - **git**
   
     Official download: https://git-scm.com/downloads
 
   - **Visual Studio Code**
   
     Official download: https://code.visualstudio.com/download
 
   - **ARM GNU toolchain with gdb.**
   
     When the installation finishes, make sure to check "Add path to environment variable".
   
     Official download: https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads
   
     Select the win32 `.exe` ending in `-win32.exe`, e.g. `gcc-arm-none-eabi-10-2020-q4-major-win32.exe`.
   
   - **OpenOCD**
   
     Official download: https://github.com/xpack-dev-tools/openocd-xpack/releases/
   
     Select the x64 Windows version ending in `-win32-x64.zip`, e.g. `xpack-openocd-0.10.0-15-win32-x64.zip`.
   
     Unzip it to a known location. Then:
     - Open _Start_ and search for "environment" to find "Edit the system environment variables". Click "Environment Variables...".
     - Double-click `Path` under the "User variables for &lt;Username&gt;"
 
       <details>
       <summary>Click to see screenshot</summary>
        <img src="uploads/windows_path_environment_var.jpg" height="500px">
       </details>
     - Click "New" and paste in the absolute path to the `bin` folder you downloaded, e.g. `C:\tools\xpack-openocd-0.10.0-15\bin`
 
       <details>
       <summary>Click to see screenshot</summary>
        <img src="uploads/windows_env_var_new_button.jpg" height="500px">
       </details>
 
       <details>
       <summary>Click to see screenshot</summary>
        <img src="uploads/windows_env_var_new_path_entry.jpg" height="500px">
       </details>
     - Click "Ok" twice
   
   - **ST-Link Driver**
   
     Official download: http://www.st.com/en/embedded-software/stsw-link009.html
   
     Google Drive mirror (currently private to ARUW): https://drive.google.com/file/d/1m4dv3zL_lruf89O9ft9EJCFlwj8BoZne/view?usp=sharing
   
     The "Google Drive mirror" should be preferred when possible due to ST's sign-up requirement.
 
   - (Optional)  **J-Link driver, Ozone, and J-Scope**
 
     The J-Link provides enhanced debugging capabilities, including graphing live data.
     This software is only needed if you plan on using a J-Link for development and debugging.
 
     Official download: https://www.segger.com/downloads/jlink/#J-LinkSoftwareAndDocumentationPack
 
   - (Optional) **Windows Terminal**

     This is entirely unnecessary, but makes it much more pleasant to use Command Prompt and/or
     PowerShell.

     Official download: https://docs.microsoft.com/en-us/windows/terminal/install

1. Open a PowerShell terminal for the following steps.

1. Create a directory to work in (for our team, we recommend `aruw-mcb-workspace`):

   ```
   mkdir aruw-mcb-workspace
   cd aruw-mcb-workspace
   ```

1. Create a virtualenv for our tools.

   ```
   pip3 install pipenv
   # Note: this is context-sensitive. Your working directory determines the config file location and name. We suggest you use a "workspace" directory.
   # Older scons version avoids error in 4.2.0: "AttributeError: 'SConsEnvironment' object has no attribute 'has_key'"
   # TODO: identify specific lbuild version
   pipenv install scons==3.1.2 lbuild pyelftools pywin32
   pipenv shell
   ```

1. Clone the project you're working in. `aruw-mcb` below is ARUW's controls code;
   `taproot-template-project`, `taproot-examples`, and other Taproot-based projects should also
   work.

   ```
   git clone --recursive https://gitlab.com/aruw/controls/aruw-mcb.git
   cd aruw-mcb/aruw-mcb-project
   ```

   _If you forget the `--recursive`, run: `git submodule update --init --recursive`._

1. Verify that the project builds:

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
PS C:\Users\User> cd .\aruw-mcb-workspace\
PS C:\Users\User\aruw-mcb-workspace> pipenv shell
Launching subshell in virtual environment...
Windows PowerShell
Copyright (C) Microsoft Corporation. All rights reserved.

PS C:\Users\User\aruw-mcb-workspace>
```

You have now reactivated the "virtual environment" we created earlier. Commands like `scons` and `lbuild` which you need for Taproot development are only available when inside it.

## VSCode setup guide

TODO. Not updated.

1. Open the `taproot` folder in VSCode. The first time you try to open this folder, you can start
   VSCode, then in the "Welcome" page, under the "Start" menu, find "Open folder...". 
2. When you open up the folder, VSCode should prompt you to install the recommended extensions.
   Click "install recommended extensions". You should now have the "C/C++", "Cortex-Debug", and
   "aruw robot chooser" extensions.
    - If you do not, in extensions: marketplace (to open, type
      <kbd>Ctrl</kbd>+<kbd>shift</kbd>+<kbd>X</kbd>), search "@recommended" and install all under
      "WORKSPACE RECOMMENDED".
3. For VSCode intellisense to work properly, you need to add your compiler path to the .vscode
   project folder. To do so, type <kbd>ctrl</kbd>+<kbd>P</kbd>, type `>c/c++ edit configurations
   (JSON)`, and hit enter. This will generate a `c_cpp_properties.json` file with some default
   settings. Replace the contents of this file with the below json. Edit the "compilerPath" setting
   so it matches the example below. In particular, the "compilerPath" option should be the absolute
   path name to your version of `arm-none-eabi-gcc.exe` that you just installed above, which will be
   located in the arm-gcc-toolchain's `/bin` folder.
```json
{
    "configurations": [
        {
            "name": "Win32",
            "compilerPath": "C:/path/to/bin/arm-none-eabi-gcc.exe"
        }
    ],
    "version": 4
}
```
