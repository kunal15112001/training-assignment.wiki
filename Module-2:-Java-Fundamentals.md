# Java Fundamentals

## Introduction to java

Java is a Popular programming language developed in year 1995 by Sun Microsystems. James Gosling is known as the father of Java. Before Java, its name was Oak. Since Oak was already a registered company, so James Gosling and his team changed the name from Oak to Java.  The history of Java starts with the Java Green team (James, Gosling, Mike Sheridan, and Patrick Naughton), initiated this project to develop a language for digital devices such as set-top boxes, televisions, etc.

## Features of java
1. Simple and Familiar
Java language is simple to learn, understand, read, and write. Java contains the same syntax as C, and C++, so the programmers who are switching to Java will not face any problems.

2. Object-Oriented
Java is an Object Oriented Programming Language, which means in Java everything is written in terms of classes and objects. Another notable feature is that in Java the main() function is defined under a class.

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

### Simple Java Program

![image](https://user-images.githubusercontent.com/109821019/223326096-d9669b67-6ba7-446e-8950-14ff3ca041a4.png)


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

**Primitive data types -** includes byte, short, int, long, float, double, boolean and char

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

**Non-primitive data types -** such as Strings, Arrays, Classes, Interface etc.

Non-primitive data types are called reference types because they refer to objects.

The main difference between primitive and non-primitive data types are:

Primitive types are already defined in Java. Non-primitive types are created by the programmer and is not defined by Java (except for String).
Non-primitive types can be used to call methods to perform certain operations, while primitive types cannot.
A primitive type has always a value, while non-primitive types can be null.
A primitive type starts with a lowercase letter, while non-primitive types starts with an uppercase letter.
The size of a primitive type depends on the data type, while non-primitive types have all the same size.

## Java Type Casting
Type casting is when you assign a value of one primitive data type to another type.

In Java, there are two types of casting:

**Widening Casting (automatically) -** converting a smaller type to a larger type size
byte -> short -> char -> int -> long -> float -> double

**Narrowing Casting (manually) -** converting a larger type to a smaller size type
double -> float -> long -> int -> char -> short -> byte

### Widening Casting
Widening casting is done automatically when passing a smaller size type to a larger size type:
Example

![image](https://user-images.githubusercontent.com/109821019/223326257-9dac2c99-69d0-4301-8db0-b66a292ca95d.png)


### Narrowing casting
Narrowing casting must be done manually by placing the type in parentheses in front of the value:

Example:

![image](https://user-images.githubusercontent.com/109821019/223326353-52a94ebc-2feb-4f3d-b527-995dc1e1b480.png)



## Declarations and Access Controls

In Java, declarations and access control are used to specify how variables, methods, and classes can be accessed or used in a program.
A declaration is a statement that creates a variable, constant, or method in a program.

**Access Controls:**

The access Controls in Java specifies the accessibility or scope of a field, method, constructor, or class. We can change the access level of fields, constructors, methods, and class by applying the access modifier on it.

**There are four types of Java access modifiers:**

**Private:** The access level of a private modifier is only within the class. It cannot be accessed from outside the class.

**Default:** The access level of a default modifier is only within the package. It cannot be accessed from outside the package. If you do not specify any access level, it will be the default.

**Protected:** The access level of a protected modifier is within the package and outside the package through child class. If you do not make the child class, it cannot be accessed from outside the package.

**Public:** The access level of a public modifier is everywhere. It can be accessed from within the class, outside the class, within the package and outside the package.

Example:

![image](https://user-images.githubusercontent.com/109821019/223326481-718c59e7-d6cd-4703-a6ae-fc1b0b432699.png)


**Declare Classes**
In Java, a class is a blueprint or template for creating objects that define the properties and behaviors of the objects. A class can contain fields, methods, constructors, and other components that define its behavior. To declare a class in Java, use the class keyword followed by the class name.

Example:

![image](https://user-images.githubusercontent.com/109821019/223326572-2b678bf2-444d-418e-a54a-e08a0a85edba.png)


**Declare Interfaces**
In Java, an interface is a collection of abstract methods and constants that define a contract between two or more components of a program. Interfaces are used to establish a common protocol that components can use to communicate with each other. To declare an interface in Java, use the interface keyword followed by the interface name.

Example:

![image](https://user-images.githubusercontent.com/109821019/223326614-0b941ec2-6e7a-43cc-9b80-442495499774.png)


**Declare Class Members**
In Java, class members are the variables, methods, constructors, and other components that define the behavior of a class. Class members can be declared using various access modifiers, such as public, private, and protected.

Example:

![image](https://user-images.githubusercontent.com/109821019/223326682-120e960b-6e77-4a78-aa58-a71167fafd9c.png)


**Constructors, Deconstructors**
In Java, a constructor is a special method that is used to initialize objects of a class. Constructors are called when an object is created and can be used to set the initial values of the object's fields. Java does not have a built-in deconstructor, but it does have a garbage collector that automatically frees memory when an object is no longer needed.

Example:

![image](https://user-images.githubusercontent.com/109821019/223326747-fbfe022d-7d9a-4fb5-b5e9-8983bb0fd2dc.png)


**Access Modifiers (Public, Private, Protected)**
In Java, access modifiers are used to control the visibility and accessibility of class members. The three access modifiers in Java are public, private, and protected. Public members are accessible to all classes, private members are only accessible within the same class, and protected members are accessible within the same package and in subclasses.

Example:

![image](https://user-images.githubusercontent.com/109821019/223326860-13ac5069-7dca-4f46-b75f-9432bb17ab2f.png)


**Initialization Blocks**
Instance Initializer block is used to initialize the instance data member. It run each time when object of the class is created.


**Arrays, Enums**
Arrays are used in Java to store a collection of elements of the same type. Arrays in Java are objects, and they can be of any primitive or reference type. 
There are two types of array:-

**Single Dimensional Array**

![image](https://user-images.githubusercontent.com/109821019/223327981-ee493a96-b3a2-4753-b544-447f3d7a5ed3.png)


**Multidimensional Array**

int[][] myNumbers = { {1, 2, 3, 4}, {5, 6, 7} };

Enums, short for enumerations, are a special data type in Java that allows you to define a set of named constants.
Example:

![image](https://user-images.githubusercontent.com/109821019/223328324-23075a3e-1279-42e9-87d8-64780d69ebd9.png)


**Naming Conventions:**

Naming conventions are important in Java to make code more readable and maintainable. 

**Class:** It should start with the uppercase letter.
It should be a noun such as Color, Button, System, Thread, etc.

```java
public class Employee
{
//code snippet
}
```

**Interface:** It should start with the uppercase letter.
It should be an adjective such as Runnable, ActionListener.


```java
interface Printable
{
//code snippet
}
```

**Method:** It should start with lowercase letter.
It should be a verb such as main(), print(), println().
If the name contains multiple words, start it with a lowercase letter followed by an uppercase letter such as actionPerformed().	

```java
class Employee
{
// method
void draw()
{
//code snippet
}
}
```

**Variable:** It should start with a lowercase letter such as name, address.
It should not start with the special characters like & (ampersand), $ (dollar), _ (underscore).
If the name contains multiple words, start it with the lowercase letter followed by an uppercase letter such as firstName, lastName.

Avoid using one-character variables such as x, y, z.	

```java
class Employee
{
// variable
int id;
//code snippet
}
```


Example:

![image](https://user-images.githubusercontent.com/109821019/223328456-9a6b3108-70dd-4a25-93d7-bb4bf0af46f0.png)

## Operators:

**Instanceof:**

instanceof is a binary operator we use to test if an object is of a given type. The result of the operation is either true or false. It's also known as a type comparison operator because it compares the instance with the type.

Syntax- objectName instanceOf className;

Here, if objectName is an instance of className, the operator returns true. Otherwise, it returns false.

Code:

```Java
class Simple{  

 public static void main(String args[]){  

 Simple s=new Simple();  

 System.out.println(s instanceof Simple1);//true  
 }  
}  
```

**Conditional:**
In Java, conditional operators check the condition and decides the desired result on the basis of both conditions.

**Types of Conditional Operator**

There are three types of the conditional Operators:
Conditional AND,
Conditional OR, Ternary Operator

<table class="alt">
<tbody><tr>
<th>Operator</th>
<th>Symbol</th>
</tr>
<tr>
<td>Conditional or Logical AND</td>
<td>&amp;&amp;</td>
</tr>
<tr>
<td>Conditional or Logical OR</td>
<td>||</td>
</tr>
<tr>
<td>Ternary Operator</td>
<td>?:</td>
</tr>
</tbody></table>


### Conditional AND

The operator is applied between two Boolean expressions. It is denoted by the two AND operators (&&). It returns true if and only if both expressions are true, else returns false.

<table class="alt">
<tbody><tr>
<th>Expression1</th>
<th>Expression2</th>
<th>Expression1 &amp;&amp; Expression2</th>
</tr>
<tr>
<td>True</td>
<td>False</td>
<td>False</td>
</tr>
<tr>
<td>False</td>
<td>True</td>
<td>False</td>
</tr>
<tr>
<td>False</td>
<td>False</td>
<td>False</td>
</tr>
<tr>
<td>True</td>
<td>True</td>
<td>True</td>
</tr>
</tbody></table>

Code:

 ```Java
      public class AndExample{

         public static void main(String args[]) {

              int age = 17;

              string gender = "Female";

               if((13<=age<=18) && (gender==female)){

                  System.out.println("Teenage girl" );

                }else{

                  System.out.println("Boy" );

               }

             }

        }
```

### Conditional OR
The operator is applied between two Boolean expressions. It is denoted by the two OR operator (||). It returns true if any of the expression is true, else returns false.
<table class="alt">
<tbody><tr>
<th>Expression1</th>
<th>Expression2</th>
<th>Expression1 || Expression2</th>
</tr>
<tr>
<td>True</td>
<td>True</td>
<td>True</td>
</tr>
<tr>
<td>True</td>
<td>False</td>
<td>True</td>
</tr>
<tr>
<td>False</td>
<td>True</td>
<td>True</td>
</tr>
<tr>
<td>False</td>
<td>False</td>
<td>False</td>
</tr>
</tbody></table>

Code:

```Java
  public  class OrExample {

      public  static  void main(String args[]) {

          int marks = 75;

          bool builtprojects = false;

          if(marks>70 || builtprojects){

             System.out.println("Eligible for Camp");

          }else{

              System.out.println("Not Eligible");

          }
         
      }

     }
```

### Conditional Ternary
ternary operator (? :) consists of three operands. It is used to evaluate Boolean expressions. The operator decides which value will be assigned to the variable. It is the only conditional operator that accepts three operands. 

Syntax:
variable = (condition) ? expression1 : expression2  

![image](https://user-images.githubusercontent.com/109821019/229687750-3c7fdae6-2d46-40d0-9fbe-2fd69940f317.png)

Code:

```Java
public class OperatorExample {

      public  static void main(String args[]) {

          int ans, a=5;

          ans = a > 0 ? a : 0;

          System.out.println(ans);

      }

     }
```

### Logical Operators
Logical operators are used to check whether an expression is true or false. They are used in decision making.
<tbody>
			<tr>
				<th>Operator</th>
				<th>Example</th>
				<th>Meaning</th>
			</tr>
			<tr>
				<td><code>&amp;&amp;</code> (Logical AND)</td>
				<td>expression1 <strong>&amp;&amp;</strong> expression2</td>
				<td><code>true</code> only if both <var>expression1</var> and <var>expression2</var> are <code>true</code></td>
			</tr>
			<tr>
				<td><code>||</code> (Logical OR)</td>
				<td>expression1 <strong>||</strong> expression2</td>
				<td><code>true</code> if either <var>expression1</var> or <var>expression2</var> is <code>true</code></td>
			</tr>
			<tr>
				<td><code>!</code> (Logical NOT)</td>
				<td><strong>!</strong>expression</td>
				<td><code>true</code> if <var>expression</var> is <code>false</code> and vice versa</td>
			</tr>
		</tbody>

Example:

```Java
    class Main {
    public static void main(String[] args) {

    // && operator
    System.out.println((5 > 3) && (8 > 5));  // true
    System.out.println((5 > 3) && (8 < 5));  // false

    // || operator
    System.out.println((5 < 3) || (8 > 5));  // true
    System.out.println((5 > 3) || (8 < 5));  // true
    System.out.println((5 < 3) || (8 < 5));  // false

    // ! operator
    System.out.println(!(5 == 3));  // true
    System.out.println(!(5 > 3));  // false
  }
}
```

### Arithmetic:
Arithmetic operators are used to perform arithmetic operations on variables and data.

<table class="alt">
<tbody><tr>
<th>Operator</th>
<th>Operation</th>
</tr>
<tr>
<td>+</td>
<td>Addition</td>
</tr>
<tr>
<td>-</td>
<td>Subtraction</td>
</tr>
<tr>
<td>*</td>
<td>Multiplication</td>
</tr>
<tr>
<td>/</td>
<td>Division</td>
</tr>
<tr>
<td>%</td>
<td>Modulo</td>
</tr>
</tr>
</tbody></table>

Code:

```Java
  class Main {
    public static void main(String[] args) {
  
    // declare variables
    int a = 12, b = 5;

    // addition operator
    System.out.println("a + b = " + (a + b));

    // subtraction operator
    System.out.println("a - b = " + (a - b));

    // multiplication operator
    System.out.println("a * b = " + (a * b));

    // division operator
    System.out.println("a / b = " + (a / b));

    // modulo operator
    System.out.println("a % b = " + (a % b));
  }
}
```

## Control Flow Statements

Java compiler executes the code from top to bottom. The statements in the code are executed according to the order in which they appear. Java provides statements that can be used to control the flow of Java code. Such statements are called control flow statements.

Java provides three types of control flow statements.

**Decision Making statements :**  
Decision-making statements decide which statement to execute and when. Decision-making statements evaluate the Boolean expression and control the program flow depending upon the result of the condition provided. There are two types of decision-making statements in Java, i.e., If statement and switch statement.

**1. if statements:**
"if" statement is used to evaluate a condition. The control of the program is diverted depending upon the specific condition. The condition of the If statement gives a Boolean value, either true or false.
There are Four types of if Statements

a. Simple if statement
b. if-else statement
c. if-else-if ladder
d. Nested if-statement

a. Simple if statement:
It is the most basic statement among all control flow statements in Java. It evaluates a Boolean expression and enables the program to enter a block of code if the expression evaluates to true.

Syntax for if statement:-

```Java
if(condition) {    

statement 1; //executes when condition is true   

}
```


b. if-else statement:
The if statement executes a certain section of code if the test expression is evaluated to true. However, if the test expression is evaluated to false, it does nothing. In this case, we can use an optional else block. Statements inside the body of else block are executed if the test expression is evaluated to false. This is known as the if-else statement in Java.

Syntax:

```Java
if(condition) {    
statement 1; //executes when condition is true   `
}
else{
statement 2; //executes when condition is false   `
}
```

c. if-else-if ladder:
The if-else-if statement contains the if-statement followed by multiple else-if statements. In other words, we can say that it is the chain of if-else statements that create a decision tree where the program may enter in the block of code where the condition is true. We can also define an else statement at the end of the chain.

Syntax of if-else-if statement is given below.

```Java
if(condition 1) {   
statement 1; //executes when condition 1 is true   `
}  
else if(condition 2) { 
statement 2; //executes when condition 2 is true   `
}  
else {  
statement 2; //executes when all the conditions are false   
} 
```


d. Nested if-statement:-
In nested if-statements, the if statement can contain a if or if-else statement inside another if or else-if statement.

Syntax of Nested if-statement is.

```Java
if(condition 1) {    
statement 1; //executes when condition 1 is true 
if(condition 2) {  
statement 2; //executes when condition 2 is true   
}  
else{  
statement 2; //executes when condition 2 is false   
}  
}  
```

**2. switch statement**
In Java, Switch statements are similar to if-else-if statements. The switch statement contains multiple blocks of code called cases and a single case is executed based on the variable which is being switched. The switch statement is easier to use instead of if-else-if statements. It also enhances the readability of the program.

Syntax:

```Java
switch (expression){  

    case value1:  

     statement1;  

     break;  
    .  
    .  
    .  

    case valueN:  

     statementN;  

     break;  

    default:  
     default statement;  
} 
```

**Loop statements**
The Java for loop is used to iterate a part of the program several times. If the number of iteration is fixed, it is recommended to use for loop.

Types of loops in Java are:-

* **while loop:**
A while loop in java programming repeatedly executes a target statement as long as a given condition is true. 

Syntax:

```Java
while (boolean condition)
{
statements..
}
```

* **do while loop:** The do-while loop checks the condition at the end of the loop after executing the loop statements. When the number of iteration is not known and we have to execute the loop at least once, we can use do-while loop.

It is also known as the exit-controlled loop since the condition is not checked in advance.

Syntax:

 ```Java
do{
statements..
  }
while (condition);
```

* **for loop:** Java for loop is used to run a block of code for a certain number of times. 
Syntax:

```Java
for (initialization condition; testing condition;increment/decrement)
{
statement(s)
}
```

* **Enhanced for loop:** the for-each loop is used to iterate through elements of arrays and collections. It is also known as the enhanced for loop.

Syntax:

```Java
for(dataType item : array) {
    ...
}
```

**Break/Continue:-**

**Break:** The break statement in java is used to terminate from the loop immediately. When a break statement is encountered inside a loop, the loop iteration stops there, and control returns from the loop immediately to the first statement after the loop.

Example:
 
```Java
class Main{
  public static void main(String[] args)
	{
	    for (int i = 0; i < 10; i++) {
		// Terminate the loop when i is 5
		if (i == 5)
                break;
           System.out.print(i+" ");
       }
       System.out.print("Out of Loop");
      }
}
```

Output: 1 2 3 4 Out of loop


**Continue:** The continue statement in Java is used to skip the current iteration of a loop. We can use continue statement inside any types of loops such as for, while, and do-while loop. Basically continue statements are used in the situations when we want to continue the loop but do not want the remaining statement after the continue statement.

Example:

```Java
class Demo {
	public static void main(String args[])
	{
		for (int i = 0; i < 10; i++) {
			if (i == 2)
                        continue;
			System.out.print(i + " ");
		}
	}
   }
```

Output: 0 1 3 4 5 6 7 8 9 


## Exceptions

An exception is an event, which occurs during the execution of a program, that disrupts the normal flow of the program's instructions. 

**Exception Handling**: An exception is an error event that can happen during the execution of a program and disrupts its normal flow. Java provides a robust and object-oriented way to handle exception scenarios known as Java Exception Handling. The Exception Handling in Java is one of the powerful mechanism to handle the runtime errors so that the normal flow of the application can be maintained.

**Using Try-Catch and Try-with-Resource**

The try-catch block in Java is used to catch exceptions that may be thrown by a piece of code. The code that might throw an exception is enclosed in the try block, and the code that handles the exception is enclosed in the catch block.

Example:

```Java
try {
    // Code that might throw an exception`
} catch (ExceptionType e) {
   // Code that handles the exception`
}
```

<html>
<body>
<!--StartFragment-->

Keyword | Description
-- | --
try | The "try" keyword is used to specify a block where we should place an exception code. It means we can't use try block alone. The try block must be followed by either catch or finally.
catch | The "catch" block is used to handle the exception. It must be preceded by try block which means we can't use catch block alone. It can be followed by finally block later.

<!--EndFragment-->
</body>
</html>

**Try With resources:** try-with-resources block is used to automatically close resources that are opened in the try block. The try-with-resources statement ensures that each resource is closed at the end of the statement execution.

Example:

```Java
try (BufferedReader reader = new BufferedReader(new FileReader("file.txt"))) {
// Code that reads from the file
} catch (IOException e) {
// Code that handles the exception
}
```

**Finally**
The finally block in Java is used to execute code that should always be executed, regardless of whether an exception is thrown or not. The finally block is typically used to release resources that were acquired in the try block.

Example:

```Java
try {
    // Code that might throw an exception`
    } catch (ExceptionType e) {
    // Code that handles the exception`
} finally {
    // Code that is always executed`
}
```

**Exception Hierarchy**

The Java exception hierarchy is a tree-like structure that represents the relationships between different types of exceptions. At the top of the hierarchy is the Throwable class, which has two subclasses: Error and Exception. Error objects represent serious errors that cannot be handled by the program, while Exception objects represent less serious errors that can be handled by the program.

![image](https://user-images.githubusercontent.com/109821019/229741260-bf78e413-cfe0-46e6-8892-b9640848f3cc.png)

**Custom Exception**

We can create our own exceptions that are derived classes of the Exception class. Creating our own Exception is known as custom exception or user-defined exception. Basically, Java custom exceptions are used to customize the exception according to user need. Using the custom exception, we can have your own exception and message. 

```Java
public class MyException extends Exception {
    public MyException(String message) {
        super(message);
   }
}
try 
{
// Code that might throw a MyException
} catch (MyException e) {
// Code that handles the exception`
}
```