```
var is a variable name
i is an int
classname is class name
methodname is a method name

type ::= int | 
         boolean | 
         classname<type*> |   // types define the types the generic types will use
         T                    // Generic type

returntype ::= type | void

op ::= + | - | * | / | < | ==

// might want to change.  Look at java grammar documentation
exp ::= true | false
        additive |
        new classname<type*>(exp*) |
        var.methodname(exp*) | // need to check if any exp void
        methodname(exp*)  // need to check if any exp void
 
additive ::= multiplicative ( ('+' | '-') multiplicative)*

multiplicative ::= primary ( ('*' | '/') primary)*

primary ::= i | var 
 
vardec ::= type var

stmnt ::= exp; |
          super(exp*); |  // comma separated vardecs
	  return exp; |
          return;
          break; |  
          println(exp); |
          { stmnt* } |
          vardec = exp; |
          var = exp; |
          if (exp) stmnt else stmnt |
          while(exp) stmnt
 
access ::= public | private

methoddef ::= access returntype methodname(vardec*) stmnt  // comma separated vardecs

classpart ::= constructor(vardec*) stmt |
              vardec |
              methoddef

// can’t access instance variables with dot.  Need getters and setters.
classdef ::= class classname<T*> [extends classname<Type*>] { classpart* }

program ::= classdef* stmnt
```