# Virtual Threading

Learn about virtual threading in Java

## Introduction

In JDK 19, Java introduced the concept of virtual  threads to be used in applications requiring concurrency. Traditionally, writing multithreading applications relied on the use of an inefficient platform thread. Virtual threads, built upon platform threads, are a  significant improvement in terms of efficiency and resource allocation. 

Multithreading is unavoidable! Almost every  application in modern times requires some amount of multithreading as it likely relies on IO (input/output - think keyboard, mouse, a display,  and any other type of device intended for human interaction), network  calls (requesting information from the web), and in some cases, complex  mathematical computations. Therefore, it is crucial to have an efficient way to implement multithreading. 

In this article, we will explore the concept of a  virtual thread, why it is more efficient than a traditional platform  thread, how to share data between threads, and how to implement  structured concurrency using a virtual thread. 

## The Problem with Platform Threads

A platform thread, the traditional way of implementing multithreading, is inefficient because it is implemented as a thin  wrapper around an OS thread. To create a thread, an operating system  must allocate roughly 20MB of RAM and 1 ms of CPU processing time.  Therefore, a Java program requiring many threads running concurrently  will place a lot of strain on the resources of the computer it is  running on.  Consider the following code that runs 10,000 separate tasks implemented  using platform threads: 

```
public class SoManyThreads { 
  public static void main(String[] args) { 
    int numberOfThreads = 10000; 
    for (int i = 0; i < numberOfThreads; i++) { 
      Thread thread = new Thread(new Runnable() { 
        @Override 
        public void run() { 
          System.out.println(Thread.currentThread().threadId() + " is running"); 
        } 
      }); 
    thread.start(); 
    } 
  } 
} 
```

Running this many concurrent tasks using platform  threads is incredibly resource-intensive and this program is likely to  crash as the operating system may not be able to provide the requisite  resources for 10,000 threads. 

> Note: This sample of code is intended to stand for a server handling 10,000 network requests. A real server must likely handle more than 10,000 network requests. This style of reserving a thread for every task is called a *thread-per-request* style. 

## Virtual Threads

A thread that is used for a network or IO call will  spend most of its time idle as it awaits the response from the network  or IO device. The concept of a virtual thread is built upon the  exploitation of this fact. To improve efficiency, instead of reserving  one thread for each separate task, several tasks are grouped and  executed on one platform thread. 

A task is *mounted* on a thread when it is ready to execute its function and is *unmounted* when it is awaiting an external response. When a task is *unmounted*, the resources are released and allocated to another task that is ready  to finish executing. With this mechanism, every task behaves as if it  were its own thread, hence the name *virtual thread*. The Java Virtual Machine handles the grouping, mounting, and unmounting of the tasks on a platform thread. 

In Java, virtual threads belong to the `Thread` class and are used like so: 

```
Thread.ofVirtual().start(Runnable someThread); 
```

Since virtual threads belong to the `Thread` class, we can use `join()` to block a parent thread from exiting until a child thread has  completed executing as we would for a traditional platform thread. 

Here is the code for running 10,000 threads using virtual threads instead of platform threads: 

```
public class SoManyThreads { 
  public static void main(String[] args) { 
    int numberOfThreads = 10000; 
    for (int i = 0; i < numberOfThreads; i++) { 
      Thread thread = Thread.ofVirtual().start(new Runnable() { 
        @Override 
        public void run() { 
          System.out.println(Thread.currentThread().threadId() + " is running"); 
        } 
      }); 
    } 
  } 
} 
```

These threads will run efficiently. However, since many virtual threads run on one platform thread, ` Thread.currentThread().threadId()` will print out the ID of the virtual thread’s parent platform thread.  The previous code created virtual threads and ran them immediately because of the call to `start()`. To create virtual threads now and start them later, we do that like so: 

```
public class SoManyThreads { 
  public static void main(String[] args) { 
    int numberOfThreads = 10000; 
    for (int i = 0; i < numberOfThreads; i++) { 
      Thread thread = Thread.ofVirtual().unstarted(new Runnable() { 
        @Override 
        public void run() { 
          System.out.println(Thread.currentThread().threadId() + " is running"); 
        } 
      }); 
    } 
  } 
} 
```

We can start running all of the threads by calling the `start()` method like so: 

```
thread.start(); 
```

### Using Structured Concurrency with Virtual Threads

Concurrency is the technique of executing relatively  independent tasks in parallel to save run time. In Java, concurrency is  implemented using the `ExecutorService`  class. Consider the following example that represents a server for an  online shopping store handling requests to fetch information about an  order of a particular user:

