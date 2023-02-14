# instanceof
instanceof is a keyword that is used for checking if a reference variable is containing a given type of object reference or not. Following is a Java program to show different behaviours of instanceof. Henceforth it is known as a comparison operator where the instance is getting compared to type returning boolean true or false as in java we do not have 0 and 1 boolean return types.

```java
class Main {
    public static void main(String[] args)
    {
 
        // Creating object of class inside main()
        GFG object = new GFG();
 
        // Returning instanceof
        System.out.println(object instanceof GFG);
    }
}
```

Output
true

```java
// Java program to demonstrate the working of instanceof Keyword
// Class 1
// Parent class
class Parent {}

// Class 2
// Child class
class Child extends Parent {}

// Class 3
// Main class
class Main {

	// Main driver method
	public static void main(String[] args)
	{

		// Creating object of child class
		Child cobj = new Child();

		// A simple case
		if (cobj instanceof Child)
			System.out.println("cobj is instance of Child");
		else
			System.out.println(
				"cobj is NOT instance of Child");

		// instanceof returning true for Parent class also
		if (cobj instanceof Parent)
			System.out.println(
				"cobj is instance of Parent");
		else
			System.out.println(
				"cobj is NOT instance of Parent");

		// instanceof returns true for all ancestors

		// Note: Object is ancestor of all classes in Java
		if (cobj instanceof Object)
			System.out.println(
				"cobj is instance of Object");
		else
			System.out.println(
				"cobj is NOT instance of Object");
	}
}
```

Output  
cobj is instance of Child  
cobj is instance of Parent  
cobj is instance of Object   

# Conditional
There are three types of the conditional operator in Java

## Conditional AND
The operator is applied between two Boolean expressions. It is denoted by the two AND operators (&&). It returns true if and only if both expressions are true, else returns false.

## Conditional OR
The operator is applied between two Boolean expressions. It is denoted by the two OR operators (||). It returns true if any of the expressions is true, else returns false.

```java
public class ConditionalOperatorExample  
{  
public static void main(String args[])   
{  
int x=5, y=4, z=7;  
System.out.println(x>y && x>z || y<z);  
System.out.println((x<z || y>z) && x<y);  
}  
}  
```

Output  
true  
false      

## Ternary Operator
The ternary operator (? :) consists of three operands. It is used to evaluate Boolean expressions. The operator decides which value will be assigned to the variable. It is the only conditional operator that accepts three operands. It can be used instead of the if-else statement.

**variable = (condition) ? expression1 : expression2  **

![](https://static.javatpoint.com/core/images/conditional-operator-in-java.png)

```java
//LargestNumberExample.java
public class LargestNumberExample  
{  
public static void main(String args[])  
{  
int x=69;  
int y=89;  
int z=79;  
int largestNumber= (x > y) ? (x > z ? x : z) : (y > z ? y : z);  
System.out.println("The largest numbers is:  "+largestNumber);  
}  
}  
```

Output    
The largest number is: 89

![](https://static.javatpoint.com/core/images/conditional-operator-in-java3.png)

## ! Logical not- 
Reverse the result, returns false if the result is true

# Arithmetic

```java
public class arithop {
 public static void main(String[] args) {
  //Variables Definition and Initialization
  int number1 = 12, number2 = 4;

  //Addition Operation
  int sum = number1 + number2;
  System.out.println("Sum is: " + sum);

  //Subtraction Operation
  int dif = number1 - number2;
  System.out.println("Difference is : " + dif);

  //Multiplication Operation
  int mul = number1 * number2;
  System.out.println("Multiplied value is : " + mul);

  //Division Operation
  int div = number1 / number2;
  System.out.println("Quotient is : " + div);

  //Modulus Operation
  int rem = number1 % number2;
  System.out.println("Remainder is : " + rem);

 }
}
```

output   
Sum is: 16   
Difference is : 8   
Multiplied value is : 48   
Quotient is : 3   
Remainder is : 0    










