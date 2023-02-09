# Lamda expressions

A lambda expression is a short block of code that takes in parameters and returns a value. Lambda expressions are similar to methods, but they do not need a name and they can be implemented right in the body of a method.

### Syntax
The simplest lambda expression contains a single parameter and an expression:
parameter -> expression

To use more than one parameter, wrap them in parentheses:
(parameter1, parameter2) -> expression

Use a lambda expression in the ArrayList's forEach() method to print every item in the list:

```java
import java.util.ArrayList;

public class Main {
  public static void main(String[] args) {
    ArrayList<Integer> numbers = new ArrayList<Integer>();
    numbers.add(5);
    numbers.add(9);
    numbers.add(8);
    numbers.add(1);
    numbers.forEach( (n) -> { System.out.println(n); } );
  }
}
```
​
output:    
5
9
8
1

## Functional Interfaces in Java
A functional interface is an interface that contains only one abstract method. They can have only one functionality to exhibit. 

From Java 8 onwards, lambda expressions can be used to represent the instance of a functional interface.
Functional interfaces are included in Java SE 8 with Lambda expressions and Method references in order to make code more readable, clean, and straightforward. 

Before Java 8, we had to create anonymous inner class objects or implement these interfaces.

```java
// Java program to demonstrate the functional interface
class Test {
	public static void main(String args[])
	{
		// create an anonymous inner-class object
		new Thread(new Runnable() {
			@Override public void run()
			{
				System.out.println("New thread created");
			}
		}).start();
	}
}
```

output:    
New thread created

Java 8 onwards, we can assign lambda expression to its functional interface object like this:

```java
// Java program to demonstrate Implementation of
// functional interface using lambda expressions
class Test {
	public static void main(String args[])
	{

		// lambda expression to create the object
		new Thread(() -> {
			System.out.println("New thread created");
		}).start();
	}
}
```

Output:     
New thread created

### Some Built-in Java Functional Interfaces
**Runnable** –> This interface only contains the run() method.         
**Comparable** –> This interface only contains the compareTo() method.    
**ActionListener** –> This interface only contains the actionPerformed() method.    
**Callable** –> This interface only contains the call() method.    

Java SE 8 included four main kinds of functional interfaces which can be applied in multiple situations. These are:
* Consumer
* Predicate
* Function 
* Supplier

# 1. Consumer 
The consumer interface of the functional interface is the one that accepts only one argument or a gentrified argument. The consumer interface has no return value. It returns nothing.

## Bi-Consumer – 
Bi-Consumer is the most exciting variant of the Consumer interface. The consumer interface takes only one argument, but on the other side, the Bi-Consumer interface takes two arguments. Both, Consumer and Bi-Consumer have no return value. It also returns nothing just like the Consumer interface. It is used in iterating through the entries of the map. 

### Syntax / Prototype of Consumer Functional Interface – 
Consumer<Integer> consumer = (value) -> System.out.println(value);

This implementation of the Java Consumer functional interface prints the value passed as a parameter to the print statement.

# 2. Predicate 
In scientific logic, a function that accepts an argument and, in return, generates a boolean value as an answer is known as a predicate. Similarly, in the java programming language, a predicate functional interface of java is a type of function that accepts a single value or argument and does some sort of processing on it and returns a boolean (True/ False) answer. The implementation of the Predicate functional interface also encapsulates the logic of filtering (a process that is used to filter stream components on the base of a provided predicate) in Java.

## Bi-Predicate – 
Bi-Predicate is also an extension of the Predicate functional interface, which, instead of one, takes two arguments, does some processing, and returns the boolean value.

### Syntax of Predicate Functional Interface – 
public interface Predicate<T> {
   boolean test(T t);
}

The Java predicate functional interface can also be implemented using Lambda expressions. An example of the implementation of the Predicate functional interface is given below – 
Predicate predicate = (value) -> value != null;

# 3. Function  
A function is a type of functional interface in Java that receives only a single argument and returns a value after the required processing.

## Bi-Function – 
The Bi-Function is substantially related to a Function. Besides, it takes two arguments, whereas Function accepts one argument. 

### The prototype and syntax of Bi-Function are given below –
@FunctionalInterface
public interface BiFunction<T, U, R> 
{
  R apply(T t, U u);
  .......
}

In the above code of interface, T, and U are the inputs, and there is only one output that is R

## Unary Operator and Binary Operator – 
There are also two other functional interfaces which are named Unary Operator and Binary Operator. They both extend the Function and Bi-Function, respectively.

The prototype of the Unary Operator and Binary Operator is given below –

### 1. Unary Operator
@FunctionalInterface
public interface UnaryOperator<T> extends Function<T, U> 
{
    ……...
}

### 2. Binary Operator
@FunctionalInterface
public interface BinaryOperator<T> extends BiFunction<T, U, R> 
{
    ……...
}

# 4. Supplier 
The Supplier functional interface is also a type of functional interface that does not take any input or argument and yet returns a single output.

### Syntax / Prototype of Supplier Functional Interface is –
@FunctionalInterface
public interface Supplier<T>{
 
// gets a result
………….
 
// returns the specific result
…………
 
T.get();
}

```java
// A simple program to demonstrate the use
// of predicate interface

import java.util.*;
import java.util.function.Predicate;

class Test {
	public static void main(String args[])
	{

		// create a list of strings
		List<String> names = Arrays.asList(
			"Geek", "GeeksQuiz", "g1", "QA", "Geek2");

		// declare the predicate type as a string and use
		// lambda expression to create an object
		Predicate<String> p = (s) -> s.startsWith("G");

		// Iterate through the list
		for (String st: names) {
			// call the test method
			if (p.test(st))
				System.out.println(st);
		}
	}
}
```

# Using Java Streams with Collections:
Java Streams provide a way to process data in a functional way, including processing collections.

```java
// Create a list of integers
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

// Use the stream API to filter and map the elements in the list
List<Integer> filteredAndSquared = numbers.stream()
.filter(n -> n % 2 == 0)
.map(n -> n * n)
.collect(Collectors.toList());

System.out.println(filteredAndSquared); // Output: [4, 16]

```





























































































































