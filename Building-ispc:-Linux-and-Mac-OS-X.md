Building ispc from source on Linux and Mac OS X is relatively straightforward.

First, install the LLVM headers and libraries and the clang compiler on your system:

* Download the 2.9 release of LLVM from [[http://llvm.org/releases/download.html]] and untar it into a directory.
* Download the 2.9 release of clang from [[http://llvm.org/releases/download.html]] and untar it into the <tt>llvm-2.9/tools/</tt> directory.  Rename the directory from <tt>clang-2.9</tt> to <tt>clang</tt>.
* Run <tt>./configure</tt> from the top-level <tt>llvm-2.9</tt> directory, then <tt>make install</tt>.  (You may want to override the installation directory with the <tt>--prefix=</tt> command-line argument to <tt>configure</tt>.
* Once LLVM is installed, make sure that the <tt>bin</tt> directory it installs its binaries into is in your PATH.  (In particular, the tools <tt>llvm-config</tt> and <tt>clang</tt> must be available to build ispc.

You're now ready to build ispc:

* Make sure your installed version of <tt>bison</tt> is 2.4 or later.  (Unfortunately, the version that ships with Mac OS X is 2.3).  Bison can be downloaded from http://www.gnu.org/software/bison/.
* In the ispc source directory, run <tt>make</tt>
* You should have an ispc binary in the top-level <tt>ispc</tt> directory when the build completes.
* Copy this binary to a directory in your PATH and you're ready to go!

A note regarding versions of LLVM: ispc should still build with LLVM 2.8, but this path isn't well maintained, is missing important functionality like emitting debugging symbols and directly generating binary object files, and has a number of bugs that lead to assertion failures in LLVM when running a number of the ispc tests.

ispc usually builds with recent versions of the LLVM development top-of-tree, though there are occasionally bugs with ToT.  (For example, as if 21 June 2011, LLVM ToT has a regression that causes ispc to generate substantially worse code (~15% slower) and to take substantially longer to compile programs (10x slower).) 

Therefore, it is currently recommended that you build with LLVM 2.9.