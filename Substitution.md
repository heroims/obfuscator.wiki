The goal of this obfuscating method is to substitute standard binary operator (like add, sub,...) by an equivalent suite of instructions.

For the moment these substitutions are available :
* Add
  * a = b - (-c)
  * a = -(-b + (-c))
  * r = rand (); a = b + r; a = a + c; a = a - r
  * r = rand (); a = b - r; a = a + b; a = a + r
* Sub
  * a = b + (-c)
  * r = rand (); a = b + r; a = a - c; a = a - r
  * r = rand (); a = b - r; a = a - c; a = a + r
* And
  * a = b & c => a = (b^~c)& b
* Or
  * a = b | c => a = (b & c) | (b ^ c)
* Xor
  * a = a ~ b => a = (!a && b) || (a && !b)