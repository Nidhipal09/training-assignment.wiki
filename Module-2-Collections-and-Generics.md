# Equals() and Hashcode() in Java
The equals() and hashcode() are the two important methods provided by the Object class **for comparing objects**. Since the Object class is the parent class for all Java objects, hence all objects inherit the default implementation of these two methods. 

## Java equals()
In java equals() method is used **to compare the equality of two Objects**. The equality can be compared in two ways:

_**1. Shallow comparison:**_ The default implementation of the equals method is defined in Java.lang.Object class which simply checks if two Object references (say x and y) refer to the same Object. i.e. It checks if x == y. Since the Object class has no data members that define its state, it is also known as a shallow comparison.    
_**2. Deep Comparison:**_ Suppose a class provides its own implementation of the equals() method in order to compare the Objects of that class w.r.t state of the Objects. That means data members (i.e. fields) of Objects are to be compared with one another. Such Comparison based on data members is known as a deep comparison.

The java equals() is a method of lang.Object class, and is used to compare two objects.
To compare two objects whether are the same, it compares the values of both objects' attributes. By default, two objects will be the same only if stored in the same memory location.

### Syntax:
public boolean equals(Object obj)  

### Parameter:
obj- It takes the reference object as the parameter, with which we need to make the comparison.

### Returns:
It returns the true if both the objects are the same, else returns false.

## Java hashcode()
A hashcode is **an integer value associated with every object in Java, facilitating the hashing in hash tables.**
To get this hashcode value for an object, we can use the hashcode() method in Java. It is the means hashcode() method that returns the integer hashcode value of the given object.
Since this method is defined in the Object class, hence it is inherited by user-defined classes also.
The hashcode() method returns the same hash value when called on two objects, which are equal according to the equals() method. And if the objects are unequal, it usually returns different hash values.

### Syntax:
public int hashCode()  

### Returns:
It returns the hash code value for the given objects.

