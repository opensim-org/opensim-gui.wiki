# Build Instructions

* [Windows](https://github.com/opensim-org/opensim-gui/wiki/_new#windows)
  * [Build Instructions](https://github.com/opensim-org/opensim-gui/wiki/_new#build-instructions-1)
  * [Troubleshooting](https://github.com/opensim-org/opensim-gui/wiki/_new#troubleshooting)
* [Linux (Ubuntu)](https://github.com/opensim-org/opensim-gui/wiki/_new#linux-ubuntu)
  * [Build Instructions](https://github.com/opensim-org/opensim-gui/wiki/_new#build-instructions-2)
  * [Troubleshooting](https://github.com/opensim-org/opensim-gui/wiki/_new#troubleshooting-1)
* Mac (Upcoming)

# Windows

Note: Tested on Windows 10 and Windows 11.

## Build Instructions:

1. Download the build script from [here](https://gist.github.com/AlbertoCasasOrtiz/f54a321faf2a4f2a04fb99e5d579a6f0).

2. Open Windows PowerShell as Administrator and execute the script as follows:

    `& 'opensim-windows-build-script.ps1'`

3. Wait until the building process has finished.

## Troubleshooting:

1. **Running scripts is disabled on the system:**

    * Error message:

      `&: File <path-to-script> cannot be loaded because running scripts is disabled on this system. For more information, see about_Execution_Policies at https://go.microsoft.com/fwlink/?LinkID=135170.`

    * Solution (more details on [this](https://stackoverflow.com/a/26955050/12928292) link):

        In PowerShell, as Administrator, you can allow execution of scripts with the following command

          Set-ExecutionPolicy Unrestricted -Scope CurrentUser

        Once you are done, you can set the policy back to default (Recommended):

          Set-ExecutionPpolicy Restricted -Scope CurrentUser

# Linux (Ubuntu)

Note: Tested on Ubuntu 18.04. These instructions should work for other distributions with some modifications (e.g., package manager, package names, etc).

## Build Instructions:

1. Download the build script from [here](https://gist.github.com/AlbertoCasasOrtiz/6e4dce4cb8448e4989e33dae741df948).

2. Open terminal and execute the script as follows:

    `./opensim-linux-build-script.sh`

5. Wait until the building process has finished.

## Troubleshooting:

1. **Permission denied:**

    * **Error message**:

          bash: ./opensim-linux-build-script.sh: Permission denied

    * **Solution**: Grant execution permission to the script:

          chmod 777 opensim-linux-build-script.sh

2. **Failed to load libraries when starting opensim after build:**

    * **Error message**:

          Error: While executing opensim once installed: Failed to load one or more dynamic libraries for OpenSim.
          java.langUnsatisfiedLinkError: /opt/opensim-gui/sdk/lib/libosimJavaJNI.so: libadolc.so.2: cannot open shared object file: No such file or directory.

    * **Solution**:

      Add the following two lines to the beginning of the file: `/opt/opensim-gui/bin/opensim`.

          export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/<user>/opensim-workspace/opensim-core-dependencies/adol-c/lib64
          export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/<user>/opensim-workspace/opensim-core-dependencies/ipopt/lib