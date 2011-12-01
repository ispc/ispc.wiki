This page tracks LLVM bugs that impact ispc; the intent is to help people who are building ispc from source choose which version of LLVM to use and to understand the trade-offs in this choice.

== LLVM 2.8 ==

ispc doesn't support any versions of LLVM before 2.9.

== LLVM 2.9 ==

* Calls to memset crash the LLVM JIT ([http://llvm.org/bugs/show_bug.cgi?id=9553]).  This causes ispc_test to crash if the optimization passes are smart enough to convert loops that do array initialization into memset() calls.  (Thus, a number of the tests obsfucate their array initialization to inhibit these optimizations.)
* Some type conversions cause a crash when emitting assembly or object code ([http://llvm.org/bugs/show_bug.cgi?id=9597], [http://llvm.org/bugs/show_bug.cgi?id=9235]). (This is fixed in the development branch.)

== LLVM 3.0 ==


* Some AVX vector shuffles generate incorrect code ([http://llvm.org/bugs/show_bug.cgi?id=10986]); this causes the "atomics-8" and "atomics-13" tests to fail under AVX.

* Prefetch instructions cause a compiler crash with the AVX target ([http://llvm.org/bugs/show_bug.cgi?id=10994]).

== LLVM Development Mainline ==

As of 1 December 2011, the LLVM development mainline works quite well with ispc; you should use either LLVM 3.0 or the LLVM development tree if at all possible.

* Some AVX vector shuffles generate incorrect code ([http://llvm.org/bugs/show_bug.cgi?id=10986]); this causes the "atomics-8" and "atomics-13" tests to fail under AVX.

* Prefetch instructions cause a compiler crash with the AVX target ([http://llvm.org/bugs/show_bug.cgi?id=10994]).

