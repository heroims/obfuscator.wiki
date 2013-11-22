# Description
This method modifies a function call graph by adding a basic block before the current basic block. This new basic block contains an opaque predicate and then makes a conditional jump to the original basic block.

The original basic block is also cloned and filled up with junks instructions randomly chosen.

# Available Compiler Options



Here is an example. This is the C code : 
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
wich has this call graph :

<p align="center">
<img src="images/main_c.png" alt="main_c"/>
</p>

After the bogus control flow pass, we obtain this call graph :

<p align="center">
<img src="images/main_c_bcf.png" alt="main_c_bcf"/>
</p>
