To build an application which runs on KNL you need to complete three steps:
+ Compile your *.ispc* code into *.cpp* code:
```
ispc mytest.ispc -o ./mytest.ispc.cpp --arch=x86-64 --target=generic-16 --emit-c++ --c++-include-
file=examples/intrinsics/knl.h -h mytest.ispc.h
```
The *knl.h* file is a file written with AVX-512 intrinsics and it is necessary for code generation. Please, consult [Intel intrinsics guide](https://software.intel.com/sites/landingpage/IntrinsicsGuide/) for information regarding intrinsics.

+ Compile your project with Intel C/C++ Compiler (only ICC version 15 and newer are supported):
```
icpc -O2 -I. -m64 -xMIC-AVX512 my_main.cpp mytest.ispc.cpp -o mytest.ispc.run -DTEST_HEADER=mytest.ispc.h
```

+ Run your application under [Intel SDE](https://software.intel.com/en-us/articles/intel-xeon-phi-coprocessor-code-named-knights-landing-application-readiness):
```
sde -knl -- mytest.ispc.run
```


