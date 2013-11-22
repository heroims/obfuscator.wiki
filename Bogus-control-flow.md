# Description
This method modifies a function call graph by adding a basic block before the current basic block. This new basic block contains an opaque predicate and then makes a conditional jump to the original basic block.

The original basic block is also cloned and filled up with junks instructions randomly chosen.

# Available Compiler Options

* `-mllvm -bcf`: activates the bogus control flow pass
* `-mllvm -funcBCF="func1,func2,func3"`: if activated, apply the bogus control flow pass only on functions `func1`, `func2`, `func3`
* `-mllvm -perBCF=20`: if activated, applies the bogus control flow pass on all functions with a probability of 20%. Default: 100
* `-mllvm -boguscf-loop=3`: if activated, applies the bogus control flow pass 3 times on a function. Default: 1
* `-mllvm -boguscf-prob=40`: if activated, a basic bloc will be obfuscated with a probability of 40%. Default: 30

# Implemented Technique

Here is an example: the following C code snippet 
```
#include <stdlib.h>
int main(int argc, char** argv) {
  int a = atoi(argv[1]);
  if(a == 0)
    return 1;
  else
    return 10;
  return 0;
}
```

translates to the following intermediate representation:

<p align="center">
<img src="images/main_c.png" alt="main_c"/>
</p>

After the bogus controlflow pass, we might obtain the following flow graph :

<p align="center">
<img src="images/main_c_bcf.png" alt="main_c_bcf"/>
</p>
