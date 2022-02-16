# Table of contents
* [Building ISPC](https://github.com/ispc/ispc/wiki/ISPC-Development-Guide#building-ispc)
  * [Prerequisites](https://github.com/ispc/ispc/wiki/ISPC-Development-Guide#prerequisites)
  * [1. Building LLVM](https://github.com/ispc/ispc/wiki/ISPC-Development-Guide#1-building-llvm)
  * [2. Building ISPC](https://github.com/ispc/ispc/wiki/ISPC-Development-Guide#2-building-ispc)
    * [2.1 Building ISPC for CPU development](https://github.com/ispc/ispc/wiki/ISPC-Development-Guide#21-building-ispc-for-cpu-development)
    * [2.2 Building ISPC with cross OS compilation support](https://github.com/ispc/ispc/wiki/ISPC-Development-Guide#22-building-ispc-with-cross-os-compilation-support)
    * [2.3 Building ISPC with Xe support](https://github.com/ispc/ispc/wiki/ISPC-Development-Guide#23-building-ispc-with-xe-support)
    * [2.4 Building ISPC package with cross-compilation and Xe support](https://github.com/ispc/ispc/wiki/ISPC-Development-Guide#24-building-ispc-package-with-cross-compilation-abd-xe-support)

# Building ISPC

Building ISPC from the source is relatively straightforward.

You may use [docker files](https://github.com/ispc/ispc/tree/main/docker) as a reference on how to build LLVM and ISPC on different Linux systems.

## Prerequisites
* CMake 3.14 or later - http://www.cmake.org/cmake/resources/software.html/
* Python 3.0 or later - http://www.python.org/download/
* Bison 3.0 or later.  (Unfortunately, the version that ships with macOS is 2.3).  Bison can be downloaded from http://www.gnu.org/software/bison/ or installed via third-party package manager (for example, Cygwin package manager on Windows, HomeBrew on macOS). 
* Flex 2.6 or later.  (Run <tt>flex --version</tt> to check.)  Flex can be downloaded from http://flex.sourceforge.net/ (or use Cygwin on Windows, HomeBrew on macOS).
* GIT client to check out LLVM and ISPC sources accordingly. Make sure that <tt>git</tt> has access to the Internet, i.e. all proxy settings are in place.

Additionally, on Windows you need:
* Visual Studio 2019/Visual Studio 2019 Build Tools or later
* m4 macro processor. You can install it using the Cygwin package manager.
* GnuWin32 (for LLVM build) - [[http://gnuwin32.sourceforge.net/]];

## 1. Building LLVM 
First, install the LLVM headers and libraries and the clang compiler on your system. **For successful ISPC build LLVM must be built with proper flags**. Recommended way to build LLVM is to use <tt>alloy.py</tt> script from <tt>ispc</tt> repo. It passes all required flags depending on LLVM version and applies required patches. An alternative is to build it manually.

_Note: all examples below are using LLVM 12.0 version but you can use any supported LLVM version._

#### [Recommended] Building LLVM using alloy.py script:

* You need to set LLVM_HOME environment variable to the directory where your LLVM build will reside. It's also recommended to set ISPC_HOME environment variable to the path of ispc repository (i.e. where alloy.py is), but it's optional.
* Run the script: <tt>alloy.py -b --version=12.0</tt>. It will take about an hour on an average quad-core laptop. It is hardly recommended to use <tt>--selfbuild</tt> switch on Linux/Mac OS, it will ensure that both <tt>ispc</tt> and <tt>LLVM libraries</tt> are built with the same compiler. This switch is not supported on Windows at the moment.

#### Building LLVM manually:
* git clone https://github.com/llvm/llvm-project.git llvm-12.0.
* cd llvm-12.0.
* git checkout -b llvmorg-12.0.1 llvmorg-12.0.1.
* Apply all patches using `git apply` related to the required LLVM version from ISPC_HOME/llvm_patches `ls /ispc/llvm_patches | grep 12_0`.
* Create <tt>build-12.0</tt> and <tt>bin-12.0</tt> directories next to <tt>llvm-12.0</tt>.

Configure LLVM build using CMake:

On Linux:
* Run <tt>cmake</tt> from <tt>build-12.0</tt> directory with the following options: <tt>cmake  -G "Unix Makefiles" -DCMAKE_INSTALL_PREFIX=/absolute/path/to/bin-12.0 -DCMAKE_BUILD_TYPE=Release -DLLVM_ENABLE_PROJECTS="clang" -DLLVM_ENABLE_DUMP=ON   -DLLVM_ENABLE_ASSERTIONS=ON -DLLVM_INSTALL_UTILS=ON  -DLLVM_TARGETS_TO_BUILD=AArch64\;ARM\;X86  -DLLVM_EXPERIMENTAL_TARGETS_TO_BUILD=WebAssembly  ../llvm-12.0/llvm</tt>.

On Mac OS:
* Run <tt>cmake</tt> from <tt>build-12.0</tt> directory with the following options: <tt>cmake  -G "Unix Makefiles" -DCMAKE_INSTALL_PREFIX=/absolute/path/to/bin-12.0 -DCMAKE_BUILD_TYPE=Release -DLLVM_ENABLE_PROJECTS="clang;libcxx;libcxxabi" -DLLVM_ENABLE_DUMP=ON   -DLLVM_ENABLE_ASSERTIONS=ON -DLLVM_INSTALL_UTILS=ON  -DLLVM_TARGETS_TO_BUILD=AArch64\;ARM\;X86  -DLLVM_EXPERIMENTAL_TARGETS_TO_BUILD=WebAssembly  ../llvm-12.0/llvm</tt>.

Run <tt>make</tt>, and then <tt>make install</tt>. You may want to speed up your build with -jN switch, where N is the number of parallel jobs to run.

On Windows:
* Run <tt>cmake</tt> from <tt>build-12.0</tt> directory with the following options: <tt>cmake -G "Visual Studio 16" -Thost=x64 -DLLVM_LIT_TOOLS_DIR=/absolute/path/to/GnuWin32/bin -DCMAKE_INSTALL_PREFIX=/absolute/path/to/bin-12.0 -DCMAKE_BUILD_TYPE=Release -DLLVM_ENABLE_PROJECTS="clang" -DLLVM_ENABLE_DUMP=ON -DLLVM_ENABLE_ASSERTIONS=ON -DLLVM_INSTALL_UTILS=ON -DLLVM_TARGETS_TO_BUILD=AArch64\;ARM\;X86 -DLLVM_EXPERIMENTAL_TARGETS_TO_BUILD=WebAssembly ../llvm-12.0/llvm</tt>.
* Open the 'LLVM.sln' file in the LLVM directory.  Select the `Release` configuration, `x64` platform.
* Right-click on "ALL_BUILD" in the Solution Explorer, and choose "Build". 
* Right-click on "INSTALL" in the Solution Explorer, and choose "Build". This copies the appropriate files into the install directory.

Once LLVM is installed, make sure that the <tt>bin</tt> directory it installs its binaries into is in your PATH.  (In particular, the tools <tt>llvm-config</tt> and <tt>clang</tt> must be available to build ispc.

## 2. Building ISPC

### 2.1 Building ISPC for CPU development
You're now ready to build ISPC:

* Create a build directory <tt>mkdir build</tt> in ISPC root folder.

On Linux/Mac OS:
* Run CMake from build directory with the following options: <tt>cmake -DCMAKE_INSTALL_PREFIX=/absolute/path/to/ispc/install/folder path/to/ispc/source/root </tt>
* Run <tt>make</tt>, and then <tt>make install</tt>. You may want to speed up your build with -jN switch, where N is a number of parallel jobs to run.

Known issues and workarounds:
* If you are building on RHEL 6.x or CentOS 6.x, and are seeing "/usr/bin/ld: cannot find -lpthread" during link of ispc, you will need to install the glibc-static package.
* If you are building on RHEL 6.x or CentOS 6.x, and are seeing "/usr/bin/ld: cannot find -lstdc++" during link of ispc, you will need to install the libstdc++-static package. 
* The static repository may need to be explicitly enabled.  For example on RHEL 6.x, edit /etc/yum.repos.d/redhat.repo and set enabled = 1 in the [rhel-6-workstation-optional-rpms] section.
* If you run into the following error: <tt>/usr/include/gnu/stubs.h:7:11: fatal error: 'gnu/stubs-32.h' file not found</tt> you will need to install the 32-bit version of the glibc-devel package as explained at http://stackoverflow.com/questions/7412548/gnu-stubs-32-h-no-such-file-or-directory.

On Windows:
* Run cmake from build directory with the following options: <tt>cmake -G "Visual Studio 16" -Thost=x64 -DCMAKE_INSTALL_PREFIX=/absolute/path/to/ispc/install/folder path/to/ispc/source/root </tt>
* Open ispc.sln from the build directory. Select the `Release` configuration and `x64` platform and then build the solution
* Right-click on "INSTALL" in the solution explorer, and choose "Build". This copies the appropriate files into the install directory.

Add /absolute/path/to/ispc/install/folder/bin to your PATH and you're ready to go!

A note regarding versions of LLVM: LLVM 10.0 and later are supported. ISPC usually can be built with recent versions of the LLVM development top-of-tree, though there are occasionally bugs with ToT. It is currently recommended that you build with LLVM 12.0 unless you have a specific reason for using any other LLVM branch.

#### ISPC-specific variables
* **ARM_ENABLED** - build ISPC with ARM support
* **ISPC_INCLUDE_EXAMPLES** - generate build targets for the ISPC examples
* **ISPC_INCLUDE_TESTS** - generate build targets for the ISPC tests
* **ISPC_INCLUDE_UTILS** - generate build targets for the utils
* **ISPC_PREPARE_PACKAGE** - generate build targets for ISPC package. It also disables generation of build targets for examples and sets static linking for Linux packages.
* **ISPC_NO_DUMPS** - turn off functionality, which requires LLVM dump() functions

You can specify path to required tools using the following variables:
* **BISON_EXECUTABLE** - absolute path to Bison executable
* **FLEX_EXECUTABLE** - absolute path to Flex executable
* **M4_EXECUTABLE** - absolute path to m4 executable

### 2.2 Building ISPC with cross-OS compilation support
You can build ISPC with cross-OS compilation support by passing `-DISPC_CROSS=ON` on Linux/macOS and `-DISPC_CROSS=ON -DISPC_GNUWIN32_PATH=/absolute/path/to/GnuWin32/bin` on Windows to CMake command described in section 2. Depending on your host system ISPC may be built for Windows, Linux, FreeBSD, macOS, Android, iOS, and PS targets. You can disable any target system by passing -DISPC_[WINDOWS|LINUX|FREEBSD|MACOS|ANDROID|IOS|PS]_TARGET=OFF to CMake.
By default the following combinations are supported:
* Windows host - Windows, Linux, FreeBSD, Android, PS targets
* Linux host - Linux, FreeBSD, Android targets
* macOS host - macOS, Android, Linux, iOS targets

Depending on which target OSes are selected you will be asked to provide additional paths:
* **ISPC_GNUWIN32_PATH** - path to the root of [GnuWin32](http://gnuwin32.sourceforge.net/)
* **ISPC_MACOS_SDK_PATH** - path to the root of Mac OS SDK (is available on macOS systems)
* **ISPC_ANDROID_NDK_PATH** - path to the root of [Android NDK](https://developer.android.com/ndk) 
* **ISPC_IOS_SDK_PATH** - path to the root of iOS SDK (is available on macOS systems)

### 2.3 Building ISPC with Xe support
Xe-enabled build is supported on Windows and Linux, and it has three additional dependencies:
* [KhronosGroup/SPIRV-LLVM-Translator](https://github.com/KhronosGroup/SPIRV-LLVM-Translator)
* [intel/vc-intrinsics](https://github.com/intel/vc-intrinsics)
* [oneapi-src/level-zero](https://github.com/oneapi-src/level-zero)
Please use exact commits SHA as used in [Dockerfile](https://github.com/ispc/ispc/blob/main/docker/centos/7/xpu_ispc_build/Dockerfile) and the same LLVM as you plan to build ISPC.
CMake commands used in [Dockerfile](https://github.com/ispc/ispc/blob/main/docker/centos/7/xpu_ispc_build/Dockerfile) are applicable for both Windows and Linux. Install build artifacts from SPIRV-LLVM-Translator and vc-intrinsics to one folder (`XE_DEPS_DIR`) and artifacts from level-zero build to another folder (`L0_ROOT_DIR`).
Now you're ready to build ISPC with Xe support:

On Linux:

* `cmake .. -DXE_ENABLED=ON -DXE_DEPS_DIR=$XE_DEPS -DLEVEL_ZERO_ROOT=$L0_ROOT_DIR -DCMAKE_INSTALL_PREFIX=/absolute/path/to/ispc/install/folder`
* `make install`

On Windows:
* `cmake -G "Visual Studio 16" -Thost=x64 -DXE_ENABLED=ON -DXE_DEPS_DIR=%XE_DEPS% -DLEVEL_ZERO_ROOT=%L0_ROOT_DIR% -DCMAKE_INSTALL_PREFIX=/absolute/path/to/ispc/install/folder`
* Open Visual Studio and build the solution as described in Section 2

### 2.4 Building ISPC package with cross-compilation and Xe support

If you want to build a complete ISPC package with cross-compilation and Xe support, you need to have all dependencies prepared as described in Sections 3, 4 and run the following CMake commands:

On Linux:
* `cmake .. -DISPC_PREPARE_PACKAGE=ON -DISPC_CROSS=ON -DXE_ENABLED=ON -DXE_DEPS_DIR=$XE_DEPS -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/absolute/path/to/ispc/install/folder && make -j8 package`

On Windows:
* `cmake -G "Visual Studio 16" -Thost=x64 -DXE_ENABLED=ON -DXE_DEPS_DIR=%XE_DEPS% -DLEVEL_ZERO_ROOT=%L0_ROOT_DIR% -DISPC_CROSS=ON -DISPC_GNUWIN32_PATH=DISPC_GNUWIN32_PATH=/absolute/path/to/GnuWin32/bin -DISPC_PREPARE_PACKAGE=ON -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/absolute/path/to/ispc/install/folder`
* Open ispc.sln from the build directory. Select the `Release` configuration and `x64` platform and then build the solution
* Right-click on "PACKAGE" in the solution explorer, and choose "Build". This copies the appropriate files into the install directory.
