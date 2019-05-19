### Introduction
J2Script is a language which is supposed to be similar to Java in syntax and functionality.  We wanted to create a basic version of java that is powerful enough to allow us to complete our non-trivial features. This was mainly done to help us to better understand compilers without going too in-depth in learning a new language.  In doing so we chose Java as our compiler language and Javascript to be our target language. We also chose Javascript as our target language because we thought it would be interesting to be able to run our compiled programs in a browser.  We also liked the idea that since we are compiling to Javascript our language would be cross-platform and we would not have to compile for each target machine.

### How to Use
To compile the compiler clone the repository and run
```
mvn compile
```

To run tests
```
mvn test
```

To compile a J2Script program
```
mvn exec:java -Dexec.args="<input file>"
```  
This will output a .js file of the same name and will be located in `src/main/java/output`.  
J2Script programs are assumed to have the `.j2s` file extension.

### Features
When creating J2Script we decided on three distinct features to implement:
1. Class-based inheritance
1. Access Modifiers
1. Generics

To implement the Class-Based Inheritance we decided not to use the Prototype system in Javascript.  This was done in order to learn more about how compilers might organize classes when there isn't a built-in system in the target language.

### Limitations
1. No `this`
1. Can only call a method on a variable
1. Relatively few operators
1. Cannot nest classes or methods
1. No static methods
1. No toplevel functions

### What would we do Different
We would get our grammar closer to the final grammar earlier including adding generics.  Having to modify our grammar throughout the course of the project was a hassle since we had to go back and modify all our code each time. Looking back, an example of how we would attempt to get our grammar closer to the final grammar would be making literal examples of programs with our language, programs that should make sense. After doing so, take it through the full process and convert it into the target language. Any hiccups should be revealed through that process and it should make coding different aspects of the compiler smooth and straightforward.

We would manage source control and branches better.  We were not organized with our branches and had several different iterations of out syntax floating around in different branches.  This cause confusion several times throughout the course of the project.

Besides these two major points, we dont have many regrets. We used slack for team communication and it was very effective. Generally, The way we designed the different parts of the compiler worked very well. Maven as a build environment does its job very well.  As for target language, this was ideal. We managed to learn about how a compiler works and how to develop one, while at the same time not being bogged down in having to learn a completely new language and its nuances. Java to javascript maybe fairly straightforward, but implementing more abstract concepts like generics, vtables, and class based inheritance proved very difficult.