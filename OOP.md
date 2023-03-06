# OOP In Java:
OOP stands for Object-Oriented Programming. Object-oriented programming (OOP) is a fundamental programming paradigm based on the concept of "classes" and “objects”.
Object-oriented programming has several advantages over procedural programming:
OOP is faster and easier to execute
OOP provides a clear structure for the programs
OOP helps to keep the Java code DRY "Don't Repeat Yourself", and makes the code easier to maintain, modify and debug
OOP makes it possible to create full reusable applications with less code and shorter development time.

To create a class, we use the keyword  class.

Syntax of a class in Java:
class ClassName {
  // fields
  // methods
}

Syntax of an object in Java:

public class Number {
int y = 10;
public static void main(String[] args) {
Number myObj = new Number();

System.out.println(myObj.y);
}

}
## Encapsulation:
Encapsulation is defined as the wrapping up of data under a single unit. It is the mechanism that binds together code and the data it manipulates. Another way to think about encapsulation is, that it is a protective shield that prevents the data from being accessed by the code outside this shield. 
To achieve this, you must:
declare class variables/attributes as private
provide public get and set methods to access and update the value of a private variable

Example:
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
		geekName = newName;
	}

	// set method for roll to access
	// private variable geekRoll
	public void setRoll(int newRoll) { geekRoll = newRoll; }
}

public class TestEncapsulation {
	public static void main(String[] args)
	{
		Encapsulate obj = new Encapsulate();

		// setting values of the variables
		obj.setName("Harsh");
		obj.setAge(19);
		obj.setRoll(51);

		// Displaying values of the variables
		System.out.println("Geek's name: " + obj.getName());
		System.out.println("Geek's age: " + obj.getAge());
		System.out.println("Geek's roll: " + obj.getRoll());

		// Direct access of geekRoll is not possible
		// due to encapsulation
		// System.out.println("Geek's roll: " +
		// obj.geekName);
	}
}

## Inheritance:
Inheritance is the mechanism by which one class can be derived from another class, inheriting all of its properties and methods. The class that is being derived from is called the parent class or superclass, and the class that is being derived is called the child class or subclass. In Java, inheritance is achieved using the extends keyword. 
For example:

class Animal{  
void eat(){System.out.println("eating...");}  
}  
class Dog extends Animal{  
void bark(){System.out.println("barking...");}  
}  
class TestInheritance{  
public static void main(String args[]){  
Dog d=new Dog();  
d.bark();  
d.eat();  
}}  

Output:
barking...
eating...

## Polymorphism:
The word polymorphism means having many forms. In simple words, we can define polymorphism as the ability of a message to be displayed in more than one form. In Java, polymorphism is achieved through the use of interfaces and inheritance.

One common example of polymorphism in Java is method overloading. Method overloading allows multiple methods with the same name but different parameter lists to coexist in a class. This means that a method can be called with different arguments, and the appropriate method will be selected and executed. Example:
public class Calculator {
    public int add(int a, int b) {
        return a + b;
    }
    
    public double add(double a, double b) {
        return a + b;
    }
}
In the example, we have a Calculator class that defines two add() methods. One takes two int parameters, and the other takes two double parameters. When we call the add() method with int parameters, the first method will be called, and when we call it with double parameters, the second method will be called. This is an example of polymorphism because the same method name is being used to perform different operations, depending on the types of the arguments.
Another common example of polymorphism in Java is method overriding. Method overriding occurs when a subclass provides its own implementation of a method that is already defined in its superclass. When a method is called on an object of the subclass, the subclass's implementation of the method will be executed instead of the superclass's implementation. Here's an example:

public class Animal {
    public void makeSound() {
        System.out.println("Animal is making a sound...");
    }
}

public class Dog extends Animal {
    @Override
    public void makeSound() {
        System.out.println("Dog is barking...");
    }
}
=In above example, we have an Animal class with a makeSound() method, and a Dog class that overrides the makeSound() method to provide its own implementation. When we call the makeSound() method on a Dog object, the Dog class's implementation of the method will be executed, instead of the Animal class's implementation. This is another example of polymorphism, because the same method name is being used to perform different operations, depending on the type of the object.