This method modifies the call graph by adding a basic block before the current basicblock. It contain an opaque predicate and then make a conditional jump to the original basicblock.

The original basicblock is also cloned and filled up with junks instructions randomly choosen.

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
