Building ispc from source on Linux and Mac OS X is relatively straightforward.

First, install the LLVM headers and libraries and the clang compiler on your system:

* Download the 3.0 release of LLVM from [[http://llvm.org/releases/download.html]] and untar it into a directory.
* Download the 3.0 release of clang from [[http://llvm.org/releases/download.html]] and untar it into the <tt>llvm-3.0.src/tools/</tt> directory.  Rename the directory from <tt>clang-3.0.src</tt> to <tt>clang</tt>.
* Run <tt>./configure</tt> from the top-level <tt>llvm-3.0</tt> directory, then <tt>make install</tt>.  (You may want to override the installation directory with the <tt>--prefix=</tt> command-line argument to <tt>configure</tt>.
* Once LLVM is installed, make sure that the <tt>bin</tt> directory it installs its binaries into is in your PATH.  (In particular, the tools <tt>llvm-config</tt> and <tt>clang</tt> must be available to build ispc.

You're now ready to build ispc:

* Make sure your installed version of <tt>bison</tt> is 2.4 or later.  (Unfortunately, the version that ships with Mac OS X is 2.3).  Bison can be downloaded from http://www.gnu.org/software/bison/.
* If you are building on RHEL 6.x or CentOS 6.x, and are seeing "/usr/bin/ld: cannot find -lpthread" during link of ispc, you will need to install the glibc-static package.
* If you are building on RHEL 6.x or CentOS 6.x, and are seeing "/usr/bin/ld: cannot find -lstdc++" during link of ispc, you will need to install the libstdc++-static package. 
* In the ispc source directory, run <tt>make</tt>
* You should have an ispc binary in the top-level <tt>ispc</tt> directory when the build completes.  If there is an error about the file <tt>clang/Basic/DiagnosticCommonKinds.inc</tt> not being found during compilation, copy it from your LLVM source tree--e.g.: <tt>cp ~/llvm-3.0.src/tools/clang/include/clang/Basic/DiagnosticCommonKinds.inc ~/llvm-3.0/include/clang/Basic</tt>.
* Copy the <tt>ispc</tt> binary to a directory in your PATH and you're ready to go!

A note regarding versions of LLVM: ispc builds and runs correctly with LLVM 2.9, but support for this release of LLVM will be discontinued in the coming months.  LLVM 3.0 generates better code and supports the AVX instruction set, so is recommended if possible.

ispc usually builds with recent versions of the LLVM development top-of-tree, though there are occasionally bugs with ToT.  It is currently recommended that you build with LLVM 3.0 unless you have a specific reason for using the development branch.