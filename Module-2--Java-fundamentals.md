# Naming Conventions
**Java naming convention is a rule to follow as you decide what to name your identifiers such as class, package, variable, constant, method, etc.**
**But, it is not forced to follow. So, it is known as convention not the rule.**

The readability of Java programs increases.

## Class
* It should start with the uppercase letter.
* It should be a noun such as Color, Button, System, Thread, etc.

## Interface
* It should start with the uppercase letter.
* It should be an adjective such as Runnable, Remote, or ActionListener.

## Method
* It should start with a lowercase letter.
* It should be a verb such as main(), print(), println().
* If the name contains multiple words, start it with a lowercase letter followed by an uppercase letter such as actionPerformed().

## Variable
* It should start with a lowercase letter such as id, or name.
* It should not start with the special characters like & (ampersand), $ (dollar), _ (underscore).
* If the name contains multiple words, start it with the lowercase letter followed by an uppercase letter such as firstName, and lastName.
* Avoid using one-character variables such as x, y, z.

## Package
* It should be a lowercase letter such as java, lang.
* If the name contains multiple words, it should be separated by dots (.) such as java.util, java.lang.

## Constant
* It should be in uppercase letters such as RED, YELLOW. If the name contains multiple words, it should be separated by an underscore(_) such as MAX_PRIORITY. It may contain digits but not as the first letter.

### CamelCase- 
If the name is combined with two words, the second word will start with an uppercase letter always such as actionPerformed(), firstName, ActionEvent, ActionListener, etc.


# Access Modifiers 
** The access modifiers in Java specify the accessibility or scope of a field, method, constructor, or class. **

There are four types of Java access modifiers:

## Private: 
The access level of a private modifier is only within the class. It cannot be accessed from outside the class.
## Default: 
The access level of a default modifier is only within the package. It cannot be accessed from outside the package. If you do not specify any access level, it will be the default.
## Protected: 
The access level of a protected modifier is within the package and outside the package through the child class. If you do not make the child class, it cannot be accessed from outside the package.
## Public: 
The access level of a public modifier is everywhere. It can be accessed from within the class, outside the class, within the package and outside the package.

![](https://www.tutorialcup.com/wp-content/uploads/2020/08/AccessModifiers.png)

# Arrays
** Arrays are used to store multiple values in a single variable, instead of declaring separate variables for each value.**
To declare an array, define the variable type with square brackets: `String[] cars;`

We have now declared a variable that holds an array of strings. To insert values to it, you can place the values in a comma-separated list, inside curly braces: `String[] cars = {"Volvo", "BMW", "Ford", "Mazda"};`

**Access the Elements of an Array** - `cars[i]` //where i= 0-3   
**Change an Array Element** - `cars[i] = "Opel";`

## Multidimensional Arrays
**A multidimensional array is an array of arrays. Multidimensional arrays are useful when you want to store data as a tabular form, like a table with rows and columns.**
`int[][] myNumbers = { {1, 2, 3, 4}, {5, 6, 7} };`

**Access Elements** - `myNumbers[1][2]`  
**Change Element Values** - `myNumbers[1][2] = 9;`

# Enums
**An enum is a special "class" that represents a group of constants (unchangeable variables, like final variables).**

To create an enum, use the enum keyword (instead of class or interface), and separate the constants with a comma. Note that they should be in uppercase letters:
`enum Level {`
  `LOW,`
  `MEDIUM,`
  `HIGH`
`}`

You can access enum constants with the dot syntax:  
`Level myVar = Level.MEDIUM;`

**Enum is short for "enumerations", which means "specifically listed".**  
The only difference is that enum constants are public, static and final (unchangeable - cannot be overridden).

# Initialization Blocks
**Instance Initializer block is used to initialize the instance data member. It runs each time when the object of the class is created.**

It seems that the instance initializer block is firstly invoked but NO. The instance initializer block is invoked at the time of object creation. The java compiler copies the instance initializer block in the constructor after the first statement super(). So firstly, the constructor is invoked.

**Why use instance initializer block?   **
Suppose I have to perform some operations while assigning value to an instance data member.

# Constructors
In Java, a constructor is a block of codes similar to the method. It is called when an instance of the class is created. At the time of calling the constructor, memory for the object is allocated in the memory.

It is a special type of method that is used to initialize the object.

Every time an object is created using the new() keyword, at least one constructor is called.

It calls a default constructor if there is no constructor available in the class. In such cases, the Java compiler provides a default constructor by default.

## Rules for creating Java constructor
There are two rules defined for the constructor.     
**1. Constructor name must be the same as its class name**  
**2. A Constructor must have no explicit return type**   
**3. A Java constructor cannot be abstract, static, final, or synchronized**   

## Types of Java constructors
There are two types of constructors in Java:

**1. Default constructor (no-arg constructor)**- A constructor is called a "Default Constructor" when it doesn't have any parameter.
**2. Parameterized constructor**- A constructor which has a specific number of parameters is called a parameterized constructor. The parameterized constructor is used to provide different values to distinct objects.

# Destructor
In Java, when we create an object of the class it occupies some space in the memory (heap). If we do not delete these objects, it remains in the memory and occupies unnecessary space that is not upright from the aspect of programming. To resolve this problem, we use the destructor.

**The constructor is used to initialize objects while the destructor is used to delete or destroy the object that releases the resource occupied by the object.**

**There is no concept of destructor in Java.** In place of the destructor, Java provides a garbage collector that works the same as the destructor. The garbage collector is a program (thread) that runs on the JVM. It automatically deletes the unused objects (objects that are no longer used) and frees up the memory. The programmer has no need to manage memory, manually. It can be error-prone, and vulnerable, and may lead to a memory leak.
It is a special method that automatically gets called when an object is no longer used. When an object completes its life cycle the garbage collector deletes that object and deallocates or releases the memory occupied by the object.
The Java Object class provides the finalize() method that works the same as the destructor.

# Class
Everything in Java is associated with classes and objects, along with their attributes and methods. For example: in real life, a car is an object. The car has attributes, such as weight and colour, and methods, such as drive and brake.

**A Class is like an object constructor or a "blueprint" for creating objects.**

## Create a Class
To create a class, use the keyword class:

Main.java
Create a class named "Main" with a variable x:

```java
public class Main {
  int x = 5;
}
```

## Create an Object
In Java, an object is created from a class. We have already created the class named Main, so now we can use this to create objects.

To create an object of Main, specify the class name, followed by the object name, and use the keyword new:

Create an object called "myObj" and print the value of x:

```java
public class Main {
  int x = 5;

  public static void main(String[] args) {
    Main myObj = new Main();
    System.out.println(myObj.x);
  }
}
```

# Interface
An interface is a completely "abstract class" that is used to group related methods with empty bodies:

** Java Interface also represents the IS-A relationship.**

## How to declare an interface?

```java
interface <interface_name>{  
      
    // declare constant fields  
    // declare methods that abstract   
    // by default.  
}  
```

Interface fields are public, static and final by default, and the methods are public and abstract.

![](https://static.javatpoint.com/images/interface.png)

![](https://static.javatpoint.com/images/core/interfacerelation.jpg)

Java Interface Example
In this example, the Printable interface has only one method, and its implementation is provided in the A class.

```java
interface printable{  
void print();  
}  
class A implements printable{  
public void print(){System.out.println("Hello");}  
  
public static void main(String args[]){  
A6 obj = new A6();  
obj.print();  
 }  
}  
```







