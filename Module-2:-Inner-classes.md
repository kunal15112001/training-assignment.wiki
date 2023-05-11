## Java Inner class

**Java inner class** or nested class is a class that is declared inside the class or interface. We use inner classes to logically group classes and interfaces in one place to be more readable and maintainable. it can access all the members of the outer class, including private data members and methods.

**Syntax of Inner class**

```java

class OuterClass {
    // ...
    class NestedClass {
        // ...
    }
}
```

**Advantages of Inner classes:**

* Nested classes represent a particular type of relationship that is it can access all the members (data members and methods) of the outer class, including private.
* Nested classes are used to develop more readable and maintainable code because it logically group classes and interfaces in one place only.
* Code Optimization: It requires less code to write.
### Types of Inner class

There are Four types of nested classes you can create in Java.

* **Non-static nested class (inner class):** 

This is a class that is defined inside another class and can access to all members of the enclosing class, including private members.

```java
public class OuterClass {
    private int x=10;

    public class InnerClass {
        public void display() {
          System.out.println(x); // Inner class can access outer class's field
        }
    }
}
```

* **Static nested class:** A static nested class is similar to a inner class but is declared as static. It does not have access to the enclosing class's instance variables and methods. But it can still access static members of enclosing class.

**Example:**

```java
public class OuterClass {
    private static int x=10;

    public static class InnerClass {
        void display() {
          System.out.println(x); // Nested class can access outer class's static field
        }
    }
}
```

* **Method Local Inner Classes:** A local inner class is defined as a method or a block of code. It is not accessible outside the block in which it is defined. A local inner class has access to local variable and parameters of method of block but they must be final.

```java
public class OuterClass {
    void display(){
      final int x = 10;
      class InnerClass {
        void print(){
           System.out.println(x);
         }
      }
      InnerClass inner = new Inner class();
      innner.print();
```

* **Anonymous Inner Classes:** Java anonymous inner class is an inner class without a name and for which only a single object is created.

```java
public class OuterClass {
    public void printMessage() {
        Runnable r = new Runnable() {
            public void run() {
                System.out.println("Anonymous class running");
            }
        };
        r.run();
    }
}
 ```
