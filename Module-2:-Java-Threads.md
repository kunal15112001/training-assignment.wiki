### Java Threads
Threads allows a program to operate more efficiently by doing multiple things at the same time.
Threads can be used to perform complicated tasks in the background without interrupting the main program.

**Creating a Threads**

There are two ways to create a thread.
It can be created by extending the Thread class and overriding its run() method:

```Java
public class Main extends Thread {
  public void run() {
    System.out.println("This code is running in a thread");
  }
}
```

Another way to create a thread is to implement the Runnable interface:

```Java
public class Main implements Runnable {
  public void run() {
    System.out.println("This code is running in a thread");
  }
}
```

**Running Threads**
If the class extends the Thread class, the thread can be run by creating an instance of the class and call its start() method:

```Java
public class Main extends Thread {
  public static void main(String[] args) {
    Main thread = new Main();
    thread.start();
    System.out.println("This code is outside of the thread");
  }
  public void run() {
    System.out.println("This code is running in a thread");
  }
}
```

**Thread States**
A thread can be in one of several states at any given time. The Thread class defines the following states:

1. **New:** The thread is in this state before it has been started.
2. **Runnable:** The thread is in this state when it is eligible for execution but waiting to execute on the CPU.
3. ** Blocked:** The thread is in this state when it is waiting for a monitor lock to be released.
4. **Waiting:** The thread is in this state when it is waiting indefinitely for another thread to perform a specific action.
5. **Timed Waiting:** The thread is in this state when it is waiting for a specific amount of time for another thread to perform a specific action.
6. **Terminated:** The thread is in this state when it has completed its execution or has been stopped.

**There are several methods that can be used to control a thread's behavior:**

* **sleep():** Causes the thread to sleep for a specified amount of time.

1. The sleep() method in Java is useful to put a thread to sleep for a specified amount of time.
2. When we put a thread to sleep, the thread scheduler picks and executes another thread in the queue.
3. Sleep() method returns void.

* **notify():** Wakes up a single thread that is waiting on the object's monitor.
The notify() method of thread class is used to wake up a single thread. This method gives the notification for only one thread which is waiting for a particular object.

* **notifyAll():** Wakes up all threads that are waiting on the object's monitor

* **yield():** This method causes the currently executing thread to pause and allows other threads to execute
* **join():** This method waits for the completion of the specified thread.

```Java
public class MyThread extends Thread {
    public void run() {
        synchronized(this) {
            try {
                wait(); // wait for notify() or notifyAll()
            } catch (InterruptedException e) {
                // handle exception
            }
        }
    }
}

MyThread thread = new MyThread();
thread.start();
synchronized(thread) {
    thread.notify(); // wake up the thread
}
```

In this example, the wait() method is called to put the thread in the waiting state. The notify() method is called to wake up the thread.

### Synchronization

Synchronization in Java is the capability to control the access of multiple threads to any shared resource.
Java Synchronization is better option where we want to allow only one thread to access the shared resource.

When we start two or more threads within a program, there may be a situation when multiple threads try to access the same resource and finally they can produce unforeseen result due to concurrency issues. For example, if multiple threads try to write within a same file then they may corrupt the data because one of the threads can override data or while one thread is opening the same file at the same time another thread might be closing the same file.

So there is a need to synchronize the action of multiple threads and make sure that only one thread can access the resource at a given point in time.

Following is the general form of the synchronized statement −

**Syntax**

```Java
synchronized(objectidentifier) {
   // Access shared variables and other shared resources
}
```

Example:

**Understanding the problem without Synchronization**

```Java
class Table{  
void printTable(int n){//method not synchronized  
   for(int i=1;i<=5;i++){  
     System.out.println(n*i);  
     try{  
      Thread.sleep(400);  
     }catch(Exception e){System.out.println(e);}  
   }  
  
 }  
}  
  
class MyThread1 extends Thread{  
Table t;  
MyThread1(Table t){  
this.t=t;  
}  
public void run(){  
t.printTable(5);  
}  
  
}  
class MyThread2 extends Thread{  
Table t;  
MyThread2(Table t){  
this.t=t;  
}  
public void run(){  
t.printTable(100);  
}  
}  
  
class TestSynchronization1{  
public static void main(String args[]){  
Table obj = new Table();//only one object  
MyThread1 t1=new MyThread1(obj);  
MyThread2 t2=new MyThread2(obj);  
t1.start();  
t2.start();  
}  
}  
```

Output:

       5
   
       100
      
       10
        
       200
       
       15
       
       300
      
       20
     
       400
    
       25
      
       500


**example of java synchronized method**

```Java
class Table{  
 synchronized void printTable(int n){//synchronized method  
   for(int i=1;i<=5;i++){  
     System.out.println(n*i);  
     try{  
      Thread.sleep(400);  
     }catch(Exception e){System.out.println(e);}  
   }  
  
 }  
}  
  
class MyThread1 extends Thread{  
Table t;  
MyThread1(Table t){  
this.t=t;  
}  
public void run(){  
t.printTable(5);  
}  
  
}  
class MyThread2 extends Thread{  
Table t;  
MyThread2(Table t){  
this.t=t;  
}  
public void run(){  
t.printTable(100);  
}  
}  
  
public class TestSynchronization2{  
public static void main(String args[]){  
Table obj = new Table();//only one object  
MyThread1 t1=new MyThread1(obj);  
MyThread2 t2=new MyThread2(obj);  
t1.start();  
t2.start();  
}  
}  
```

Output:

       5

       10

       15

       20

       25

       100

       200
       
       300
       
       400
       
       500