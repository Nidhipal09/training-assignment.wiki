# for loop

```java
for(initialization, condition, increment/decrement) {    
//block of statements    
}  
```  

![](https://static.javatpoint.com/core/images/control-flow-in-java.png)

```java
//Calculation.java
public class Calculation {  
public static void main(String[] args) {  
// TODO Auto-generated method stub  
int sum = 0;  
for(int j = 1; j<=10; j++) {  
sum = sum + j;  
}  
System.out.println("The sum of first 10 natural numbers is " + sum);  
}  
} 
``` 

Output:   
The sum of first 10 natural numbers is 55   

# for-each loop

```java
for(data_type var : array_name/collection_name){    
//statements    
}    
```

Consider the following example to understand the functioning of the for-each loop in Java.

```java
//Calculation.java
public class Calculation {    
public static void main(String[] args) {    
// TODO Auto-generated method stub    
String[] names = {"Java","C","C++","Python","JavaScript"};    
System.out.println("Printing the content of the array names:\n");    
for(String name:names) {    
System.out.println(name);    
}    
}    
}   
```
 
Output:  
Printing the content of the array names:  
Java  
C  
C++  
Python  
JavaScript  

# while loop

```java
while(condition){    
//looping statements    
}    
```

```java
//Calculation .java
public class Calculation {    
public static void main(String[] args) {    
// TODO Auto-generated method stub    
int i = 0;    
System.out.println("Printing the list of first 10 even numbers \n");    
while(i<=10) {    
System.out.println(i);    
i = i + 2;    
}    
}    
}    
```

Output:  
Printing the list of first 10 even numbers    
0  
2  
4  
6  
8  
10    

# do-while loop
When the number of iteration is not known and we have to execute the loop at least once, we can use do-while loop.

```java
do     
{    
//statements    
} while (condition);   
``` 

# break statement
the [break statement](https://www.javatpoint.com/java-break) is used to break the current flow of the program and transfer the control to the next statement outside a loop or switch statement. However, it breaks only the inner loop in the case of the nested loop.

```java
//BreakExample.java
public class BreakExample {  
  
public static void main(String[] args) {  
// TODO Auto-generated method stub  
for(int i = 0; i<= 10; i++) {  
System.out.println(i);  
if(i==6) {  
break;  
}  
}  
}  
} 
```
 
Output:  
0  
1  
2  
3  
4  
5  
6   

# continue statement
the [continue statement](https://www.javatpoint.com/java-continue) doesn't break the loop, whereas, it skips the specific part of the loop and jumps to the next iteration of the loop immediately.

```java
public class Main {
  public static void main(String[] args) {
    for (int i = 0; i < 10; i++) {
      if (i == 4) {
        continue;
      }
      System.out.println(i);
    }  
  }
}
```

output:   
0  
1  
2  
3   
5  
6   
7   
8  
9  

# Switch statement
The Java switch statement executes one statement from multiple conditions. It is like if-else-if ladder statement.

```java
public class SwitchStringExample {    
public static void main(String[] args) {    
    //Declaring String variable  
    String levelString="Expert";  
    int level=0;  
    //Using String in Switch expression  
    switch(levelString){    
    //Using String Literal in Switch case  
    case "Beginner": level=1;  
    break;    
    case "Intermediate": level=2;  
    break;    
    case "Expert": level=3;  
    break;    
    default: level=0;  
    break;  
    }    
    System.out.println("Your Level is: "+level);  
}    
}  
``` 

Output:     
Your Level is: 3

