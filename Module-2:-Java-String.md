# Introduction to String
Strings are a sequence of characters. In Java programming language, strings are treated as objects.

Creating Strings
The most direct way to create a string is to write −

String greeting = "Hello";

is same as:

char[] greeting ={'H','e','l','l','o'};  
String s=new String(ch);

example:

```Java
public class StringDemo {

   public static void main(String args[]) {
      char[] helloArray = { 'h', 'e', 'l', 'l', 'o'};
      String helloString = new String(helloArray);  
      System.out.println( helloString );
   }
}
```

There are a lots of methods to perform operations on strings like concat(), charAt(), compareTo(), length(), equals(), isEmpty, split(), substring() etc.

**concat():**
The Java String class concat() method combines specified string at the end of this string. It returns a combined string. It is like appending another string.

Example: 

```Java
public class ConcatExample{
public static void main(String args[]){
String s1="Hello";
s1 = s1.concat("Java");
System.out.println(s1);
}}   
```
Output: HelloJava

**charAt():** The Java String class charAt() method returns a char value at the given index number. It returns **StringIndexOutOfBoundsException**, if the given index number is greater than or equal to this string length or a negative number.

Example:

```Java
public class CharAtExample{  
public static void main(String args[]){  
String name="Kunal";  
char ch=name.charAt(3);//returns the char value at the 3rd index  
System.out.println(ch);  
}}  
```

Output: a

**compareTo():** The Java String class compareTo() method compares the given string with the current string lexicographically. It returns a positive number, negative number, or 0.

```
if s1 > s2, it returns positive number  
if s1 < s2, it returns negative number  
if s1 == s2, it returns 0  
```

Example:

```Java
public class CompareToExample{  
public static void main(String args[]){  
String s1="hello";  
String s2="hello";  
String s3="meklo";  
String s4="hemlo";  
String s5="flag";  
System.out.println(s1.compareTo(s2));//0 because both are equal  
System.out.println(s1.compareTo(s3));//-5 because "h" is 5 times lower than "m"  
System.out.println(s1.compareTo(s4));//-1 because "l" is 1 times lower than "m"  
}
}
```


**length():** The Java String class length() method finds the length of a string.

Example:

```Java
public class LengthExample{  
public static void main(String args[]){  
String s1="java";  
String s2="python";  
System.out.println("string length is: "+s1.length());//4 is the length of java string  
System.out.println("string length is: "+s2.length());//6 is the length of python string  
}}  
```

**equals():** The Java String class equals() method compares the two given strings based on the content of the string. If any character is not matched, it returns false. If all characters are matched, it returns true.

Example:

```Java
public class EqualsExample{  
public static void main(String args[]){  
String s1="javatpoint";  
String s2="javatpoint";  
String s3="JAVATPOINT";  
String s4="python";  
System.out.println(s1.equals(s2));//true because content and case is same  
System.out.println(s1.equals(s3));//false because case is not same  
System.out.println(s1.equals(s4));//false because content is not same  
}}  
```

**isEmpty:**
The Java String class isEmpty() method checks if the input string is empty or not. Note that here empty means the number of characters contained in a string is zero.

Example:
```Java
public class IsEmptyExample{  
public static void main(String args[]){  
String s1="";  
String s2="javatpoint";  
  
System.out.println(s1.isEmpty());  
System.out.println(s2.isEmpty());  
}}  
```

**split():** The java string split() method splits this string against given regular expression and returns a char array.

Example

```Java
class Main {
  public static void main(String[] args) {
    String text = "Java is a programming language";

    String[] result = text.split(" ");

    System.out.print("result = ");
    for (String str : result) {
      System.out.print(str + ", ");
    }
  }
}
```
Output: result = Java, is, a, programming, language,


**substring():**
The Java String class substring() method returns a part of the string.

We pass beginIndex and endIndex number position in the Java substring method where beginIndex is inclusive, and endIndex is exclusive. In other words, the beginIndex starts from 0, whereas the endIndex starts from 1.

Example

```Java
public class SubstringExample{  
public static void main(String args[]){  
String s1="Kunal";  
System.out.println(s1.substring(2,4));//returns na  
System.out.println(s1.substring(2));//returns nal  
}}  

```

The java.lang.String class implements Serializable, Comparable and CharSequence interfaces.

## StringBuffer

**StringBuffer Class:** Java StringBuffer class is used to create mutable (modifiable) String objects. The StringBuffer class in Java is the same as String class except it is mutable which means it can be changed.

 StringBuffer str = new StringBuffer(); 

Example:To implement the StringBuffer class

```Java
class StringBuffer{  
public static void main(String args[]){  
StringBuffer buffer = new StringBuffer("Hello");  
buffer.append("Java");//now original string is changed  
System.out.println(buffer);//prints Hello Java  
}  
}  
```

Output:

Hello Java

String Buffer have methods like append, Insert, replace , delete,

**StringBuffer insert() Method**: The insert() method inserts the given String with this string at the given position.


