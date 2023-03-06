# OOP In Java:
OOP stands for Object-Oriented Programming. Object-oriented programming (OOP) is a fundamental programming paradigm based on the concept of "classes" and “objects”.
Object-oriented programming has several advantages over procedural programming:
OOP is faster and easier to execute
OOP provides a clear structure for the programs
OOP helps to keep the Java code DRY "Don't Repeat Yourself", and makes the code easier to maintain, modify and debug
OOP makes it possible to create full reusable applications with less code and shorter development time.

To create a class, we use the keyword  class.

`Syntax of a class in Java:`
`class ClassName {`
  `// fields`
  `// methods`
`}`

Syntax of an object in Java:

`public class Number {`

`int y = 10;`

`public static void main(String[] args) {`

`Number myObj = new Number();`

`System.out.println(myObj.y);`

`}`

`}`


Exceptions in Java
Exceptions in Java are a way of handling errors and unexpected situations in a program. When an error occurs, an exception object is created and thrown by the Java runtime system. If the exception is not caught and handled, the program will terminate with an error message.

Using Try-Catch and Try-with-Resource
The try-catch block in Java is used to catch exceptions that may be thrown by a piece of code. The code that might throw an exception is enclosed in the try block, and the code that handles the exception is enclosed in the catch block.

Example:

try {
    // Code that might throw an exception
} catch (ExceptionType e) {
    // Code that handles the exception
}
The try-with-resources block is used to automatically close resources that are opened in the try block. The resources must implement the AutoCloseable interface.

Example:

try (BufferedReader reader = new BufferedReader(new FileReader("file.txt"))) {
    // Code that reads from the file
} catch (IOException e) {
    // Code that handles the exception
}
Finally
The finally block in Java is used to execute code that should always be executed, regardless of whether an exception is thrown or not. The finally block is typically used to release resources that were acquired in the try block.

Example:

try {
    // Code that might throw an exception
} catch (ExceptionType e) {
    // Code that handles the exception
} finally {
    // Code that is always executed
}
Exception Hierarchy
The Java exception hierarchy is a tree-like structure that represents the relationships between different types of exceptions. At the top of the hierarchy is the Throwable class, which has two subclasses: Error and Exception. Error objects represent serious errors that cannot be handled by the program, while Exception objects represent less serious errors that can be handled by the program.

Exception has many subclasses, such as IOException, NullPointerException, NumberFormatException, and so on.

Creating a Custom Exception
In Java, it is possible to create your own exception classes by extending the Exception class or one of its subclasses. Custom exceptions are useful when you want to create a specific type of exception that is not covered by the standard Java exception classes.

Example:

public class MyException extends Exception {
    public MyException(String message) {
        super(message);
    }
}

try {
    // Code that might throw a MyException
} catch (MyException e) {
    // Code that handles the exception
}