# Getting the source and building
```
$ git clone https://github.com/obfuscator-llvm/obfuscator.git
$ mkdir build
$ cd build
$ ../obfuscator/configure
$ make -j5
```

When the build is finished, you should have all the binaries in build/Debug+Asserts/bin.
Note that this source tree contain LLVM and Clang.

# How to use it
The simple way to use our obfuscation passes, is to pass a flag to the LLVM backend from Clang. The current available flags are :
1. -fla for the [flattening](Flattening) pass
2. -sub for the [substitution](Substitution) pass
3. -bcf for the [bogus control flow](Bogus_Control_Flow) pass

Imagine that you have a code file named 'test.c' and that you want to use the substitution pass just call clang like that :
```
$ path_to_the_build/Debug+Asserts/bin/clang test.c -o test -mllvm -sub
```
Of course, you can call more than one pass at a time (e.g flattening+substitution) : 
```
$ path_to_the_build/Debug+Asserts/bin/clang test.c -o test -mllvm -sub -mllvm -fla
```

For each pass, there is two others flags to control what you want to obfuscate. The 'per' flags (-perFLA, -perSUB, -perBCF), allow you to tell the pass to obfuscate only a certain percentage of functions in our code, e.g :
```
path_to_the_build/Debug+Asserts/bin/clang test.c -o test -mllvm -sub -perSUB=34
```
this will obfuscate all functions in your code with a chance of 34%.

The second flag allow you to tell the pass to obfuscate only a list of function (-funcFLA, -funcSUB, -funcBCF). If you have a file with 3 functions in it (foo(...),bar(...),main(...)) and that you want to obfus# Getting the source and building
```
$ git clone https://github.com/obfuscator-llvm/obfuscator.git
$ mkdir build
$ cd build
$ ../obfuscator/configure
$ make -j5
```

When the build is finished, you should have all the binaries in build/Debug+Asserts/bin.
Note that this source tree contain LLVM and Clang.

# How to use it
The simple way to use our obfuscation passes, is to pass a flag to the LLVM backend from Clang. The current available flags are :
1. -fla for the [flattening](Flattening) pass
2. -sub for the [substitution](Substitution) pass
3. -bcf for the [bogus control flow](Bogus_Control_Flow) pass

Imagine that you have a code file named 'test.c' and that you want to use the substitution pass just call clang like that :
```
$ path_to_the_build/Debug+Asserts/bin/clang test.c -o test -mllvm -sub
```
Of course, you can call more than one pass at a time (e.g flattening+substitution) : 
```
$ path_to_the_build/Debug+Asserts/bin/clang test.c -o test -mllvm -sub -mllvm -fla
```

For each pass, there is two others flags to control what you want to obfuscate. The 'per' flags (-perFLA, -perSUB, -perBCF), allow you to tell the pass to obfuscate only a certain percentage of functions in our code, e.g :
```
path_to_the_build/Debug+Asserts/bin/clang test.c -o test -mllvm -sub -perSUB=34
```
this will obfuscate all functions in your code with a chance of 34%.

The second flag allow you to tell the pass to obfuscate only a list of function (-funcFLA, -funcSUB, -funcBCF). If you have a file with 3 functions in it (foo(...),bar(...),main(...)) and that you want to obfuscate only the foo(...) and bar(...) function, you can call clang like that :
```
path_to_the_build/Debug+Asserts/bin/clang test.c -o test -mllvm -fla -funcFLA="foo,bar"
```
will only obfuscate the foo(...) and bar(...) functions.