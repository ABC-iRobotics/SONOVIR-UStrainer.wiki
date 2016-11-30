# Installing on Linux:

Install 3DSlicer binaries from: http://download.slicer.org

## Install Plus
(these instructions are close to similar to the ones found on the Plus website at: https://app.assembla.com/spaces/plus/wiki/Linux_and_MacOS_Build_Instructions )
### Prerequisites
1. gcc (should be installed with linux)
    
    sudo apt install gcc - should be installed by default
    
2. cmake (+ GUI)

    sudo apt install cmake
    sudo apt install cmake-qt-gui

3. subversion (+ GUI) 

    sudo apt install subversion
    sudo apt install svn-workbench

4. git (+ GUI)

    sudo apt install git
    sudo apt install git-cola

5. vtk dependencies (if not installed previously, gets downloaded during Plus build)

    apt-get install build-essential
    apt-get build-dep vtk

6. qt -Nightly version needs Qt5 it can be downloaded from: https://www.qt.io/download-open-source/ ) 

    sudo apt install libqt4-dev      ## for previous releases, nightly is highly recommended!
    sudo apt install libqtwebkit-dev ## for previous releases, nightly is highly recommended!

## Build Instructions 

1 Check out the PlusBuild folder from the Plus SVN repository in 
\home\username\devel\PlusBuild. This directory will be referred to as <PlusBuild>.
    svn checkout https://subversion.assembla.com/svn/plus/branches/Plus-2.0/PlusBuild ## for stable release
    svn checkout https://subversion.assembla.com/svn/plus/trunk/PlusBuild ## for nightlly

Configure the PlusBuild project with CMake. Recommended binary build directory location: \home\username\devel\PlusBuild-bin.  This directory will be referred to as <Plus-bin>.
Specify a generator
 "Unix Makefiles"
"Eclipse CDT - Unix Makefiles"
Enter subversion, git, and qt library locations if they are not detected automatically.
Qt entry should read as /some/qt-install-dir/bin/qmake
Disable all hardware devices, there are no Linux drivers for hardware (consider writing the hardware vendors to request Linux drivers!)
Optional: set advanced build options
If you want to use a specific Plus revision then set it in the PLUS_SVN_REVISION at the default (0) to use the latest version. 
If you want to build a Slicer loadable module using Plus then turn on PLUSBUILD_USE_3DSlicer option and set the PLUSBUILD_SLICER_BIN_DIRECTORY to your 3D Slicer binary folder.
Generate the PlusBuild project with CMake.
Build Plus
change directory to <Plus-bin>
make
          9. you might encounter the following errors:
                        1. "GLintptr has not been declared" error
                                 Solution: In the vtkxOpenGLRenderWindow.cxx uncomment "#define GLX_GLXEXT_LEGACY "
                        2. "Dunno about this gcc" error from Modules/ThirdParty/VNL/src/vxl/vcl/vcl_compiler.h
                                 Solution: see this Patch file.
                        3. Regarding "vtkPlusConfig.cxx" error add #include "unistd.h" at the top.
