# Effective C++

## Summary

### Chapter 1 : Accustoming Yourself to C++ 

+ Item1 : View C++ as a collection of languages
+ Item2 : Prefer consts, enums and inlines to #define
+ Item3 : Use const whenever possible
+ Item4 : Make sure that objects are initialized before they're used

### Chapter 2 : Constructors, Destructors and Assignment Operators

+ Item5 : Know what functions C++ silently writes and calls
+ Item6 : Explicitly disallow the use of compiler-generated functions you do not want
+ Item7 : Declare destructors virtual in polymorphic base classes
+ Item8 : Prevent exceptions from leaving destructors
+ Item9 : Never call virtuals functions during construction or destruction
+ Item10 : Have assignment operators return a reference to *this
+ Item11 : Handle assignment to self in operator =
+ Item12 : Copy al parts of an object