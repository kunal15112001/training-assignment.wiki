## Serialization and Deserilization

**Serialization** is a mechanism of converting the state of an object into a byte stream. **Deserialization** is the process of converting the byte stream back into an object. In Java, serialization is done through the java.io.Serializable interface.

![image](https://user-images.githubusercontent.com/109821019/232438943-ed98cf50-42f3-4535-a2a5-53144c9a8223.png)

**serialization** and **deserialization** process is platform-independent, it means you can serialize an object on one platform and deserialize it on a different platform.

**Advantages of Java Serialization**

It is mainly used to travel object's state on the network.

For serializing the object, we call the writeObject() method of ObjectOutputStream class, and for deserialization we call the readObject() method of 
ObjectInputStream class.


```Java
public final void writeObject(Object obj) throws IOException // deserialization

public final Object readObject() throws IOException,ClassNotFoundException // for Serialization
```

### ObjectOutputStream and ObjectInputStream

**ObjectOutputStream class**

The ObjectOutputStream class is used to write primitive data types, and Java objects to an OutputStream. Only objects that support the java.io.Serializable interface can be written to streams. It provides various methods to perform serialization.

Constructor of ObjectOutputStream class:

```Java
public ObjectOutputStream(OutputStream out) throws IOException {}
```

**Example of Java Serialization**

In this example, we are going to serialize the object of Student class from above code. The writeObject() method of ObjectOutputStream class provides the functionality to serialize the object. We are saving the state of the object in the file named hello.txt.

```Java
import java.io.*;
class Studentinfo implements Serializable
{
    String name;
    int rid;
    static String contact;
    Studentinfo(String n, int r, String c)
    {
    this.name = n;
    this.rid = r;
    this.contact = c;
    }
}

class Demo
{
    public static void main(String[] args)
    {
        try
        {
            Studentinfo si = new Studentinfo("Abhi", 104, "110044");
            FileOutputStream fos = new FileOutputStream("student.txt");
            ObjectOutputStream oos = new ObjectOutputStream(fos);
            oos.writeObject(si);
            oos.flush();
            oos.close();
        }
        catch (Exception e)
        {
            System.out.println(e);
        }
    }
}
   
```

Output:
Object of Studentinfo class is serialized using writeObject() method and written to student.txt file.

### ObjectInputStream

This class has the function of doing the exact opposite function of what the ObjectOutputStream class did. It converts the byte stream to deserialized objects.

constructor of ObjectInputStream class.

```Java
public ObjectInputStream(InputStream in) throws IOException {}
```

Example for Deserialization in Java:

```Java
import java.io.*;

class Studentinfo implements Serializable
{
    String name;
    int rid;
    static String contact;
    Studentinfo(String n, int r, String c)
    {
    this.name = n;
    this.rid = r;
    this.contact = c;
    }
}

class Demo
{
    public static void main(String[] args)
    {
        Studentinfo si=null ;
        try
        {
            FileInputStream fis = new FileInputStream("/filepath/student.txt");
            ObjectInputStream ois = new ObjectInputStream(fis);
            si = (Studentinfo)ois.readObject();
        }
        catch (Exception e)
        {
            e.printStackTrace(); }
            System.out.println(si.name);
            System.out. println(si.rid);
            System.out.println(si.contact);
        }
}
```

Output:

Abhi

104

null