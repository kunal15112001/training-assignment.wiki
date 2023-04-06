# Introduction to String
Strings are a sequence of characters. In Java programming language, strings are treated as objects.

Creating Strings
The most direct way to create a string is to write −

String greeting = "Hello";

is same as:

char[] greeting ={'H','e','l','l','o'};  
String s=new String(ch);

example:

```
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

```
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

```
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

```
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

**length():**The Java String class length() method finds the length of a string.

Example:

```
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

```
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
```
public class IsEmptyExample{  
public static void main(String args[]){  
String s1="";  
String s2="javatpoint";  
  
System.out.println(s1.isEmpty());  
System.out.println(s2.isEmpty());  
}}  
```

**split(): ** The java string split() method splits this string against given regular expression and returns a char array.

Example

```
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

**substring():**The Java String class substring() method returns a part of the string.

We pass beginIndex and endIndex number position in the Java substring method where beginIndex is inclusive, and endIndex is exclusive. In other words, the beginIndex starts from 0, whereas the endIndex starts from 1.

Example

```
public class SubstringExample{  
public static void main(String args[]){  
String s1="Kunal";  
System.out.println(s1.substring(2,4));//returns na  
System.out.println(s1.substring(2));//returns nal  
}}  

```