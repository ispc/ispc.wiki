Building ispc from source on Linux and Mac OS X is relatively straightforward.

First, install the LLVM headers and libraries and the clang compiler on your system:

* Download the 3.2 release of LLVM from [[http://llvm.org/releases/download.html]] and untar it into a directory.
* Download the 3.2 release of clang from [[http://llvm.org/releases/download.html]] and untar it into the <tt>llvm-3.2.src/tools/</tt> directory.  Rename the directory from <tt>clang-3.2.src</tt> to <tt>clang</tt>.
* Run <tt>./configure</tt> from the top-level <tt>llvm-3.2</tt> directory, then <tt>make install</tt>.  (You may want to override the installation directory with the <tt>--prefix=</tt> command-line argument to <tt>configure</tt>).
* Once LLVM is installed, make sure that the <tt>bin</tt> directory it installs its binaries into is in your PATH.  (In particular, the tools <tt>llvm-config</tt> and <tt>clang</tt> must be available to build ispc.

You're now ready to build ispc:

* Make sure your installed version of <tt>bison</tt> is 2.4 or later.  (Unfortunately, the version that ships with Mac OS X is 2.3).  Bison can be downloaded from http://www.gnu.org/software/bison/.
* Make sure that your installed version of <tt>flex</tt> is 2.5 or later.  (Run <tt>flex --version</tt> to check.)  Flex can be downloaded from http://flex.sourceforge.net/.
* If you are building on RHEL 6.x or CentOS 6.x, and are seeing "/usr/bin/ld: cannot find -lpthread" during link of ispc, you will need to install the glibc-static package.
* If you are building on RHEL 6.x or CentOS 6.x, and are seeing "/usr/bin/ld: cannot find -lstdc++" during link of ispc, you will need to install the libstdc++-static package. 
* The static repository may need to be explicitly enabled.  For example on RHEL 6.x, edit /etc/yum.repos.d/redhat.repo and set enabled = 1 in the [rhel-6-workstation-optional-rpms] section.
* If you run into the following error: <tt>/usr/include/gnu/stubs.h:7:11: fatal error: 'gnu/stubs-32.h' file not found</tt> you will need to install the 32-bit version of the glibc-devel package as explained at http://stackoverflow.com/questions/7412548/gnu-stubs-32-h-no-such-file-or-directory.
* In the ispc source directory, run <tt>make</tt>
* You should have an ispc binary in the top-level <tt>ispc</tt> directory when the build completes.
* Copy the <tt>ispc</tt> binary to a directory in your PATH and you're ready to go!

A note regarding versions of LLVM: ispc builds and runs correctly with LLVM 3.1, but support for this release of LLVM will be discontinued in the coming months.  LLVM 3.2/3.3 generate better code, so is recommended if possible.

ispc usually builds with recent versions of the LLVM development top-of-tree, though there are occasionally bugs with ToT.  It is currently recommended that you build with LLVM 3.2/3.3 unless you have a specific reason for using the development branch.