```Java
class StringBufferExample{  
public static void main(String args[]){  
StringBuffer buffer = new StringBuffer("Hello ");  
buffer.insert(1,"Java");//now original string is changed  
System.out.println(buffer);//prints HJavaello  
}  
}  
```

**StringBuffer replace() Method**
The replace() method replaces the given String from the specified beginIndex and endIndex.


```Java
class StringBufferExample3{  
public static void main(String args[]){  
StringBuffer buffer = new StringBuffer("Hello");  
buffer.replace(1,3,"Java");  
System.out.println(buffer);//prints HJavalo  
}  
}  
```

**StringBuffer delete() Method**
The delete() method of the StringBuffer class deletes the String from the specified beginIndex to endIndex.

```Java
class StringBufferExample4{  
public static void main(String args[]){  
StringBuffer buffer = new StringBuffer("Hello");  
buffer.delete(1,3);  
System.out.println(buffer);//prints Hlo  
}  
}  
```

Output:
Hlo 

**StringBuffer reverse() Method**
The reverse() method of the StringBuilder class reverses the current String.

```Java
class StringBufferExample5{  
public static void main(String args[]){  
StringBuffer buffer = new StringBuffer("Hello");  
buffer.reverse();  
System.out.println(buffer);//prints olleH  
}  
}  
```

Output: olleH

## StringBuilder

**StringBuilder Class:** Java StringBuilder class is used to create mutable (modifiable) String. The Java StringBuilder class is same as StringBuffer class except that it is non-synchronized. The function of StringBuilder is very much similar to the StringBuffer class.

StringBuilder str = new StringBuilder();

Example: The following is an example which implements the StringBuilder class.

```Java
class StringBuilder{  
public static void main(String args[]){  
StringBuilder builder =new StringBuilder("Hello ");  
builder.append("Java");//now original string is changed  
System.out.println(builder);//prints Hello Java  
}  
}  
```
Output:

Hello Java

String Builder have similar methods as String Buffer but StringBuilder have capacity() method as well.

**StringBuilder capacity() method**
The capacity() method of StringBuilder class returns the current capacity of the Builder. The default capacity of the Builder is 16. If the number of character increases from its current capacity, it increases the capacity by (oldcapacity*2)+2. For example if your current capacity is 16, it will be (16*2)+2=34.

Example:

```Java
class StringBuilderExample{    
public static void main(String args[]){    
StringBuilder sb=new StringBuilder();    
System.out.println(sb.capacity());//default 16    
sb.append("Hello");    
System.out.println(sb.capacity());//now 16    
sb.append("Java is my favourite language");    
System.out.println(sb.capacity());//now (16*2)+2=34 i.e (oldcapacity*2)+2    
}    
}    
```

## Difference Between StringBuffer and StringBuilder

<table class="table table-bordered"><thead><tr><th style="width: 8.7075%;">Sr. No.</th><th style="text-align: center; width: 10.8843%;">Key</th><th style="text-align:center;">String Buffer</th><th style="text-align:center;">String Builder</th></tr></thead><tbody><tr><td style="text-align: center; width: 8.7075%;"><span style="font-weight: 400;">1</span><br></td><td style="text-align: center; width: 10.8843%;"><span style="font-weight: 400;">Basic</span><br></td><td><span style="font-weight: 400;">StringBuffer was introduced with the initial release of Java&nbsp;</span><br></td><td><span style="font-weight: 400;">It was introduced in Java 5</span><br></td></tr><tr><td style="text-align: center; width: 8.7075%;"><span style="font-weight: 400;">2</span><br></td><td style="width: 10.8843%;"><span style="font-weight: 400;">Synchronized</span><br></td><td><span style="font-weight: 400;">It is synchronized&nbsp;</span><br></td><td><span style="font-weight: 400;">It is not synchronized&nbsp;</span><br></td></tr><tr><td style="text-align: center; width: 8.7075%;">3</td><td style="text-align: center; width: 10.8843%;"><span style="font-weight: 400;">Performance&nbsp;</span><br></td><td><span style="font-weight: 400;">It is thread-safe. So, multiple threads can’t access at the same time, therefore, it is slow.</span><br></td><td><span style="font-weight: 400;">It is not thread-safe hence faster than String Buffer&nbsp;</span><br></td></tr><tr><td style="text-align: center; width: 8.7075%;">4</td><td style="text-align: center; width: 10.8843%;"><span style="font-weight: 400;">Mutable&nbsp;</span><br></td><td><span style="font-weight: 400;">It is mutable. We can modify string without creating an object&nbsp;</span><br></td><td><span style="font-weight: 400;">It is also mutable&nbsp;</span><br></tbody></table>


## String and Memory

In Java, strings are stored in the heap memory. When a string object is created, it is stored in the heap memory and a reference to the object is returned. If another string object is created with the same value, it will be stored in a different location in memory.

Because strings are immutable, creating a new string object every time a modification is made to a string can be inefficient in terms of memory usage. In these cases, it is recommended to use the StringBuilder or StringBuffer class to create mutable strings. These classes allow you to modify a string without creating a new object every time.
