# Java Fundamentals
Java is a popular, general-purpose programming language that is widely used for building a variety of applications, including web, mobile, and desktop. It is known for its robustness, portability, and ease of use.

##  Declarations and Access Controls
In Java, a variable, method, or class must be declared before it can be used. The declaration specifies the type and name of the element. Access controls are used to restrict the visibility of elements, such as classes and methods, to specific parts of the code.
```
 int num=1;
 String s;
```

## Classes
In Java, a class is a blueprint for creating objects (a particular data structure), providing initial values for state (member variables or attributes), and implementations of behavior (member methods or operations).

To declare a class in Java, use the class keyword followed by the name of the class. The class name should begin with a capital letter. Here is an example of a simple class declaration:
```
 class MyClass{
  // class content
 }
```

## Interfaces
An interface in Java defines a set of method signatures but does not provide any implementations. Interfaces are defined using the interface keyword, followed by the name of the interface and a set of curly braces. Classes can implement interfaces by providing implementations for the methods defined in the interface.
```
 interface MyInterface{
  // method declarations
 }
```

## Class Members
In Java, a class can contain various members, such as fields and methods. Fields are used to store data and methods are used to define the behavior of the class. Both fields and methods can have access modifiers, such as public or private, to control their visibility.


## Constructors, Destructors
A constructor is a special method that is called when an object is created. It is used to initialize the state of the object. A destructor is a method that is called when an object is destroyed, it is not in Java, but you have a finalize method that does similar thing but not guaranteed to be called.
Instead in Java, there's a garbage collector that takes care of inaccessible memory allocations and free them time to time.
```
class MyClass
{
 public MyClass(){
 }
}
```
## Access Modifiers (Public, Private, Protected)
In Java, access modifiers are used to control the visibility of elements, such as classes, fields, and methods. The public modifier makes an element visible to all parts of the code, while the private modifier makes an element only visible within the same class. The protected modifier makes an element visible within the same package and to subclasses in other packages.

Access controls in Java are used to restrict access to classes, methods, and variables. There are four access levels in Java:
- public: Accessible from anywhere.
- protected: Accessible within the same package and by subclasses in other packages.
- default (no keyword): Accessible within the same package.
- private: Accessible only within the same class.


## Initialization Blocks
Initialization blocks in Java are used to initialize the state of an object. They are executed when an object is created. There are two types of initialization blocks: static and non-static. Static initialization blocks are executed when the class is loaded, while non-static initialization blocks are executed when an object is created.
```
Initialization block:
{
 //statements
}

Static initialization block:
static
{
 //statements
 }
 ```

## Arrays, Enums
Arrays in Java are used to store a fixed-size collection of elements. They are created using the new keyword, followed by the type of the elements and the size of the array. Enums in Java are used to define a set of named constants. They are defined using the enum keyword, followed by the name of the enum and a set of enum constants.
```
Format of arrays:

int[] arr;
float nums[];

Format of enums:

enum ENUM_NAME{
 ENUMOPTION1, ENUMOPTION1...
 }
```

## Naming Conventions
Java has a set of naming conventions that are used to make the code more readable and maintainable.
-   Class and Interface names should start with a capital letter and be in camel case (e.g. MyClassName)
-   Method and Variable names should start with a lowercase letter and be in camel case (e.g. myMethodName)
-   Constant names and  enumeration values should be in uppercase letters and separated by underscores (e.g. MY_CONSTANT_NAME)
-   Package names should be in lowercase letters and use reverse domain name notation (e.g. com.example.mypackage)

