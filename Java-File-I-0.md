# File Handling in Java

In Java, with the help of File Class, we can work with files. This File Class is inside the java.io package. The File class can be used by creating an object of the class and then specifying the name of the file.

```
// Importing File Class
import java.io.File;
class Filehandle {
	public static void main(String[] args)
	{
		// File name specified
		File obj = new File("myfile.txt");
		System.out.println("File Created!");
	}
}
```

