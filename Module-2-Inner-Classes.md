Java inner class or nested class is a class that is declared inside the class or interface. We use inner classes **to logically group classes and interfaces in one place to be more readable and maintainable.**

**Additionally, it can access all the members of the outer class, including private data members and methods.**

### Syntax of Inner class

class Java_Outer_class{  
 //code  
 class Java_Inner_class{  
  //code  
 }  
}  

### Need of Java Inner class
**Sometimes users need to program a class in such a way that no other class can access it.** Therefore, it would be better if you include it within other classes.

# Types of Nested classes
There are two types of nested classes non-static and static nested classes. The non-static nested classes are also known as inner classes.

1. Member inner class
2. Anonymous inner class
3. Local inner class
4. Static nested class

## Member Inner class
**A non-static class that is created inside a class but outside a method** is called a member inner class. It is also known as a **regular inner class**. It can be declared with access modifiers like public, default, private, and protected.

**Syntax:**

class Outer{  
 //code  
 class Inner{  
  //code  
 }  
}  

```java
class TestMemberOuter1{  
 private int data=30;  
 class Inner{  
  void msg(){System.out.println("data is "+data);}  
 }  
 public static void main(String args[]){  
  TestMemberOuter1 obj=new TestMemberOuter1();  
  TestMemberOuter1.Inner in=obj.new Inner();  
  in.msg();  
 }  
}
```

Output:     
data is 30

## Java Anonymous inner class
**A class that has no name** is known as an anonymous inner class in Java. It should be used if you have to override a method of class or interface. Java Anonymous inner class can be created in two ways:

* Class (may be abstract or concrete).
* Interface

**Java anonymous inner class example using class**

```java
abstract class Person{  
  abstract void eat();  
}  
class TestAnonymousInner{  
 public static void main(String args[]){  
  Person p=new Person(){  
  void eat(){System.out.println("nice fruits");}  
  };  
  p.eat();  
 }  
}  
```

output:     
nice fruits

**Java anonymous inner class example using the interface**

```java
interface Eatable{  
 void eat();  
}  
class TestAnnonymousInner1{  
 public static void main(String args[]){  
 Eatable e=new Eatable(){  
  public void eat(){System.out.println("nice fruits");}  
 };  
 e.eat();  
 }  
}  
```

Output:     
nice fruits

## Java Local inner class
**A class i.e., created inside a method**, is called a local inner class in java. _Local Inner Classes are the inner classes that are defined inside a block. Generally, this block is a method body. Sometimes this block can be a for loop, or an if clause._ Local Inner classes are not a member of any enclosing classes. They belong to the block they are defined within, due to which local inner classes cannot have any access modifiers associated with them. However, they can be marked as final or abstract. These classes have access to the fields of the class enclosing it.

```java
public class localInner1{  
 private int data=30;//instance variable  
 void display(){  
  class Local{  
   void msg(){System.out.println(data);}  
  }  
  Local l=new Local();  
  l.msg();  
 }  
 public static void main(String args[]){  
  localInner1 obj=new localInner1();  
  obj.display();  
 }  
}  
```

Output:     
30

## Java static nested class
**A static class is a class that is created inside a class**, and is called a static nested class in Java. _It cannot access non-static data members and methods. It can be accessed by outer class name. _
_It can access static data members of the outer class, including private. The static nested class cannot access non-static (instance) data members_

**Java static nested class example with instance method **

```java
class TestOuter1{  
  static int data=30;  
  static class Inner{  
   void msg(){System.out.println("data is "+data);}  
  }  
  public static void main(String args[]){  
  TestOuter1.Inner obj=new TestOuter1.Inner();  
  obj.msg();  
  }  
}  
```

Output:     
data is 30

**Java static nested class example with a static method**
If you have the static member inside the static nested class, you don't need to create an instance of the static nested class.

```java
public class TestOuter2{  
  static int data=30;  
  static class Inner{  
   static void msg(){System.out.println("data is "+data);}  
  }  
  public static void main(String args[]){  
  TestOuter2.Inner.msg();//no need to create the instance of static nested class  
  }  
}  
```

Output:     
data is 30