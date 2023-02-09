# Object
### Object means a real-world entity such as a pen, chair, table, computer, watch, etc. Object-Oriented Programming is a methodology or paradigm to design a program using classes and objects. It simplifies software development and maintenance by providing some concepts:

1. Object
2. Class
3. Inheritance
4. Polymorphism
5. Abstraction
6. Encapsulation

Any entity that has a state and behaviour is known as an object. For example, a chair, pen, table, keyboard, bike, etc. It can be physical or logical.

An Object can be defined as an instance of a class. An object contains an address and takes up some space in memory.

### Example: A dog is an object because it has states like colour, name, breed, etc. as well as behaviours like wagging the tail, barking, eating, etc.

# Class
### Collection of objects is called a class. It is a logical entity.

A class can also be defined as a blueprint from which you can create an individual object. Class doesn't consume any space.

# Inheritance
### Inheritance in Java is a mechanism in which one object acquires all the properties and behaviours of a parent object.
The idea behind inheritance in Java is that you can create new classes that are built upon existing classes. When you inherit from an existing class, you can reuse methods and fields of the parent class. Moreover, you can add new methods and fields in your current class also.

**Inheritance represents the IS-A relationship which is also known as a parent-child relationship.**

_It is used for Code Reusability._

```java
class Subclass-name extends Superclass-name  
{  
   //methods and fields  
} 
```
 
Java Inheritance Example

