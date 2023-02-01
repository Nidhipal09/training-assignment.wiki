**_Java itself manages the memory and needs no explicit intervention of the programmer._** Garbage collector itself ensures that the unused space gets cleaned and memory can be freed when not needed. 
So what’s the role of programmer and why a programmer needs to learn about the Java Memory Management ? Being a programmer, you don’t need to bother with problems like destroying objects, all credits to the garbage collector. However the automatic garbage collection doesn’t guarantee everything. 
_**JVM and to be specific Garbage Collector**_ has the role of managing memory allocation so that the programmer needs not to. Whereas in other programming languages such as C the programmer has direct access to the memory who allocates memory in his code, thereby creating a lot of scope for leaks.

**The major concepts in Java Memory Management :**
## 1. JVM Memory Structure-
JVM defines various run time data area which are used during execution of a program. **_Some of the areas are created by the JVM whereas some are created by the threads that are used in a program. _**However, the memory area created by JVM is destroyed only when the JVM exits. The data areas of thread are created during instantiation and destroyed when the thread exits.

![](https://media.geeksforgeeks.org/wp-content/uploads/Memory.png)

### Heap :
* It is **a shared runtime data area and stores the actual object in a memory**. It is instantiated during the virtual machine startup.
* This memory is allocated for all class instances and arrays. Heap can be of fixed or dynamic size depending upon the system’s configuration.
* JVM provides the user control to initialize or vary the size of the heap as per the requirement. When a new keyword is used, object is assigned a space 
  in heap, but the reference of the same exists onto the stack.
* There **exists one and only one heap** for a running JVM process.

### Method Area:
* It is **a logical part of the heap area** and is created on virtual machine startup.
* This memory is **allocated for class structures, method data and constructor field data, and also for interfaces or special method used in class**. 
  Heap can be of fixed or dynamic size depending upon the system’s configuration.
* Can be of a fixed size or expanded as required by the computation. Needs not to be contiguous.

### JVM Stacks:
* A stack is created at the same time when a thread is created and is used to **store data and partial results which will be needed while returning** 
  **value for method** and performing dynamic linking.
* Stacks can either be of fixed or dynamic size. The size of a stack can be chosen independently when it is created.
* The memory for stack needs not to be contiguous.

### Native method Stacks:
* Also called as C stacks, native method stacks are not written in Java language. This memory is allocated **for each thread when its created**. And it 
  can be of fixed or dynamic nature.

### Program counter (PC) registers:
Each JVM thread which carries out the task of a specific method has a program counter register associated with it. The non native method has a PC which stores the address of the available JVM instruction whereas in a native method, the value of program counter is undefined. PC register is capable of **storing the return address or a native pointer on some specific platform**.

## 2. Working of a Garbage Collector:
JVM triggers this process and as per the JVM garbage collection process is done or else withheld. _**It reduces the burden of programmer by automatically performing the allocation or deallocation of memory.**_
Garbage collection process causes the rest of the processes or threads to be paused and thus is costly in nature. This problem is unacceptable for the client but can be eliminated by applying several garbage collector based algorithms. This process of applying algorithm is often termed as Garbage Collector tuning and is important for improving the performance of a program.

### System.gc() and Runtime.gc() are the methods which requests for Garbage collection to JVM explicitly but it doesn’t ensures garbage collection as the final decision of garbage collection is of JVM only.



