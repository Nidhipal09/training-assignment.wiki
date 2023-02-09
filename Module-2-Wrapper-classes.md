Wrapper classes provide a way to use primitive data types (int, boolean, etc..) as objects.

![](https://javagoal.com/wp-content/uploads/2020/09/28.png)

Sometimes you must use wrapper classes, for example when working with Collection objects, such as ArrayList, where primitive types cannot be used (the list can only store objects):

Example     
ArrayList<int> myNumbers = new ArrayList<int>(); // Invalid               
ArrayList<Integer> myNumbers = new ArrayList<Integer>(); // Valid          

## Creating Wrapper Objects

```java
public class Main {
  public static void main(String[] args) {
    Integer myInt = 5;
    Double myDouble = 5.99;
    Character myChar = 'A';
    System.out.println(myInt);
    System.out.println(myDouble);
    System.out.println(myChar);
  }
}
```
output:            
5   
5.99    
A    

**Autoboxing and unboxing features convert primitives into objects and objects into primitives automatically. The automatic conversion of a primitive into an object is known as autoboxing and vice-versa unboxing.**

### Autoboxing
The **automatic conversion of primitive data type into its corresponding wrapper class** is known as autoboxing, for example, **byte to Byte, char to Character, int to Integer, long to Long, float to Float, boolean to Boolean, double to Double, and short to Short.**

```java
public class WrapperExample1{  
public static void main(String args[]){  
//Converting int into Integer  
int a=20;  
Integer i=Integer.valueOf(a);//converting int into Integer explicitly  
Integer j=a;//autoboxing, now compiler will write Integer.valueOf(a) internally  
  
System.out.println(a+" "+i+" "+j);  
}}  
```

Output:               
20 20 20

### Unboxing
The **automatic conversion of wrapper type into its corresponding primitive type is known as unboxing**. It is the reverse process of autoboxing.

```java
public class WrapperExample2{    
public static void main(String args[]){    
//Converting Integer to int    
Integer a=new Integer(3);    
int i=a.intValue();//converting Integer to int explicitly  
int j=a;//unboxing, now compiler will write a.intValue() internally    
    
System.out.println(a+" "+i+" "+j);    
}}    
```

Output:                 
3 3 3