![](https://static.javatpoint.com/images/core/inheritance.jpg) 

The relationship between the two classes is Programmer IS-A Employee. It means that Programmer is a type of Employee.

```java
class Employee{  
 float salary=40000;  
}  
class Programmer extends Employee{  
 int bonus=10000;  
 public static void main(String args[]){  
   Programmer p=new Programmer();  
   System.out.println("Programmer salary is:"+p.salary);  
   System.out.println("Bonus of Programmer is:"+p.bonus);  
}  
}  
```
output:  
Programmer salary is:40000.0  
Bonus of programmer is:10000  

## Types of inheritance
![](https://static.javatpoint.com/images/core/typesofinheritance.jpg)
![](https://static.javatpoint.com/images/core/multiple.jpg)

### Single Inheritance
When a class inherits another class, it is known as a single inheritance.

```java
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
```

Output:   
barking...    
eating...   

### Multilevel Inheritance

```java
class Animal{  
void eat(){System.out.println("eating...");}  
}  
class Dog extends Animal{  
void bark(){System.out.println("barking...");}  
}  
class BabyDog extends Dog{  
void weep(){System.out.println("weeping...");}  
}  
class TestInheritance2{  
public static void main(String args[]){  
BabyDog d=new BabyDog();  
d.weep();  
d.bark();  
d.eat();  
}}  
```

Output:  
weeping...   
barking...  
eating...    

### Hierarchical Inheritance
When two or more classes inherit a single class, it is known as hierarchical inheritance. 

```java
class Animal{  
void eat(){System.out.println("eating...");}  
}  
class Dog extends Animal{  
void bark(){System.out.println("barking...");}  
}  
class Cat extends Animal{  
void meow(){System.out.println("meowing...");}  
}  
class TestInheritance3{  
public static void main(String args[]){  
Cat c=new Cat();  
c.meow();  
c.eat();  
//c.bark();//C.T.Error  
}}  
```

Output:   
meowing...    
eating...     

### Why multiple inheritance is not supported in java?
Consider a scenario where A, B, and C are three classes. The C class inherits A and B classes. If A and B classes have the same method and you call it from the child class object, there will be ambiguity to call the method of the A or B class.

Since compile-time errors are better than runtime errors, Java renders compile-time errors if you inherit 2 classes. So whether you have the same method or a different one, there will be compiled time error.

```java
class A{  
void msg(){System.out.println("Hello");}  
}  
class B{  
void msg(){System.out.println("Welcome");}  
}  
class C extends A,B{//suppose if it were  
   
 public static void main(String args[]){  
   C obj=new C();  
   obj.msg();//Now which msg() method would be invoked?  
}  
}  
```

output:   
Compile Time Error    

# Polymorphism
The word polymorphism means having many forms. In simple words, we can define polymorphism as the ability of a message to be displayed in more than one form. 

## Method Overloading 
### If a class has multiple methods having the same name but different parameters, it is known as Method Overloading.

There are two ways to overload the method in java
1. By changing the number of arguments
In this example, we have created two methods, first, add() method performs the addition of two numbers and second add method performs the addition of three numbers.

```java
class Adder{  
static int add(int a,int b){return a+b;}  
static int add(int a,int b,int c){return a+b+c;}  
}  
class TestOverloading1{  
public static void main(String[] args){  
System.out.println(Adder.add(11,11));  
System.out.println(Adder.add(11,11,11));  
}}
```

Output:  
22  
33  

2. By changing the data type
In this example, we have created two methods that differ in data type. The first add method receives two integer arguments and the second add method receives two double arguments.

```java
class Adder{  
static int add(int a, int b){return a+b;}  
static double add(double a, double b){return a+b;}  
}  
class TestOverloading2{  
public static void main(String[] args){  
System.out.println(Adder.add(11,11));  
System.out.println(Adder.add(12.3,12.6));  
}}  
```
Output:   
22   
24.9   

## Method Overriding
### If a subclass (child class) has the same method as declared in the parent class, it is known as method overriding in Java.

Consider a scenario where the Bank is a class that provides functionality to get the rate of interest. However, the rate of interest varies according to banks. For example, SBI, ICICI and AXIS banks could provide 8%, 7%, and 9% rates of interest.

```java
//Java Program to demonstrate the real scenario of Java Method Overriding where three classes are overriding the method of a parent class.  
//Creating a parent class.  
class Bank{  
int getRateOfInterest(){return 0;}  
}  
//Creating child classes.  
class SBI extends Bank{  
int getRateOfInterest(){return 8;}  
}  
  
class ICICI extends Bank{  
int getRateOfInterest(){return 7;}  
}  
class AXIS extends Bank{  
int getRateOfInterest(){return 9;}  
}  
//Test class to create objects and call the methods  
class Test2{  
public static void main(String args[]){  
SBI s=new SBI();  
ICICI i=new ICICI();  
AXIS a=new AXIS();  
System.out.println("SBI Rate of Interest: "+s.getRateOfInterest());  
System.out.println("ICICI Rate of Interest: "+i.getRateOfInterest());  
System.out.println("AXIS Rate of Interest: "+a.getRateOfInterest());  
}  
}  
```

Output:   
SBI Rate of Interest: 8   
ICICI Rate of Interest: 7   
AXIS Rate of Interest: 9   

# Abstraction
### Abstraction is a process of hiding the implementation details and showing only functionality to the user.

Another way is it shows only essential things to the user and hides the internal details, for example, sending SMS where you type the text and send the message. You don't know the internal processing of message delivery.

## Abstract class
A class that is declared abstract is known as an abstract class. It can have abstract and non-abstract methods. It needs to be extended and its method implemented. It cannot be instantiated.

```java
abstract class Shape{  
abstract void draw();  
}  
//In a real scenario, implementation is provided by others i.e. unknown by end user  
class Rectangle extends Shape{  
void draw(){System.out.println("drawing rectangle");}  
}  
class Circle1 extends Shape{  
void draw(){System.out.println("drawing circle");}  
}  
//In a real scenario, the method is called by the programmer or user  
class TestAbstraction1{  
public static void main(String args[]){  
Shape s=new Circle1();//In a real scenario, the object is provided through the method, e.g., getShape() method  
s.draw();  
}  
} 
``` 

## Interface
An interface in Java is a blueprint of a class. It has static constants and abstract methods.

```java
interface <interface_name>{  
      
    // declare constant fields  
    // declare methods that abstract   
    // by default.  
} 
``` 

```java
//Interface declaration: by the first user  
interface Drawable{  
void draw();  
}  
//Implementation: by second user  
class Rectangle implements Drawable{  
public void draw(){System.out.println("drawing rectangle");}  
}  
class Circle implements Drawable{  
public void draw(){System.out.println("drawing circle");}  
}  
//Using interface: by the third user  
class TestInterface1{  
public static void main(String args[]){  
Drawable d=new Circle();//In real scenario, object is provided by method e.g. getDrawable()  
d.draw();  
}}  
```

Output:   
drawing circle   

# Encapsulation
### Encapsulation in Java is a process of wrapping code and data together into a single unit, for example, a capsule that is mixed with several medicines.

We can create a fully encapsulated class in Java by making all the data members of the class private. Now we can use setter and getter methods to set and get the data in it.

It provides you with control over the data. Suppose you want to set the value of id which should be greater than 100 only, you can write the logic inside the setter method. You can write the logic not to store the negative numbers in the setter methods.

It is a way to achieve data hiding in Java because other classes will not be able to access the data through the private data members.

```java
package com.javatpoint;  
public class Student{  
//private data member  
private String name;  
//getter method for name  
public String getName(){  
return name;  
}  
//setter method for name  
public void setName(String name){  
this.name=name  
}  
}  
```

```java
package com.javatpoint;  
class Test{  
public static void main(String[] args){  
//creating an instance of the encapsulated class  
Student s=new Student();  
//setting value in the name member  
s.setName("vijay");  
//getting the value of the name member  
System.out.println(s.getName());  
}  
}  
```

## Java Package

A java package is a group of similar types of classes, interfaces and sub-packages.

Package in java can be categorized in two forms, built-in package and user-defined package.
There are many built-in packages such as java, lang, awt, javax, swing, net, io, util, sql etc.

![](https://static.javatpoint.com/images/package.JPG)

### Subpackage in java
The package inside the package is called the subpackage. It should be created to categorize the package further.

























