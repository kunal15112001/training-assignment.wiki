# File Handling in Java

The File class of the java.io package is used to perform various operations on files and directories. The File class can be used by creating an object of the class and then specifying the name of the file.

Example:

```Java
// Importing File Class
import java.io.File;
// File name specified
File Obj = new File("filename.txt"); 
```

**File Class Methods:**

<table class="alt">
<tbody><tr>
<th>S.No.</th>
<th>Method</th>
<th>Return Type</th>
<th>Description</th>
</tr>
<tr>
<td>1.</td>
<td>canRead()</td>
<td>Boolean</td>
<td>The <strong>canRead()</strong> method is used to check whether we can read the data of the file or not.</td>
</tr>
<tr>
<td>2.</td>
<td>createNewFile()</td>
<td>Boolean</td>
<td>The <strong>createNewFile()</strong> method is used to create a new empty file.</td>
</tr>
<tr>
<td>3.</td>
<td>canWrite()</td>
<td>Boolean</td>
<td>The <strong>canWrite()</strong> method is used to check whether we can write the data into the file or not.</td>
</tr>
<tr>
<td>4.</td>
<td>exists()</td>
<td>Boolean</td>
<td>The <strong>exists()</strong> method is used to check whether the specified file is present or not.</td>
</tr>
<tr>
<td>5.</td>
<td>delete()</td>
<td>Boolean</td>
<td>The <strong>delete()</strong> method is used to delete a file.</td>
</tr>
<tr>
<td>6.</td>
<td>getName()</td>
<td>String</td>
<td>The <strong>getName()</strong> method is used to find the file name.</td>
</tr>
<tr>
<td>7.</td>
<td>length()</td>
<td>Long</td>
<td>The <strong>length()</strong> method is used to get the size of the file in bytes.</td>
</tr>
<tr>
<td>8.</td>
<td>mkdir()</td>
<td>Boolean</td>
<td>The <strong>mkdir()</strong> method is used for creating a new directory.</td>
</tr>
</tbody></table>


We can perform the following operation on a file:

* Create a File
* Write to a File
* Read from a File
* Delete a File

**1. Create a File**
Create a File operation is performed to create a new file. We use the createNewFile() method of file. The createNewFile() method returns true when it successfully creates a new file and returns false when the file already exists.

example:

```Java
// importing the File class
import java.io.File;
class Main {
  public static void main(String[] args) {
    // create a file object for the current location
    File file = new File("newFile.txt");
    try {
      // trying to create a file based on the object
      boolean value = file.createNewFile();
      if (value) {
        System.out.println("The new file is created.");
      }
      else {
        System.out.println("The file already exists.");
      }
    }
    catch(Exception e) {
      e.getStackTrace();
    }
  }
}
```
  
**2. Write to a File:** To write data into a file, we will use the FileWriter class and its write() method together. We need to close the stream using the close() method to retrieve the allocated resources.

Example:

```Java
// Importing the FileWriter class  
import java.io.FileWriter;   
   
// Importing the IOException class for handling errors  
import java.io.IOException;   
   
class WriteToFile {  
    public static void main(String[] args) {  
      
    try {  
        FileWriter fwrite = new FileWriter("D:FileOperationExample.txt");  
        // writing the content into the FileOperationExample.txt file  
        fwrite.write("A named location used to store related information is referred to as a File.");  //write method to write content 
   
        // Closing the stream  
        fwrite.close();   
        System.out.println("Content is successfully wrote to the file.");  
    } catch (IOException e) {  
        System.out.println("Unexpected error occurred");  
        e.printStackTrace();  
        }  
    }  
}  
```

**3. Read from a File:**
 to Read data from a file, we will use the Scanner class. Here, we need to close the stream using the close() method.

Example:

```Java
import java.io.File;   
// Importing FileNotFoundException class for handling errors  
import java.io.FileNotFoundException;   
// Importing the Scanner class for reading text files  
import java.util.Scanner;   
   
class ReadFromFile {  
    public static void main(String[] args) {  
        try {  
            // Create f1 object of the file to read data  
            File f1 = new File("filename.txt");    
            Scanner dataReader = new Scanner(f1);  
            while (dataReader.hasNextLine()) {  
                String fileData = dataReader.nextLine();  
                System.out.println(fileData);  
            }  
            dataReader.close();  
        } catch (FileNotFoundException exception) {  
            System.out.println("Unexcpected error occurred!");  
            exception.printStackTrace();  
        }  
    }  
}  
```

**4. Delete a File:** The delete() method of the File class to delete the specified file or directory. It returns true if the file is deleted.
false if the file does not exist.

Example:

```Java
import java.io.File;

class Main {
  public static void main(String[] args) {

    // creates a file object
    File file = new File("file.txt");

    // deletes the file
    boolean value = file.delete();
    if(value) {
      System.out.println("The File is deleted.");
    }
    else {
      System.out.println("The File is not deleted.");
    }
  }
}
```

## FileInputStream and FileOutputStream in Java

**FileInputStream:** FileInputStream class obtains input bytes from a file. Used to read any type of file, including text files and binary files.

Example:

```Java
import java.io.FileInputStream;  
public class DataStreamExample {  
     public static void main(String args[]){    
          try{    
            FileInputStream fin=new FileInputStream("test.txt");    
            int i = fin.read();  
            System.out.print((char)i);    
  
            fin.close();    
          }catch(Exception e){System.out.println(e);}    
         }    
        }  
```
Before running the code, a text file named as "test.txt" is required to be created to read the file.


**FileOutputStream:** FileOutputStream: is an outputstream used to write any type of file, including text files and binary files.

The FileOutputStream class provides implementations for different methods present in the OutputStream class.

**write() Method**

* write() - writes the single byte to the file output stream
* write(byte[] array) - writes the bytes from the specified array to the output stream
* write(byte[] array, int start, int length) - writes the number of bytes equal to length to the output stream from an array starting from the position start

Example:

```Java
import java.io.FileOutputStream;  
public class FileOutputStreamExample {  
    public static void main(String args[]){    
           try{    
             FileOutputStream fout=new FileOutputStream("D:\\testout.txt");    
             String s="Welcome to javaTpoint.";    
             byte b[]=s.getBytes();//converting string into byte array    
             fout.write(b);    
             fout.close();    
             System.out.println("success...");    
            }catch(Exception e){System.out.println(e);}    
      }    
}  
```
