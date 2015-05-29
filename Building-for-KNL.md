There are two ways to compile for knl target: **native** and **generic**

1. In generic mode ISPC will first generate a *.cpp* file written with knl-specific intrinsics and then you will have to compile this file with *icpc*. Consequently, you will have to run through three steps:
  + Compile your *.ispc* code into *.cpp* code:
  ```
  ispc mytest.ispc -o ./mytest.ispc.cpp --arch=x86-64 --target=generic-16 --emit-c++ --c++-include-
  file=examples/intrinsics/knl.h -h mytest.ispc.h
  ```
  The *knl.h* file is a file written with AVX-512 intrinsics and it is necessary for code generation. Please,     consult [Intel intrinsics guide](https://software.intel.com/sites/landingpage/IntrinsicsGuide/) for information   regarding intrinsics.

  + Compile your project with Intel C/C++ Compiler (only ICC version 15 and newer are supported):
  ```
  icpc -O2 -I. -m64 -xMIC-AVX512 my_main.cpp mytest.ispc.cpp -o mytest.ispc.run -DTEST_HEADER=mytest.ispc.h
  ```

  + Run your application under [Intel SDE](https://software.intel.com/en-us/articles/intel-xeon-phi-coprocessor-  code-named-knights-landing-application-readiness):
  ```
  sde -knl -- mytest.ispc.run
  ```

2. In *native* mode ISPC will utilize LLVM support for knl (needs LLVM 3.7 and newer) to create an object file (just as with most other targets). The target name is **avx512knl-i32x16**.
  + Create an object file from your *.ispc* code:
  ```
  ispc mytest.ispc -o mytest.o --arch=x86-64 --target=avx512knl-i32x16 -h mytest.ispc.h
  ```
  + Link your object file to your *main.cpp*:
  ```
  clang++ -O2 -march=knl main.cpp mytest.o -o mytest.ispc.run
  ```
  + Run your application under [Intel SDE](https://software.intel.com/en-us/articles/intel-xeon-phi-coprocessor-     code-named-knights-landing-application-readiness):
  ```
  sde -knl -- mytest.ispc.run
  ```

While the second (*native*) variant is more promising in terms of performance, the *generic* mode is currently more stable and does not require LLVM 3.7.
