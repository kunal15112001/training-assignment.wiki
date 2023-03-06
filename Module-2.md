# Introduction to java

Java is a Popular programming language developed in year 1995 by Sun Microsystems. James Gosling is known as the father of Java. Before Java, its name was Oak. Since Oak was already a registered company, so James Gosling and his team changed the name from Oak to Java.  The history of Java starts with the Java Green team (James, Gosling, Mike Sheridan, and Patrick Naughton), initiated this project to develop a language for digital devices such as set-top boxes, televisions, etc.

## Features of java
1. Simple and Familiar
Java language is simple to learn, understand, read, and write. Java programs are easy to create and implement compared to other programming languages such as C and C++.

2. Object-Oriented
Java is a fully object-oriented language, unlike C++ which is semi object-oriented. It supports every OOP concept such as Abstraction, Encapsulation, Inheritance, Polymorphism. Java programs are developed using classes and objects. Another notable feature is that in Java the main() function is defined under a class.

3. Platform Independent
Java’s platform independence means that Java programs compiled on one machine or operating system can be executed on any other machine or operating system without modifications. Java supports WORA (Write Once, Run Anywhere), which means that programmers can develop applications in one operating system and run on any other without any modification.

4. Compiled and Interpreted
Java offers both compilation and interpretation of programs. It combines the power of compiled languages and the flexibility of interpreted languages. When a Java program is created, the Java compiler (javac) compiles the java source code into byte code. The Java Virtual Machine (JVM) serves as an interpreter that converts byte code to machine code which is portable and can be executed on any operating system.

5. Multi-threaded
Java supports multithreading programming. A thread is an independent process to execute a set of statements. The term multi-threaded refers to creating multiple threads to handle multiple tasks at the same time.

6. Dynamic
Java is more dynamic compared to C and C++. It can adapt to its evolving environment. It allows programmers to dynamically link new class libraries, objects, and methods. Java programs can have a large amount of run-time information that can be used to resolve accesses to objects.

7. Secure
Java is a secure language that ensures that programs cannot gain access to memory locations without authorization. It has access modifiers to check memory access. It does not allow programmers to explicitly create pointers.

### Simple Java Program:

class Simple{  
    public static void main(String args[]){  
     System.out.println("Hello Java");  
    } 
} 

class keyword is used to declare a class in Java.

public keyword is an access modifier that represents visibility. It means it is visible to all.

static is a keyword. If we declare any method as static, it is known as the static method. The core advantage of the static method is that there is no need to create an object to invoke the static method. The main() method is executed by the JVM, so it doesn't require creating an object to invoke the main() method.

void is the return type of the method. It means it doesn't return any value.

main represents the starting point of the program.

String[] args or String args[] is used for command line argument.

System.out.println() is used to print statement. Here, System is a class, out is an object of the PrintStream class, println() is a method of the PrintStream class.

To compile: | javac Simple.java
To execute: | java Simple

## Data Types:

Data types are divided into two groups:

Primitive data types - includes byte, short, int, long, float, double, boolean and char
Non-primitive data types - such as String, Arrays and Classes

<table class="ws-table-all notranslate">
<tbody><tr>
<th style="width:20%">Data Type</th>
<th style="width:17%">Size</th>
<th style="width:63%">Description</th>
</tr>
<tr>
<td><code class="w3-codespan">byte</code></td>
<td>1 byte</td>
<td>Stores whole numbers from -128 to 127</td>
</tr>
<tr>
<td><code class="w3-codespan">short</code></td>
<td>2 bytes</td>
<td>Stores whole numbers from -32,768 to 32,767</td>
</tr>
<tr>
<td><code class="w3-codespan">int</code></td>
<td>4 bytes</td>
<td>Stores whole numbers from -2,147,483,648 to 2,147,483,647</td>
</tr>
<tr>
<td><code class="w3-codespan">long</code></td>
<td>8 bytes</td>
<td>Stores whole numbers from -9,223,372,036,854,775,808 to 
9,223,372,036,854,775,807</td>
</tr>
<tr>
<td><code class="w3-codespan">float</code></td>
<td>4 bytes</td>
<td>Stores fractional numbers. Sufficient for 
storing 6 to 7 decimal digits</td>
</tr>
<tr>
<td><code class="w3-codespan">double</code></td>
<td>8 bytes</td>
<td>Stores fractional numbers. Sufficient for 
storing 15 decimal digits</td>
</tr>
<tr>
<td><code class="w3-codespan">boolean</code></td>
<td>1 bit</td>
<td>Stores true or false values</td>
</tr>
<tr>
<td><code class="w3-codespan">char</code></td>
<td>2 bytes</td>
<td>Stores a single character/letter or ASCII values</td>
</tr>

</tbody>
</table>


## Java Type Casting
Type casting is when you assign a value of one primitive data type to another type.

In Java, there are two types of casting:

Widening Casting (automatically) - converting a smaller type to a larger type size
byte -> short -> char -> int -> long -> float -> double

