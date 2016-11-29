# Table of Contents:
* [Numbers](https://github.com/facebook/fbthrift/wiki/Language#numbers)
* [Comments](https://github.com/facebook/fbthrift/wiki/Language#comments)

## Numbers
Thrift accepts numbers in three different bases.

**Integers(base 10):**
```
// Whole Numbers: 
0, +375, -53
// Floating Point:
0.1, +123.456, -591.00
// Scientific Notation:
// Note: Exponents have to be whole numbers
1e2, -1e6, 1.5e3
```

**Octal (base 8):**
```
// Numbers have to start with '0' to be marked as octal.
// Note: No floating or negative octals
00, 01, 02, ..., 07, 010, 011
```

**Hexadecimal (base 16):**
```
// Numbers have to start with '0x' to be marked as hexadecimal.
// Note: Both lower and upper case are acceptable
0x0, 0x1, ..., 0x9, 0xa, ..., 0xF, 0x10
0xffffff, 0xFfFfFf, 0x123AbC 
```

## Comments
There are 3 different ways to add a comment to a thrift file.

**Single line:**

Commenting with hash(#) or double slash(//) or slash-star delimiters(/* */)
```
# This is a thrift comment
// This is a thrift comment too!
/* Single line commenting with delimiters */
```

**Multi line:**

Comments are only accepted with slash-star delimiters (/* */)
```
/*
This is a comment that can span
multiple lines
*/

/** 
 * You can format your comments to your liking
 */

/////////////////////////////////////////////////
//////  Or use single line to simulate   ////////
//////  and format multi line comments   ////////
/////////////////////////////////////////////////
```

