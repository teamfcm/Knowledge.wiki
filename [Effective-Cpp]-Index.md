# Effective C++

## Summary

Effective C++ lays the foundation of the knowledge you need to start improving you C++ programming skills. Make sure you are on point with this knowledge. 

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

### Chapter 3 : Resource Management

+ Item13 : Use objects to manage resources
+ Item14 : Think carefully about copying behavior in resource-managing classes
+ Item15 : Provide access to raw resources in resource-managing classes
+ Item16 : Use the same form in corresponding uses of new and delete
+ Item17 : Store newed objects in smart pointers in standalone statements

### Chapter 4 : Designs and Declarations

+ Item18 : Make interfaces easy to use correctly and hard to use incorrectly
+ Item19 : Treat class design as type design
+ Item20 : Prefer pass-by-reference-to-const to pass-by-value
+ Item21 : Don't try to return a reference when you must return an object
+ Item22 : Declare data members private
+ Item23 : Prefer non-member non-friend functions to member functions
+ Item24 : **Declare non-member functions when type conversions should apply to all parameters**
+ Item25 : **Consider support for non-throwing swap**

### Chapter 5 : Implementations

+ Item26 : Postpone variable definitions as long as possible
+ Item27 : Minimize casting
+ Item28 : Avoid returning handles to object internals
+ Item29 : Strive for exception-safe code
+ Item30 : Understand the ins and outs of inlining
+ Item31 : Minimize compilation dependencies between files

### Chapter 6 : Inheritance and Objet-Oriented Design

+ Item32 : Make sure public inheritance models "is-a"
+ Item33 : Avoid hiding inherited names
+ Item34 : Differentiate between inheritance of interface and inheritance of implementation
+ Item35 : Consider alternatives to virtual functions
+ Item36 : Never redefine an inherited non-virtual function
+ Item37 : Never redefine a function's inherited default parameter value
+ Item38 : Model "has-a" or "is-implented-in-terms-of" through composition
+ Item39 : Use private inheritance judiciously
+ Item40 : Use multiple inheritance judiciously

### Chapter 7 : Templates and generic programming

+ Item41 : Understand implicit interfaces and compile-time polymorphism
+ Item42 : Understand the two meanings of typename
+ Item43 : Know how to access names in templatized base classes
+ Item44 : Factor parameter-independent code out of templates
+ Item45 : Use member function templates to access "all compatible types"
+ Item46 : Define non-member functions inside templates when type conversions are desired
+ Item47 : Use traits classes for information about types
+ Item48 : Be aware of template metaprogramming

### Chapter 8 : Customizing new and delete

+ Item49 : Understand the behavior of the new-handler
+ Item50 : Understand when it makes sense to replace new and delete
+ Item51 : Adhere to convention when writing new and delete

### Chapter 9 : Miscellany

+ Item53 : Pay attention to compiler warnings
+ Item54 : Familiarize yourself with the standard library, including TR1
+ Item55 : Familiarize yourself with Boost