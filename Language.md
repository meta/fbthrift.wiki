## Numbers
Thrift accepts numbers in three different bases.
* Integers and Floating P(base 10)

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

