## Variable Declarations
A variable declaration has a type followed by a name and then assigned a value.  Variables have to be assigned a value when they are created.
``` java
int num = 5;
```

## Classes
Classes start with the __class__ keyword followed by have the classes name.  Following this class' code is enclosed in curly braces.

``` java
class Foo {
    ...
}
```
Classes can contain a combination of variable declarations and method declarations and are required to have one constructor.
### Constructor
A class' constructor starts with the __constructor__ keyword followed by variable declarations enclosed in parentheses.  Following this constructor's code is enclosed in curly braces.
``` java
constructor(int num, boolean val) {
    ...
}
```

### Instance Variables
A class' instance variables are variable declarations inside the class.

### Method Declarations
A class' method declarations start with an access modifier followed by the return type.  Afterwards the is the method name followed by variable declarations enclosed in parentheses.  Finally the method's code is curly braces.
``` java
public int Foo(int Bar) {
    ...
}
```