In order to build ispc source, you first must build LLVM from source.
* Download the 3.0 release of LLVM from [[http://llvm.org/releases/download.html]] and untar it into a directory.
* Download the 3.0 release of clang from [[http://llvm.org/releases/download.html]] and untar it into the <tt>llvm-3.0.src/tools/</tt> directory.  Rename the directory from <tt>clang-3.0.src</tt> to <tt>clang</tt>.
* If needed, install "cmake" on your system, specifically using the Win32 installer available from [[http://www.cmake.org/cmake/resources/software.html/]].
* Create MSVC solution files for LLVM using "cmake". (See also the LLVM documentation about building with MSVC [[http://llvm.org/docs/GettingStartedVS.html]] for more information.  First, launch the cmake GUI and '''exit any running instances of Visual Studio'''.
* Click the "browse source..." button in cmake and point it to the directory LLVM extracted itself to from the tar file.  Then click the "browse build..." button and select same directory.
* Click "configure" (for the first time), and then select the appropriate version of Visual Studio (e.g. "Visual Studio 10").  Note that the Win64 build doesn't work, so don't choose that.
* Click "Finish".
* Change the value of  CMAKE_INSTALL_PREFIX to a reasonable directory (e.g. c:/Users/yourname/LLVM).  Remember which directory you chose here.
* Click "configure" again, and then click "generate" to finally create the solution files.
* Open the 'install.vcxproj' file in the LLVM directory.  Select the 'Release' build and then build the solution (F7).  Wait.
* Right click on "INSTALL" in the solution explorer, and choose "build". This copies the appropriate files into the install directory.

After LLVM has been built, you can build ispc:
* The following GNU tools must be installed (e.g. via cygwin) and in your PATH: m4, flex, and bison.
* Set an environment variable, LLVM_INSTALL_DIR, that points to the directory in which you installed the LLVM headers, binaries, and libraries.
* Launch a new instance of MSVC2010 and open the <tt>ispc.sln</tt> file.
* Select the release x86 build, and build (F7)!

Your ispc executable will be in the <tt>Release/</tt> directory of your ispc directory.  Copy it to a directory in your PATH and you're ready to go.

It is currently '''strongly''' recommended that you use LLVM 3.0 for Windows builds of ispc.  The current LLVM development top-of-tree occasionally has Windows-related bugs (e.g. currently there seem to be issues with parameter passing with 32-bit x86 compilation targets.)  If you do build with LLVM ToT, replace the preprocessor definition of LLVM_3_0 in the MSVC property pages with a definition of LLVM_3_1svn before building ispc.