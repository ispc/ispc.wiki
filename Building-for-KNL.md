To build an application which runs on knl you need to complete three steps:
+ Convert your *.ispc* code in *.cpp* code
```
ispc mytest.ispc -o ./mytest.ispc.cpp --arch=x86-64 --target=generic-16 --emit-c++ --c++-include-
file=examples/intrinsics/knl.h -h mytest.ispc.h
```
The *knl.h* file is a file written with avx-512 intrinsics and it is necessary for code generation. Please, consult [Intel intrinsics guide](https://software.intel.com/sites/landingpage/IntrinsicsGuide/) for information regarding instrinsics.

+ Compile your project with intel compiler (only icc 15 and newer are supported) 
```
icpc -O2 -I. -m64 -xMIC-AVX512 my_main.cpp mytest.ispc.cpp -o mytest.ispc.run -DTEST_HEADER=mytest.ispc.h
```

+ Run your application in [Intel SDE](https://software.intel.com/en-us/articles/intel-xeon-phi-coprocessor-code-named-knights-landing-application-readiness)
```
sde -knl -- mytest.ispc.run
```


