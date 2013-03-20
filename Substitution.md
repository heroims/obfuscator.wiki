The goal of this obfuscating method is to substitute standard binary operator (like add, sub,...) by an equivalent suite of instructions.

For the moment these substitutions are available :
* Add
  * a = b - (-c)
```
%0 = load i32* %a, align 4
%1 = load i32* %b, align 4
%2 = sub i32 0, %1
%3 = sub nsw i32 %0, %2
```
  * a = -(-b + (-c))
```
%0 = load i32* %a, align 4
%1 = load i32* %b, align 4
%2 = sub i32 0, %0
%3 = sub i32 0, %1
%4 = add i32 %2, %3
%5 = sub nsw i32 0, %4
```
  * r = rand (); a = b + r; a = a + c; a = a - r
```
%0 = load i32* %a, align 4
%1 = load i32* %b, align 4
%2 = add i32 %0, 1107414009
%3 = add i32 %2, %1
%4 = sub nsw i32 %3, 1107414009
```
  * r = rand (); a = b - r; a = a + b; a = a + r
```
%0 = load i32* %a, align 4
%1 = load i32* %b, align 4
%2 = sub i32 %0, 1108523271
%3 = add i32 %2, %1
%4 = add nsw i32 %3, 1108523271
```
* Sub
  * a = b + (-c)
```
%0 = load i32* %a, align 4
%1 = load i32* %b, align 4
%2 = sub i32 0, %1
%3 = add nsw i32 %0, %2
```
  * r = rand (); a = b + r; a = a - c; a = a - r
```
%0 = load i32* %a, align 4
%1 = load i32* %b, align 4
%2 = add i32 %0, 1571022666
%3 = sub i32 %2, %1
%4 = sub nsw i32 %3, 1571022666
```
  * r = rand (); a = b - r; a = a - c; a = a + r
```
%0 = load i32* %a, align 4
%1 = load i32* %b, align 4
%2 = sub i32 %0, 1057193181
%3 = sub i32 %2, %1
%4 = add nsw i32 %3, 1057193181
```
* And
  * a = b & c => a = (b^~c)& b
```
%0 = load i32* %a, align 4
%1 = load i32* %b, align 4
%2 = xor i32 %1, -1
%3 = xor i32 %0, %2
%4 = and i32 %3, %0
```
* Or
  * a = b | c => a = (b & c) | (b ^ c)
```
%0 = load i32* %a, align 4
%1 = load i32* %b, align 4
%2 = and i32 %0, %1
%3 = xor i32 %0, %1
%4 = or i32 %2, %3
```
* Xor
  * a = a ~ b => a = (!a && b) || (a && !b)
```
%0 = load i32* %a, align 4
%1 = load i32* %b, align 4
%2 = xor i32 %0, -1
%3 = and i32 %1, %2
%4 = xor i32 %1, -1
%5 = and i32 %0, %4
%6 = or i32 %3, %5
```

When multiple substitutions are available (e.g for the 'add' and 'sub'), the pass will pick up a random substitution for each instruction.