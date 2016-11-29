## Numbers
Thrift accepts numbers in three different bases.
* Integers(base 10):
```
// Integers:
0, +375, -53, 
// Floating Point:
0.1, +123.456, -591.00
// Scientific Notation:
1e2, -1e6, 1.5e3  //Note: Exponents have to be whole numbers
```

* Octal (base 8)

* Hexadecimal (base 16)

* Decimal (base 10)

## Comments
There are 3 different ways to add a comment to a thrift file.

Single line commenting with hash(#) or double slash(//)
```
# This is a thrift comment
// This is a thrift comment too!
```

Multi line commenting with slash-star delimiters (/* */)
```
/* Single line commenting with delimiters */

/*
This is a comment that can span
multiple lines
*/

/** 
 * You can format your comments to your liking
 */
```