```
public class ConcurrencyExample { 
  public static void main(String[] args) { 
    ExecutorService executorService = Executors.newFixedThreadPool(3); 
    // We can assume the fetch functions have the relevant information of a user. 
    Future<String> userName = executorService.submit(fetchUserName()); 
    Future<String> userID = executorService.submit(fetchUserID()); 
    Future<String> orderNumber = executorService.submit(fetchOrderNumber()); 
    executorService.shutdown(); 
    // Get results from the completed tasks 
    try { 
      String result1 = userName.get(); 
      String result2 = userID.get(); 
      String result3 = orderNumber.get(); 
    } catch (InterruptedException | ExecutionException e) { 
      e.printStackTrace(); 
    } 
  } 
} 
```

This is a form of unstructured concurrency. Fetching a user’s username, ID, and order number can be independent operations.  However, the following problem exists: if, for some reason, the user  does not have a registered `userName` (meaning they are not registered on the site), the tasks of `fetchID()` and `fetchOrder()` will continue to execute in search of information for a non-existent  user thereby wasting time and other resources. This inherent problem of  unstructured concurrency leads to code that is hard to maintain and  debug. To fix this problem, it is preferable to use *structured concurrency* instead. Structured concurrency combines the benefits of a consecutive  code (if one step fails, the whole code fails) with the time-saving  benefits of running concurrent code. 

Virtual threads are excellent candidates for running  structured concurrency as they can run several tasks on one platform  thread. Virtual threads are used for structured concurrency by using the following Java code: 

```
Executors.newVirtualThreadPerTaskExecutor() 
```

Here is the previous code refactored to use structured concurrency via virtual threads: 

```
public class ConcurrencyExample{ 
  public static void main(String[] args) { 
    try (ExecutorService executorService = Executors.newVirtualThreadPerTaskExecutor()) { 
      // We can assume the fetch functions have the relevant information of a user 
      Future<String> userName = executorService.submit(fetchUserName()); 
      Future<String> userID = executorService.submit(fetchUserID()); 
      Future<String> orderNumber = executorService.submit(fetchOrderNumber()); 
    } 
  } 
} 
```

## Sharing Data using Scoped Values

While tasks are running, there may be a case where  data between threads must be shared. In concurrent programming, the way  to do this was to use a `ThreadLocal` variable. A `ThreadLocal` variable is a public static variable that belongs to the class, but a  separate instance of which is created in each thread. The problem with a `ThreadLocal` variable used in virtual  threads is that because virtual threads allow the creation of many  threads, there will consequently be many instances of a `ThreadLocal` variable, rendering them too unmanageable due to their amount. To solve this problem, it is preferable to use a `ScopedValue` variable instead. A `ScopedValue` variable belongs to the class and does not allow the creation of multiple instances of itself. 

To use a `ScopedValue` variable, syntax similar to the following should be added to any code using virtual threads: 

```
private static final ScopedValue<String> someString = ScopedValue.newInstance(); 
ScopedValue.where(someString, "StringValue", virtualThread); 
```

## Advantages and Disadvantages of Virtual Threads

Virtual threads have proven to be helpful in  applications where several tasks are slated to run concurrently, and  each task awaits some form of external response, such as IO or a network call. However, there are situations in which a virtual thread cannot be used. In the case where a thread must run some form of complex  calculation, it does not make sense to use a virtual thread because the  task will not be idle as the CPU is under constant use. When this is the case, there is no other choice but to rely on a standard platform  thread. A second scenario when a virtual thread can’t be used is when a  task executes a `synchronized` block of code. A `synchronized` block of code prevents other threads from accessing a specific piece of data in the interest of protecting it from being incorrectly processed. When a virtual thread executes `synchronized` code, the virtual thread cannot be unmounted until the block of code is finished executing, even if the thread is idle. When this happens, we  say the virtual thread is *pinned* to the parent  platform thread. When this is the case, we lose the advantages we gain  from unmounting an idle thread. In this case, we again are forced to use standard platform threads. 

## Conclusion

As we have seen, virtual threads, in some cases, offer a great advantage in multithreaded programming over the traditional  platform thread. By taking advantage of the idleness of some tasks as  they await the response of an external resource, we can temporarily  reallocate resources to other tasks, thereby allowing us to run multiple tasks on one single thread. This style of programming greatly improves  concurrent programming and places less strain on computational  resources. While this is a great improvement in multithreading, it is by no means a complete replacement for traditional platform threads. 