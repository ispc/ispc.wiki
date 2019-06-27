ISPC utilizes LLVM support for knl (needs LLVM 3.7 and newer) to create an object file (just as with most other targets). The target name is **avx512knl-i32x16**.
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