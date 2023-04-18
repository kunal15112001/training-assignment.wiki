# OOP In Java:

**OOP** stands for Object-Oriented Programming. Object-oriented programming (OOP) is a fundamental programming paradigm based on the concept of "classes" and “objects”.
Object-oriented programming has several advantages over procedural programming:
OOP is faster and easier to execute
OOP provides a clear structure for the programs
OOP helps to keep the Java code DRY "Don't Repeat Yourself", and makes the code easier to maintain, modify and debug
OOP makes it possible to create full reusable applications with less code and shorter development time.

To create a class, we use the keyword  class.

**Syntax of a class in Java:**

```java
class ClassName {
  // fields
  // methods
}
```

**Syntax of an object in Java:**

```java
public class Number {
int y = 10;
public static void main(String[] args) {
Number myObj = new Number();

System.out.println(myObj.y);
}

}
```

## Encapsulation:

Encapsulation is defined as the wrapping up of data under a single unit. It is the mechanism that binds together code and the data it manipulates. Another way to think about encapsulation is, that it is a protective shield that prevents the data from being accessed by the code outside this shield. 
To achieve this, you must:
declare class variables/attributes as private
provide public get and set methods to access and update the value of a private variable

**Example:**

```java

// Java program to demonstrate encapsulation
class Encapsulate {
	// private variables declared
	// these can only be accessed by
	// public methods of class
	private String geekName;
	private int geekRoll;
	private int geekAge;

	// get method for age to access
	// private variable geekAge
	public int getAge() { return geekAge; }

	// get method for name to access
	// private variable geekName
	public String getName() { return geekName; }

	// get method for roll to access
	// private variable geekRoll
	public int getRoll() { return geekRoll; }

	// set method for age to access
	// private variable geekage
	public void setAge(int newAge) { geekAge = newAge; }

	// set method for name to access
	// private variable geekName
	public void setName(String newName)
	{
		Name = newName;
	}
	// set method for roll to access
	// private variable geekRoll
	public void setRoll(int newRoll) {
       Roll = newRoll;
  }
}

public class TestEncapsulation {
	public static void main(String[] args)
	{
		Encapsulate obj = new Encapsulate();

		// setting values of the variables
		obj.setName("Kunal");
		obj.setAge(22);
		obj.setRoll(01);

		// Displaying values of the variables
		System.out.println("name: " + obj.getName());
		System.out.println("age: " + obj.getAge());
		System.out.println("roll: " + obj.getRoll());

		// Direct access of geekRoll is not possible
		// due to encapsulation
		// System.out.println("Geek's roll: " +
		// obj.geekName);
	}
}
```

## Inheritance:

Inheritance is the mechanism by which one class can be derived from another class, inheriting all of its properties and methods. The class that is being derived from is called the parent class or superclass, and the class that is being derived is called the child class or subclass. In Java, inheritance is achieved using the extends keyword. 

**For example:**

```java
class Animal{ 
void eat(){System.out.println("eating...");} 
}  
class Dog extends Animal{  
void bark(){System.out.println("barking...");}  
}  
class TestInheritance{ 
public static void main(String args[]){  
Dog d=new Dog();  
d.bark();  `
d.eat(); 
}}  
```

**Output:**

barking...
eating...

## Polymorphism:
The word polymorphism means having many forms. In simple words, we can define polymorphism as the ability of a message to be displayed in more than one form. In Java, polymorphism is achieved through the use of interfaces and inheritance.

One common example of polymorphism in Java is method overloading. Method overloading allows multiple methods with the same name but different parameter lists to coexist in a class. This means that a method can be called with different arguments, and the appropriate method will be selected and executed. 

**Example:**

```java

import java.io.*;

class MethodOverloadingEx {

	static int add(int a, int b)
	{
	return a + b;
	}

	static int add(int a, int b, int c)
	{
		return a + b + c;
	}

	public static void main(String args[])
	{
		System.out.println("add() with 2 parameters");
		System.out.println(add(4, 6));
		
		System.out.println("add() with 3 parameters");
		System.out.println(add(4, 6, 7));
	}
}
```
**Output**

add() with 2 parameters
10
add() with 3 parameters
17

Another common example of polymorphism in Java is method overriding. Method overriding occurs when a subclass provides its own implementation of a method that is already defined in its superclass. When a method is called on an object of the subclass, the subclass's implementation of the method will be executed instead of the superclass's implementation.

**example:**


```java

import java.io.*;

class Animal {

	void eat()
	{
		System.out.println("eat() method of base class");
		System.out.println("eating.");
	}
}

class Dog extends Animal {

	void eat()
	{
		System.out.println("eat() method of derived class");
		System.out.println("Dog is eating.");
	}
}

class MethodOverridingEx {

	public static void main(String args[])
	{
		Dog d1 = new Dog();
		Animal a1 = new Animal();

		d1.eat();
		a1.eat();

		Animal animal = new Dog();
		// eat() method of animal class is overridden by
		// base class eat()
		animal.eat();
	}
}
```

**Output**

eat() method of derived class

Dog is eating.

eat() method of base class

eating.

eat() method of derived class

Dog is eating.