![](https://static.javatpoint.com/core/images/equals-and-hashcode-in-java.png)

```java
class Test_hash_equal{  
    public static void main(String[] args){  
        String a = "Andrew";  
        String b = "Andrew";  
  
        if(a.equals(b)){   //checking the equality of objects using equals() methods  
            System.out.println("a & b are equal variables, and their respective hashvalues are:" + " "+ a.hashCode() + " & " + b.hashCode());  
          
        }  
  
        String c = "Maria";  
        String d= "Julie";  
  
        if(!c.equals(d)){    //checking  the equality of objects using equals() method  
            System.out.println("\nc & d are Un-equal variables, and their respective hashvalues are:" + " "+ c.hashCode() + " & " + d.hashCode());  
              
        }  
    }  
}  
```

Output:     
a & b are equal variables, and their respective hash values are: 1965574029 & 1965574029    
c & d are Un-equal variables, and their respective hash values are: 74113750 & 71933245

# Collections- 

## What is Collection?
If we want to represent a group of individual objects as a single entity then we should go for Collection.

## What is Collection Framework?
It defines several classes and interfaces which can be used as a group of objects as a single entity.

## 9-Key Interfaces of Collection Framework
### i. Collection :
* If we want to represent a group of individual objects as a single entity then we should go for Collection.
* Collection interface defines the most common methods which are applicable for any Collection object.
* In general collection interface is considered the root interface of the Collection Framework.

### ii. List:
The list is the child interface of Collection.
* If we want to represent a group of individual objects as a single entity where duplicates are allowed and insertion order preserved then we should go for List.

### iii. Set:
* It is the child interface of Collection.
* If we want to represent a group of individual objects as a single entity where duplicates are not allowed and insertion order not preserved then we should go for Set.

**Difference between List & Set**
List
* Duplicates are allowed
* Insertion order preserved
Set
* Duplicates are not allowed
* Insertion order not preserved

### iv. SortedSet:
It is the child interface of Set.
If we want to represent a group of individual objects as a single entity where duplicates are not allowed but all objects should be inserted according to some sorting order then we should go for SortedSet.

### v. NavigableSet:
* It is the child interface of SortedSet if defines several methods for navigation purposes.

### vi. Queue :
It is the child interface of Collection.
* If we want to represent a group of individual objects prior to processing then we should go for Queue.
Ex: before sending a mail all mail IDs have to store somewhere and in which order we saved the same order mail should be delivered (First in First out) for this requirement Queue concept is the best choice.

_All the above interfaces (Collection, List, Set, SortedSet, NavigableSet and Queue) are meant for representing a group of individual objects._
_If we want to represent a group of objects as key-value pairs then we should go for Map Interface._

### vii. Map:
* Map is not the child interface of Collection.
* If we want to represent a group of individual objects as key-value pairs then should go for Map.
Both key and value are objects, duplicated keys are not allowed but values can be duplicated

### viii. SortedMap:
* It is the child interface of the map.
If we want to represent a group of key-value pairs according to some sorting order of keys then we should go for SortedMap

### ix. NavigableMap:
* It is the child interface of the sorted map, it defines several utility methods for navigation purposes.

![Screenshot_2020-05-15-10-32-27-732_com google android youtube](https://user-images.githubusercontent.com/89642500/217222699-1c52862b-776f-48d8-96df-e1b5adfce360.png)
![Screenshot_2020-05-15-10-32-47-896_com google android youtube](https://user-images.githubusercontent.com/89642500/217222726-b804bc81-e274-426a-bcb8-e7d55e92108a.png)

## ArrayList- 
This class is found in java.util package. The main advantages of ArrayList are, if we declare an array then it’s needed to mention the size but in ArrayList, it is not needed to mention the size of ArrayList if you want to mention the size then you can do it.

```java
// Java program to demonstrate the
// working of ArrayList in Java

import java.io.*;
import java.util.*;

class ArrayListExample {
	public static void main(String[] args)
	{
		// Size of the
		// ArrayList
		int n = 5;

		// Declaring the ArrayList with
		// initial size n
		ArrayList<Integer> arrli
			= new ArrayList<Integer>(n);

		// Appending new elements at
		// the end of the list
		for (int i = 1; i <= n; i++)
			arrli.add(i);

		// Printing elements
		System.out.println(arrli);

		// Remove element at index 3
		arrli.remove(3);

		// Displaying the ArrayList
		// after deletion
		System.out.println(arrli);

		// Printing elements one by one
		for (int i = 0; i < arrli.size(); i++)
			System.out.print(arrli.get(i) + " ");
	}
}
```

Output       
[1, 2, 3, 4, 5]    
[1, 2, 3, 5]   
1 2 3 5     

## LinkedList- 
This class is an implementation of the LinkedList data structure which is a linear data structure where the elements are not stored in contiguous locations and every element is a separate object with a data part and address part. The elements are linked using pointers and addresses. Each element is known as a node.

```java
// Java Program to Demonstrate
// Implementation of LinkedList
// class

// Importing required classes
import java.util.LinkedList;

// Main class
public class GFG {

	// Driver code
	public static void main(String args[])
	{
		// Creating object of the
		// class linked list
		LinkedList<String> ll = new LinkedList<String>();

		// Adding elements to the linked list
		ll.add("A");
		ll.add("B");
		ll.addLast("C");
		ll.addFirst("D");
		ll.add(2, "E");

		System.out.println(ll);

		ll.remove("B");
		ll.remove(3);
		ll.removeFirst();
		ll.removeLast();

		System.out.println(ll);
	}
}
```

Output        
[D, A, E, B, C]   
[A]   

## Stack- 
The class is based on the basic principle of last-in-first-out. In addition to the basic push and pop operations, the class provides three more functions empty, search, and peek.

```java
// Java code for stack implementation

import java.io.*;
import java.util.*;

class Test
{
	// Pushing element on the top of the stack
	static void stack_push(Stack<Integer> stack)
	{
		for(int i = 0; i < 5; i++)
		{
			stack.push(i);
		}
	}
	
	// Popping element from the top of the stack
	static void stack_pop(Stack<Integer> stack)
	{
		System.out.println("Pop Operation:");

		for(int i = 0; i < 5; i++)
		{
			Integer y = (Integer) stack.pop();
			System.out.println(y);
		}
	}

	// Displaying element on the top of the stack
	static void stack_peek(Stack<Integer> stack)
	{
		Integer element = (Integer) stack.peek();
		System.out.println("Element on stack top: " + element);
	}
	
	// Searching elements in the stack
	static void stack_search(Stack<Integer> stack, int element)
	{
		Integer pos = (Integer) stack.search(element);

		if(pos == -1)
			System.out.println("Element not found");
		else
			System.out.println("Element is found at position: " + pos);
	}


	public static void main (String[] args)
	{
		Stack<Integer> stack = new Stack<Integer>();

		stack_push(stack);
		stack_pop(stack);
		stack_push(stack);
		stack_peek(stack);
		stack_search(stack, 2);
		stack_search(stack, 6);
	}
}
```

Output:    
Pop Operation:    
4   
3  
2 
1 
0 
Element on stack top: 4  
Element is found at position: 3 
Element not found 

## ArrayDeque- 
It is also known as Array Double Ended Queue or Array Deck. This is a special kind of array that grows and allows users to add or remove an element from both sides of the queue. 

```java
// Java program to Implement ArrayDeque in Java

// Importing utility classes
import java.util.ArrayDeque;
import java.util.Deque;

// ArrayDequeDemo
public class GGFG {
	public static void main(String[] args)
	{
		// Creating and initializing deque
		// Declaring object of integer type
		Deque<Integer> de_que = new ArrayDeque<Integer>(10);

		// Operations 1
		// add() method

		// Adding custom elements
		// using add() method to insert
		de_que.add(10);
		de_que.add(20);
		de_que.add(30);
		de_que.add(40);
		de_que.add(50);

		// Iterating using for each loop
		for (Integer element : de_que) {
			// Print the corresponding element
			System.out.println("Element : " + element);
		}

		// Operation 2
		// clear() method
		System.out.println("Using clear() ");

		// Clearing all elements using clear() method
		de_que.clear();

		// Operations 3
		// addFirst() method

		// Inserting at the start
		de_que.addFirst(564);
		de_que.addFirst(291);

		// Operation 4
		// addLast() method
		// Inserting at end
		de_que.addLast(24);
		de_que.addLast(14);

		// Display message
		System.out.println(
			"Above elements are removed now");

		// Iterators

		// Display message
		System.out.println(
			"Elements of deque using Iterator :");

		for (Iterator itr = de_que.iterator();
			itr.hasNext();) {
			System.out.println(itr.next());
		}

		// descendingIterator()
		// To reverse the deque order
		System.out.println(
			"Elements of deque in reverse order :");

		for (Iterator dItr = de_que.descendingIterator();
			dItr.hasNext();) {
			System.out.println(dItr.next());
		}

		// Operation 5
		// element() method: to get the Head element
		System.out.println(
			"\nHead Element using element(): "
			+ de_que.element());

		// Operation 6
		// getFirst() method: to get the Head element
		System.out.println("Head Element using getFirst(): "
						+ de_que.getFirst());

		// Operation 7
		// getLast() method: to get the last element
		System.out.println("Last Element using getLast(): "
						+ de_que.getLast());

		// Operation 8
		// toArray() method :
		Object[] arr = de_que.toArray();
		System.out.println("\nArray Size : " + arr.length);

		System.out.print("Array elements : ");

		for (int i = 0; i < arr.length; i++)
			System.out.print(" " + arr[i]);

		// Operation 9
		// peek() method: to get head
		System.out.println("\nHead element : "
						+ de_que.peek());

		// Operation 10
		// poll() method: to get head
		System.out.println("Head element poll : "
						+ de_que.poll());

		// Operation 11
		// push() method
		de_que.push(265);
		de_que.push(984);
		de_que.push(2365);

		// Operation 12
		// remove() method: to get head
		System.out.println("Head element remove : "
						+ de_que.remove());

		System.out.println("The final array is: " + de_que);
	}
}
```

Output   
Element : 10 
Element : 20 
Element : 30 
Element : 40 
Element : 50 
Using clear()  
Above elements are removed now 
Elements of deque using Iterator : 
291 
564 
24 
14  
Elements of deque in reverse order : 
14 
24 
564 
291 

Head Element using element(): 291 
Head Element using getFirst(): 291 
Last Element using getLast(): 14 

Array Size : 4 
Array elements :  291 564 24 14 
Head element : 291 
Head element poll : 291 
Head element remove : 2365 
The final array is: [984, 265, 564, 24, 14] 

## HashSet- 
The HashSet class implements the Set interface, backed by a hash table which is actually a HashMap instance. No guarantee is made as to the iteration order of the set which means that the class does not guarantee the constant order of elements over time. This class permits the null element.

```java
// Java program to illustrate the concept
// of Collection objects stored in a HashSet
import java.io.*;
import java.util.*;

class CollectionObjectStorage {
	
	public static void main(String[] args)
	{
		// Instantiate an object of HashSet
		HashSet<ArrayList> set = new HashSet<>();

		// create ArrayList list1
		ArrayList<Integer> list1 = new ArrayList<>();

		// create ArrayList list2
		ArrayList<Integer> list2 = new ArrayList<>();

		// Add elements using add method
		list1.add(1);
		list1.add(2);
		list2.add(1);
		list2.add(2);
		set.add(list1);
		set.add(list2);

		// print the set size to understand the
		// internal storage of ArrayList in Set
		System.out.println(set.size());
	}
}
```

Output:  
1  

## HashMap- 
HashMap<K, V> is a part of Java’s collection since Java 1.2. This class is found in java.util package. It provides the basic implementation of the Map interface of Java. It stores the data in (Key, Value) pairs, and you can access them by an index of another type (e.g. an Integer). One object is used as a key (index) to another object (value). If you try to insert the duplicate key, it will replace the element of the corresponding key.

```java
// Java program to illustrate the HashMap class of java.util
// package

// Importing HashMap class
import java.util.HashMap;

// Main class
public class GFG {

	// Main driver method
	public static void main(String[] args)
	{
		// Create an empty hash map by declaring object
		// of string and integer type
		HashMap<String, Integer> map = new HashMap<>();

		// Adding elements to the Map
		// using standard put() method
		map.put("vishal", 10);
		map.put("sachin", 30);
		map.put("vaibhav", 20);

		// Print size and content of the Map
		System.out.println("Size of map is:- "
						+ map.size());

		// Printing elements in object of Map
		System.out.println(map);

		// Checking if a key is present and if
		// present, print value by passing
		// random element
		if (map.containsKey("vishal")) {

			// Mapping
			Integer a = map.get("vishal");

			// Printing value for the corresponding key
			System.out.println("value for key"
							+ " \"vishal\" is:- " + a);
		}
	}
}
```

Output   
Size of map is:- 3 
{vaibhav=20, vishal=10, sachin=30} 
value for key "vishal" is:- 10 

## Comparable and Comparator in Java

Java provides two interfaces to sort objects using data members of the class: 
###  Comparable

A comparable object is capable of comparing itself with another object. The class itself must implement the java.lang.Comparable interface to compare its instances. 

```java
// A Java program to demonstrate the use of Comparable
import java.io.*;
import java.util.*;

// A class 'Movie' that implements Comparable
class Movie implements Comparable<Movie>
{
	private double rating;
	private String name;
	private int year;

	// Used to sort movies by year
	public int compareTo(Movie m)
	{
		return this.year - m.year;
	}

	// Constructor
	public Movie(String nm, double rt, int yr)
	{
		this.name = nm;
		this.rating = rt;
		this.year = yr;
	}

	// Getter methods for accessing private data
	public double getRating() { return rating; }
	public String getName() { return name; }
	public int getYear()	 { return year; }
}

// Driver class
class Main
{
	public static void main(String[] args)
	{
		ArrayList<Movie> list = new ArrayList<Movie>();
		list.add(new Movie("Force Awakens", 8.3, 2015));
		list.add(new Movie("Star Wars", 8.7, 1977));
		list.add(new Movie("Empire Strikes Back", 8.8, 1980));
		list.add(new Movie("Return of the Jedi", 8.4, 1983));

		Collections.sort(list);

		System.out.println("Movies after sorting : ");
		for (Movie movie: list)
		{
			System.out.println(movie.getName() + " " +
							movie.getRating() + " " +
							movie.getYear());
		}
	}
}
```

Output:    
Movies after sorting :  

Star Wars 8.7 1977 

Empire Strikes Back 8.8 1980 

Return of the Jedi 8.4 1983  

Force Awakens 8.3 2015   

Now, suppose we want to sort movies by their rating and names as well. When we make a collection element comparable(by having it implement Comparable), we get only one chance to implement the compareTo() method. The solution is using Comparator.

### Comparator
Unlike Comparable, the Comparator is external to the element type we are comparing. It’s a separate class. We create multiple separate classes (that implement Comparator) to compare by different members.

```java
//A Java program to demonstrate Comparator interface
import java.io.*;
import java.util.*;

// A class 'Movie' that implements Comparable
class Movie implements Comparable<Movie>
{
	private double rating;
	private String name;
	private int year;

	// Used to sort movies by year
	public int compareTo(Movie m)
	{
		return this.year - m.year;
	}

	// Constructor
	public Movie(String nm, double rt, int yr)
	{
		this.name = nm;
		this.rating = rt;
		this.year = yr;
	}

	// Getter methods for accessing private data
	public double getRating() { return rating; }
	public String getName() { return name; }
	public int getYear()	 { return year; }
}

// Class to compare Movies by ratings
class RatingCompare implements Comparator<Movie>
{
	public int compare(Movie m1, Movie m2)
	{
		if (m1.getRating() < m2.getRating()) return -1;
		if (m1.getRating() > m2.getRating()) return 1;
		else return 0;
	}
}

// Class to compare Movies by name
class NameCompare implements Comparator<Movie>
{
	public int compare(Movie m1, Movie m2)
	{
		return m1.getName().compareTo(m2.getName());
	}
}

// Driver class
class Main
{
	public static void main(String[] args)
	{
		ArrayList<Movie> list = new ArrayList<Movie>();
		list.add(new Movie("Force Awakens", 8.3, 2015));
		list.add(new Movie("Star Wars", 8.7, 1977));
		list.add(new Movie("Empire Strikes Back", 8.8, 1980));
		list.add(new Movie("Return of the Jedi", 8.4, 1983));

		// Sort by rating : (1) Create an object of ratingCompare
		//				 (2) Call Collections.sort
		//				 (3) Print Sorted list
		System.out.println("Sorted by rating");
		RatingCompare ratingCompare = new RatingCompare();
		Collections.sort(list, ratingCompare);
		for (Movie movie: list)
			System.out.println(movie.getRating() + " " +
							movie.getName() + " " +
							movie.getYear());


		// Call overloaded sort method with RatingCompare
		// (Same three steps as above)
		System.out.println("\nSorted by name");
		NameCompare nameCompare = new NameCompare();
		Collections.sort(list, nameCompare);
		for (Movie movie: list)
			System.out.println(movie.getName() + " " +
							movie.getRating() + " " +
							movie.getYear());

		// Uses Comparable to sort by year
		System.out.println("\nSorted by year");
		Collections.sort(list);
		for (Movie movie: list)
			System.out.println(movie.getYear() + " " +
							movie.getRating() + " " +
							movie.getName()+" ");
	}
}
```

Output :     
Sorted by rating   
8.3 Force Awakens 2015 
8.4 Return of the Jedi 1983 
8.7 Star Wars 1977  
8.8 Empire Strikes Back 1980 

Sorted by name   
Empire Strikes Back 8.8 1980 
Force Awakens 8.3 2015 
Return of the Jedi 8.4 1983 
Star Wars 8.7 1977   

Sorted by year   
1977 8.7 Star Wars  
1980 8.8 Empire Strikes Back  
1983 8.4 Return of the Jedi  
2015 8.3 Force Awakens 
 
# Collections Sorting

### We can sort the elements of:
1. String objects
2. Wrapper class objects
3. User-defined class objects

Collections class provides static methods for sorting the elements of a collection.

### Method of Collections class for sorting List elements

public void sort(List list): is used to sort the elements of List. List elements must be of the Comparable type.

```java
import java.util.*;  
class TestSort1{  
public static void main(String args[]){  
  
ArrayList<String> al=new ArrayList<String>();  
al.add("Viru");  
al.add("Saurav");  
al.add("Mukesh");  
al.add("Tahir");  
  
Collections.sort(al);  
Iterator itr=al.iterator();  
while(itr.hasNext()){  
System.out.println(itr.next());  
 }  
}  
}  
```

output:
Mukesh
Saurav
Tahir
Viru

```java
import java.util.*;  
class TestSort2{  
public static void main(String args[]){  
  
ArrayList<String> al=new ArrayList<String>();  
        al.add("Viru");    
        al.add("Saurav");    
        al.add("Mukesh");    
        al.add("Tahir");   
          
        Collections.sort(al,Collections.reverseOrder());  
        Iterator i=al.iterator();  
        while(i.hasNext())  
        {  
            System.out.println(i.next());  
        }  
}  
}  
```

output:
Viru
Tahir
Saurav
Mukesh
       
Example to sort user-defined class objects

```java
import java.util.*;  
  
class Student implements Comparable<Student> {  
    public String name;  
  public Student(String name) {  
    this.name = name;  
  }  
  public int compareTo(Student person) {  
    return name.compareTo(person.name);  
      
  }   
}  
public class TestSort4 {  
  public static void main(String[] args) {  
      ArrayList<Student> al=new ArrayList<Student>();  
      al.add(new Student("Viru"));  
      al.add(new Student("Saurav"));  
      al.add(new Student("Mukesh"));  
      al.add(new Student("Tahir"));  
      
    Collections.sort(al);  
    for (Student s : al) {  
      System.out.println(s.name);  
    }  
  }  
}  
```

output:
Mukesh
Saurav
Tahir
Viru








# Generics
  
Generics means parameterized types. The idea is to allow type (Integer, String, … etc., and user-defined types) to be a parameter to methods, classes, and interfaces. Using Generics, it is possible to create classes that work with different data types.

### Why Generics?
The Object is the superclass of all other classes, and Object reference can refer to any object. These features lack type safety. Generics add that type of safety feature.

## Types of Java Generics
1. Generic Method: Generic Java method takes a parameter and returns some value after performing a task. It is exactly like a normal function, however, a generic method has type parameters that are cited by actual type. This allows the generic method to be used in a more general way. 

We can also write generic functions that can be called with different types of arguments based on the type of arguments passed to the generic method. The compiler handles each method.
// Java program to show the working of user-defined
// Generic functions

```java
class Test {
	// A Generic method example
	static <T> void genericDisplay(T element)
	{
		System.out.println(element.getClass().getName()
						+ " = " + element);
	}

	// Driver method
	public static void main(String[] args)
	{
		// Calling generic method with an Integer argument
		genericDisplay(11);

		// Calling generic method with a String argument
		genericDisplay("GeeksForGeeks");

		// Calling generic method with a double argument
		genericDisplay(1.0);
	}
}
```

Output
java.lang.Integer = 11
java.lang.String = GeeksForGeeks
java.lang.Double = 1.0

2. Generic Classes: A generic class is implemented exactly like a non-generic class. The only difference is that it contains a type parameter section. There can be more than one type of parameter, separated by a comma. The classes, which accept one or more parameters, ​are known as parameterized classes or parameterized types.

// To create an instance of a generic class 
BaseType <Type> obj = new BaseType <Type>()

```java
// Java program to show the working of user-defined
// Generic classes

// We use < > to specify Parameter type
class Test<T> {
	// An object of type T is declared
	T obj;
	Test(T obj) { this.obj = obj; } // constructor
	public T getObject() { return this.obj; }
}

// Driver class to test above
class Main {
	public static void main(String[] args)
	{
		// instance of Integer type
		Test<Integer> iObj = new Test<Integer>(15);
		System.out.println(iObj.getObject());

		// instance of String type
		Test<String> sObj
			= new Test<String>("GeeksForGeeks");
		System.out.println(sObj.getObject());
	}
}
```

Output
15
GeeksForGeeks

We can also pass multiple Type parameters in Generic classes.
// Java program to show multiple
// type parameters in Java Generics

// We use < > to specify Parameter type

```java
class Test<T, U>
{
	T obj1; // An object of type T
	U obj2; // An object of type U

	// constructor
	Test(T obj1, U obj2)
	{
		this.obj1 = obj1;
		this.obj2 = obj2;
	}

	// To print objects of T and U
	public void print()
	{
		System.out.println(obj1);
		System.out.println(obj2);
	}
}

// Driver class to test above
class Main
{
	public static void main (String[] args)
	{
		Test <String, Integer> obj =
			new Test<String, Integer>("GfG", 15);

		obj.print();
	}
}
```

Output
GfG
15

## Type Parameters in Java Generics
The type parameters naming conventions are important to learn generics thoroughly. The common type parameters are as follows:

T – Type
E – Element
K – Key
N – Number
V – Value




