Building ispc from source is relatively straightforward.

You may use [docker files](https://github.com/ispc/ispc/tree/master/docker) as a reference how to build LLVM and ISPC on Ubuntu and Fedora. Dockers for Windows are coming soon.

### Prerequisites
* CMake 3.12 or later - http://www.cmake.org/cmake/resources/software.html/
* Python 2.7 - http://www.python.org/download/
* Bison 2.4 or later.  (Unfortunately, the version that ships with macOS is 2.3).  Bison can be downloaded from http://www.gnu.org/software/bison/ or installed via third-party package manager (for example, Cygwin package manager on Windows, HomeBrew on macOS). 
* Flex 2.5 or later.  (Run <tt>flex --version</tt> to check.)  Flex can be downloaded from http://flex.sourceforge.net/ (or use Cygwin on Windows, HomeBrew on macOS).
* SVN and GIT clients to check out LLVM and ISPC sources accordingly.

Additionally on Windows you need:
* Visual Studio 2017 or Visual Studio 2017 Build Tools
* m4 macro processor. You can install it using Cygwin package manager.
* GnuWin32 (for LLVM build) - [[http://gnuwin32.sourceforge.net/]];

### 1. Building LLVM 
First, install the LLVM headers and libraries and the clang compiler on your system. **For successful ISPC build LLVM must be built with proper flags**. Recommended way to build LLVM is to use <tt>alloy.py</tt> script from <tt>ispc</tt> repo. It passes all required flags depending on LLVM version and applies required patches. An alternative, is to build it manually.

_Note: all examples below are using LLVM 8.0 version but you can use any supported LLVM version._

#### [Recommended] Building LLVM using alloy.py script:

* You need to set LLVM_HOME environment variable to the directory where your llvm build will reside. It's also recommended to set ISPC_HOME environment variable to the path of ispc repository (i.e. where alloy.py is), but it's optional.
* Make sure that <tt>svn</tt> is available on your system and has access to the Internet, i.e. all proxy settings are in place. If you prefer <tt>git</tt>, you'll need to add <tt>--git</tt> switch to your alloy.py run.
* Run the script: <tt>alloy.py -b --version=8.0</tt>. It will take about an hour on an average quad-core laptop. It is hardly recommended to use <tt>--selfbuild</tt> switch on Linux/Mac OS, it will ensure that both <tt>ispc</tt> and <tt>llvm libraries</tt> are built with the same compiler. This switch is not supported on Windows at the moment.

#### Building LLVM manually:
* Download the 8.0 release of LLVM from [[http://llvm.org/releases/download.html]] and untar it into a directory.
* Download the 8.0 release of clang from [[http://llvm.org/releases/download.html]] and untar it into the <tt>llvm-8.0.0.src/tools/</tt> directory.  Rename the directory from <tt>cfe-8.0.0.src</tt> to <tt>clang</tt>.
* Create <tt>build-8.0</tt> and <tt>bin-8.0</tt> directories next to <tt>llvm-8.0.0.src</tt>.

On Linux/Mac OS:
* Run <tt>cmake</tt> from <tt>build-8.0</tt> directory with the following options: <tt>cmake -DCMAKE_INSTALL_PREFIX=/absolute/path/to/bin-8.0 -DCMAKE_BUILD_TYPE=Release -DCMAKE_C_FLAGS=-DLLVM_ENABLE_DUMP -DCMAKE_CXX_FLAGS=-DLLVM_ENABLE_DUMP -DLLVM_ENABLE_ASSERTIONS=ON -DLLVM_TARGETS_TO_BUILD=X86 -DLLVM_INSTALL_UTILS=ON  ../llvm-8.0.0.src</tt>.
* Run <tt>make</tt>, and then <tt>make install</tt>. You may want to speed up your build with -jN switch, where N is number of parallel jobs to run.

On Windows:
* Run <tt>cmake</tt> from <tt>build-8.0</tt> directory with the following options: <tt>cmake -G "Visual Studio 15" -DLLVM_LIT_TOOLS_DIR=/absolute/path/to/GnuWin32/bin -DCMAKE_INSTALL_PREFIX=/absolute/path/to/bin-8.0 -DCMAKE_BUILD_TYPE=Release -DCMAKE_C_FLAGS=-DLLVM_ENABLE_DUMP -DCMAKE_CXX_FLAGS=-DLLVM_ENABLE_DUMP -DLLVM_ENABLE_ASSERTIONS=ON -DLLVM_INSTALL_UTILS=ON -DLLVM_TARGETS_TO_BUILD=X86 ../llvm-8.0.0.src</tt>.
* Open the 'LLVM.sln' file in the LLVM directory.  Select the 'Release' build.
* Right click on "ALL_BUILD" in the solution explorer, and choose "build". 
* Right click on "INSTALL" in the solution explorer, and choose "build". This copies the appropriate files into the install directory.

Once LLVM is installed, make sure that the <tt>bin</tt> directory it installs its binaries into is in your PATH.  (In particular, the tools <tt>llvm-config</tt> and <tt>clang</tt> must be available to build ispc.

### 2. Building ISPC
You're now ready to build ispc:

* Create a build directory <tt>mkdir build</tt>

On Linux/Mac OS:
* If you are building on RHEL 6.x or CentOS 6.x, and are seeing "/usr/bin/ld: cannot find -lpthread" during link of ispc, you will need to install the glibc-static package.
* If you are building on RHEL 6.x or CentOS 6.x, and are seeing "/usr/bin/ld: cannot find -lstdc++" during link of ispc, you will need to install the libstdc++-static package. 
* The static repository may need to be explicitly enabled.  For example on RHEL 6.x, edit /etc/yum.repos.d/redhat.repo and set enabled = 1 in the [rhel-6-workstation-optional-rpms] section.
* If you run into the following error: <tt>/usr/include/gnu/stubs.h:7:11: fatal error: 'gnu/stubs-32.h' file not found</tt> you will need to install the 32-bit version of the glibc-devel package as explained at http://stackoverflow.com/questions/7412548/gnu-stubs-32-h-no-such-file-or-directory.
* Run cmake from build directory with the following options: <tt>cmake -DCMAKE_INSTALL_PREFIX=/absolute/path/to/ispc/bin path/to/ispc/source/root </tt>
* Run <tt>make</tt>, and then <tt>make install</tt>. You may want to speed up your build with -jN switch, where N is number of parallel jobs to run.

On Windows:
* Run cmake from build directory with the following options: <tt>cmake -G "Visual Studio 15" -DCMAKE_INSTALL_PREFIX=/absolute/path/to/ispc/bin path/to/ispc/source/root </tt>
* Open ispc.sln from build directory. Select the 'Release' build and then build the solution
* Right click on "INSTALL" in the solution explorer, and choose "build". This copies the appropriate files into the install directory.

You should have an ispc binary in the top-level <tt>ispc</tt> directory when the build completes. Add /absolute/path/to/ispc/bin to your PATH and you're ready to go!

A note regarding versions of LLVM: ispc builds and runs correctly with LLVM 3.6 and later, but support for this release of LLVM will be discontinued.  LLVM 8.0 generate better code, so is recommended if possible.

ispc usually builds with recent versions of the LLVM development top-of-tree, though there are occasionally bugs with ToT.  It is currently recommended that you build with LLVM 8.0 unless you have a specific reason for using the development branch.

#### ISPC-specific variables
* **ARM_ENABLED** - build ISPC with ARM support
* **NVPTX_ENABLED** - build ISPC with NVPTX support
* **ISPC_INCLUDE_EXAMPLES** - generate build targets for the ISPC examples
* **ISPC_INCLUDE_TESTS** - generate build targets for the ISPC tests
* **ISPC_INCLUDE_UTILS** - generate build targets for the utils
* **ISPC_PREPARE_PACKAGE** - generate build targets for ISPC package. It also disables generation of build targets for examples and sets static link for Linux packages.
* **ISPC_NO_DUMPS** - turn off functionality, which requires LLVM dump() functions

You can specify path to required tools using the following variables:
* **BISON_EXECUTABLE** - absolute path to Bison executable
* **FLEX_EXECUTABLE** - absolute path to Flex executable
* **M4_EXECUTABLE** - absolute path to m4 executable

### 3. Building ISPC with cross OS compilation support
You can build ISPC with cross OS compilation support by passing -DISPC_CROSS=ON to cmake command described in section 2. Depending on your host system ISPC may be built for Windows, Linux, macOS, Android, iOS and PS4 targets. You can disable any target system by passing -DISPC_[WINDOWS|LINUX|MACOS|ANDROID|IOS|PS4]_TARGET=OFF to cmake.
By default the following combinations are supported:
* Windows host - Windows, Linux, macOS, Android, PS4 targets
* Linux host - Linux, macOS, Android targets
* macOS host - Linux, macOS, Android, iOS targets

Depending on which target OSes are selected you will be asked to provide additional paths:
* **ISPC_GNUWIN32_PATH** - path to the root of [GnuWin32](http://gnuwin32.sourceforge.net/)
* **ISPC_MACOS_SDK_PATH** - path to the root of Mac OS SDK (is available on macOS systems)
* **ISPC_ANDROID_NDK_PATH** - path to the root of [Android NDK](https://developer.android.com/ndk) 
* **ISPC_IOS_SDK_PATH** - path to the root of iPhoneOS SDK (is available on macOS systems)