Narrowing Casting (manually) - converting a larger type to a smaller size type
double -> float -> long -> int -> char -> short -> byte

### Widening Casting
Widening casting is done automatically when passing a smaller size type to a larger size type:
Example
public class Main {
  public static void main(String[] args) {
    int myInt = 9;
    double myDouble = myInt; // Automatic casting: int to double
    System.out.println(myInt);      // Outputs 9
    System.out.println(myDouble);   // Outputs 9.0
  }
}

### Narrowing casting
Narrowing casting must be done manually by placing the type in parentheses in front of the value:

Example[Get your own Java Server](https://www.w3schools.com/spaces/)
public class Main {
  public static void main(String[] args) {
    double myDouble = 9.78d;
    int myInt = (int) myDouble; // Manual casting: double to int

    System.out.println(myDouble);   // Outputs 9.78
    System.out.println(myInt);      // Outputs 9
  }

Declarations and Access Controls
In Java, declarations and access controls are used to specify the visibility and scope of various components of a program, such as classes, interfaces, methods, and variables.

The access modifiers in Java specifies the accessibility or scope of a field, method, constructor, or class. We can change the access level of fields, constructors, methods, and class by applying the access modifier on it.

There are four types of Java access modifiers:

Private: The access level of a private modifier is only within the class. It cannot be accessed from outside the class.
Default: The access level of a default modifier is only within the package. It cannot be accessed from outside the package. If you do not specify any access level, it will be the default.
Protected: The access level of a protected modifier is within the package and outside the package through child class. If you do not make the child class, it cannot be accessed from outside the package.
Public: The access level of a public modifier is everywhere. It can be accessed from within the class, outside the class, within the package and outside the package.
Example:

public class Hello{
    private int demo;
    public void exampleMethod() {
    }
}

Declare Classes
In Java, a class is a blueprint or template for creating objects that define the properties and behaviors of the objects. A class can contain fields, methods, constructors, and other components that define its behavior. To declare a class in Java, use the class keyword followed by the class name.

Example:
public class Car {
    private String model;
    private int year;
    public void start() {
        //method body here
    }
}

Declare Interfaces
In Java, an interface is a collection of abstract methods and constants that define a contract between two or more components of a program. Interfaces are used to establish a common protocol that components can use to communicate with each other. To declare an interface in Java, use the interface keyword followed by the interface name.

Example:

public interface Animal {
    public void move();
    public void eat();
}

Declare Class Members
In Java, class members are the variables, methods, constructors, and other components that define the behavior of a class. Class members can be declared using various access modifiers, such as public, private, and protected.

Example:
public class Hello {
    private int Variable;
    public void Method() {
        //method body here
    }
}

Constructors, Deconstructors
In Java, a constructor is a special method that is used to initialize objects of a class. Constructors are called when an object is created and can be used to set the initial values of the object's fields. Java does not have a built-in deconstructor, but it does have a garbage collector that automatically frees memory when an object is no longer needed.

Example:

public class Student {
    private String name;
    private String class;
    private int age;
    public Car(String name, String class, int age) {
        this.name=name;
        this.class=class;
        this.age=age;
    }
}

Access Modifiers (Public, Private, Protected)
In Java, access modifiers are used to control the visibility and accessibility of class members. The three access modifiers in Java are public, private, and protected. Public members are accessible to all classes, private members are only accessible within the same class, and protected members are accessible within the same package and in subclasses.

Example:

public class ExampleClass {
    private int exampleVariable;
    public void exampleMethod() {
        //method body here
    }
}
Initialization Blocks
In Java, initialization blocks are used to initialize class variables and instance variables. Initialization blocks are executed before the constructors of the class 

public class ExampleClass {
    private static int exampleStaticVariable;
    private int exampleInstanceVariable;
    static {
        exampleStaticVariable = 0;
    }
    {
        exampleInstanceVariable = 0;
    }
}

Arrays, Enums
Arrays are used in Java to store a collection of elements of the same type. Arrays in Java are objects, and they can be of any primitive or reference type. Enums, short for enumerations, are a special data type in Java that allows you to define a set of named constants.

There are two types of array.
Single Dimensional Array

class array{
public static void main(String args[]){
int a[]=new int[3];//declaration and instantiation a[0]=10;//initialization a[1]=20; a[2]=70;
//traversing array
for(int i=0;i<a.length;i++)//length is the property of array
System.out.println(a[i]);
}}

Multidimensional Array
int[][] myNumbers = { {1, 2, 3, 4}, {5, 6, 7} };

Example:
int[] intArray = new int[10];
String[] stringArray = {"Apple", "Banana", "Grapes"};


enum ExampleEnum {
    ONE, TWO, THREE
}

Naming Conventions
Naming conventions are important in Java to make code more readable and maintainable. In general, class names should start with a capital letter, and variable and method names should start with a lowercase letter. Also, names should be descriptive and avoid abbreviations.

Example:
public class ExampleClass {
    private int exampleVariable;
    public void exampleMethod() {
        //method body here
    }
}