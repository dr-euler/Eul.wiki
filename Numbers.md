# Pushing numbers
To push a number onto stack just write that number in the source code. Whenever interpreter sees non-number character it pushes the number it previously read onto stack.

For example, `45.` pushes 45 onto stack. To separate two numbers put a `.` between them.

For example `45.46` pushes 45 and then 46 onto stack.

Numbers are implicitly ended at end of file, so `45` is equivalent to `45.`.

There are no negative or floating point numbers in Eul.

# Arithmetics
There are a number of arithmetic operations in Eul:

`+` - pop first two items and pushes the sum

`-` - pop first two items, substract them, and push result

`*` - pop first two items, multiply them, and push result

`/` - pop first two items, divide them, and push result

`%` - pop firs two items, perform modulo on them, push result