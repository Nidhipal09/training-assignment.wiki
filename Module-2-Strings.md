# Definition
In Java, the string is basically an object that represents a sequence of char values. **An array of characters works the same as Java string**. For example:

char[] ch={'j','a','v','a','t','p','o','i','n','t'};  

String s=new String(ch);  
is the same as:    
String s="javatpoint";  

## How to create a string object?
There are two ways to create a String object:

### 1) String Literal
Java String literal is created **by using double quotes**. For Example:
String s="welcome";  

Each time you create a string literal, the JVM checks the **" string constant pool"** first. If the string already exists in the pool, a reference to the pooled instance is returned. If the string doesn't exist in the pool, a new string instance is created and placed in the pool. For example:

String s1="Welcome";  
String s2="Welcome";//It doesn't create a new instance  

![](https://static.javatpoint.com/core/images/java-string.png)

In the above example, only one object will be created. Firstly, JVM will not find any string object with the value "Welcome" in the string constant pool which is why it will create a new object. After that it will find the string with the value "Welcome" in the pool, it will not create a new object but will return the reference to the same instance.

### 2) By new keyword
String s=new String("Welcome");//creates two objects and one reference variable  

In such a case, JVM will create a new string object in normal (non-pool) heap memory, and the literal "Welcome" will be placed in the string constant pool. The variable s will refer to the object in a heap (non-pool).

Java String Example

```java
public class StringExample{    
public static void main(String args[]){    
String s1="java";//creating string by Java string literal    
char ch[]={'s','t','r','i','n','g','s'};    
String s2=new String(ch);//converting char array to string    
String s3=new String("example");//creating Java string by new keyword    
System.out.println(s1);    
System.out.println(s2);    
System.out.println(s3);    
}}    
```

Output:                
java
strings
example

## Immutable String in Java
**String objects are immutable. **Immutable simply means unmodifiable or unchangeable.

**Once a String object is created its data or state can't be changed but a new String object is created.**

```java
class Testimmutablestring{  
 public static void main(String args[]){  
   String s="Sachin";  
   s.concat(" Tendulkar");//concat() method appends the string at the end  
   System.out.println(s);//will print Sachin because strings are immutable objects  
 }  
}  
```

Output:              
Sachin

![](https://static.javatpoint.com/core/images/immutable-string-in-java.png)

## Java StringBuffer Class
Java StringBuffer class is used to create **mutable** (modifiable) String objects. The StringBuffer class in Java is the same as String class except it is mutable i.e. it can be changed.

**Java StringBuffer class is thread-safe i.e. multiple threads cannot access it simultaneously.**

What is a mutable String?
A String that can be modified or changed is known as **mutable** String. StringBuffer and StringBuilder classes are used for creating mutable strings.

### 1) StringBuffer Class append() Method
The append() method concatenates the given argument with this String.

```java
class StringBufferExample{  
public static void main(String args[]){  
StringBuffer sb=new StringBuffer("Hello ");  
sb.append("Java");//now original string is changed  
System.out.println(sb);//prints Hello Java  
}  
}
```  

Output:             
Hello Java

### 2) StringBuffer insert() Method
The insert() method inserts the given String with this string at the given position.

```java
class StringBufferExample2{  
public static void main(String args[]){  
StringBuffer sb=new StringBuffer("Hello ");  
sb.insert(1,"Java");//now original string is changed  
System.out.println(sb);//prints HJavaello  
}  
} 
```
 
Output:               
HJavaello

### 3) StringBuffer replace() Method
The replace() method replaces the given String from the specified beginIndex and endIndex.

```java
class StringBufferExample3{  
public static void main(String args[]){  
StringBuffer sb=new StringBuffer("Hello");  
sb.replace(1,3,"Java");  
System.out.println(sb);//prints HJavalo  
}  
}  
```

Output:              
HJavalo 

### 4) StringBuffer delete() Method
The delete() method of the StringBuffer class deletes the String from the specified beginIndex to endIndex.

```java
class StringBufferExample4{  
public static void main(String args[]){  
StringBuffer sb=new StringBuffer("Hello");  
sb.delete(1,3);  
System.out.println(sb);//prints Hlo  
}  
}  
```

Output:               
Hlo
 
### 5) StringBuffer reverse() Method
The reverse() method of the StringBuilder class reverses the current String.

```java
class StringBufferExample5{  
public static void main(String args[]){  
StringBuffer sb=new StringBuffer("Hello");  
sb.reverse();  
System.out.println(sb);//prints olleH  
}  
}  
```

Output:                    
olleH  


## Java StringBuilder Class
**The Java StringBuilder class is the same as the StringBuffer class except that it is non-synchronized.**

## Java String Class Methods

### Java String toUpperCase() and toLowerCase() method
The Java String toUpperCase() method converts this String into an uppercase letter and String toLowerCase() method into a lowercase letter.

```java
public class Stringoperation1  
{  
public static void main(String ar[])  
{  
String s="Sachin";    
System.out.println(s.toUpperCase());//SACHIN    
System.out.println(s.toLowerCase());//sachin    
System.out.println(s);//Sachin(no change in original)    
}  
}  
```

Output:              
SACHIN
sachin
Sachin

### Java String trim() method
The String class trim() method eliminates white spaces before and after the String.

```java
public class Stringoperation2  
{  
public static void main(String ar[])  
{  
String s="  Sachin  ";    
System.out.println(s);//  Sachin      
System.out.println(s.trim());//Sachin    
}  
}  
```

Output:           
Sachin  
Sachin

### Java String startsWith() and endsWith() method
The method startsWith() checks whether the String starts with the letters passed as arguments and endsWith() method checks whether the String ends with the letters passed as arguments.

```java
public class Stringoperation3  
{  
public static void main(String ar[])  
{  
String s="Sachin";    
 System.out.println(s.startsWith("Sa"));//true    
 System.out.println(s.endsWith("n"));//true    
}  
}  
```

Output:       
true
true

### Java String charAt() Method
The String class charAt() method returns a character at the specified index.

```java
public class Stringoperation4  
{  
public static void main(String ar[])  
{  
String s="Sachin";    
System.out.println(s.charAt(0));//S    
System.out.println(s.charAt(3));//h    
}  
}  
```

Output:         
S
h

### Java String length() Method
The String class length() method returns the length of the specified String.

```java
public class Stringoperation5  
{  
public static void main(String ar[])  
{  
String s="Sachin";    
System.out.println(s.length());//6    
}  
}  
```

Output:            
6

### Java String intern() Method
A pool of strings, initially empty, is maintained privately by the class String.

When the intern method is invoked, if the pool already contains a String equal to this String object as determined by the equals(Object) method, then the String from the pool is returned. Otherwise, this String object is added to the pool and a reference to this String object is returned.

```java
public class Stringoperation6  
{  
public static void main(String ar[])  
{  
String s=new String("Sachin");    
String s2=s.intern();    
System.out.println(s2);//Sachin    
}  
}  
```

Output:       
Sachin

### Java String valueOf() Method
The String class valueOf() method converts given types such as int, long, float, double, boolean, char and char array into String.

```java
public class Stringoperation7  
{  
public static void main(String ar[])  
{  
int a=10;    
String s=String.valueOf(a);    
System.out.println(s+10);    
}  
}  
```

Output:      
1010

### Java String replace() Method
The String class replace() method replaces all occurrences of the first sequence of characters with the second sequence of characters.

```java
public class Stringoperation8  
{  
public static void main(String ar[])  
{  
String s1="Java is a programming language. Java is a platform. Java is an Island.";      
String replaceString=s1.replace("Java", "Kava");//replaces all occurrences of "Java" to "Kava"      
System.out.println(replaceString);    
}  
}  
```
   
Output:      
Kava is a programming language. Kava is a platform. Kava is an Island.

 