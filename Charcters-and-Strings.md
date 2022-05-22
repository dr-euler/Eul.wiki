# Pushing strings
Strings in Eul are similar to other languages. To push a string, write it surrounded with `'`s (single quotes).

For example, `'hello'` pushes charcters `h`, `e`,  `l`, `l` and `o`.

Some characters, such as letters and unused alphanumeric characters, can only be used in strings. So, if those characters are used, a string is implicitly started.

For example, `'hello'` and `hello'` are equivalent.

Strings are also ended if end of file is encountered.

So, `hello'` and `hello` are equivalent.

# Escaping single quotes and backslashes
To escape special characters use backslashes.

For example, `\'` and `\\` outputs `'` and `\` accordingly.

# Characters in memory
Characters are stoed as their UTF-8 values in memory.

For example, `a` and `97` are basically the same.