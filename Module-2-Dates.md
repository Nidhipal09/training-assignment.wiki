Java does not have a built-in Date class, but we can import the java.time package to work with the date and time API. The package includes many date and time classes. For example:

_**Class**_	            _**Description**_
LocalDate	    Represents a date (year, month, day (yyyy-MM-dd))
LocalTime 	    Represents a time (hour, minute, second and nanoseconds (HH-mm-ss-ns))
LocalDateTime	    Represents both a date and a time (yyyy-MM-dd-HH-mm-ss-ns)
DateTimeFormatter   Formatter for displaying and parsing date-time objects


## Display Current Date

```java
import java.time.LocalDate; // import the LocalDate class

public class Main {
  public static void main(String[] args) {
    LocalDate myObj = LocalDate.now(); // Create a date object
    System.out.println(myObj); // Display the current date
  }
}
```

The output will be:
2023-02-03

## Display Current Time

```java
import java.time.LocalTime; // import the LocalTime class

public class Main {
  public static void main(String[] args) {
    LocalTime myObj = LocalTime.now();
    System.out.println(myObj);
  }
}
```

The output will be:
06:33:22.645415

## Display Current Date and Time

```java
import java.time.LocalDateTime; // import the LocalDateTime class

public class Main {
  public static void main(String[] args) {
    LocalDateTime myObj = LocalDateTime.now();
    System.out.println(myObj);
  }
}
```

The output will be:
2023-02-03T06:33:22.646917

## Formatting Date and Time
The "T" in the example above is used to separate the date from the time. You can use the DateTimeFormatter class with the ofPattern() method in the same package to format or parse date-time objects. The following example will remove both the "T" and nanoseconds from the date-time:

Example

```java
import java.time.LocalDateTime; // Import the LocalDateTime class
import java.time.format.DateTimeFormatter; // Import the DateTimeFormatter class

public class Main {
  public static void main(String[] args) {
    LocalDateTime myDateObj = LocalDateTime.now();
    System.out.println("Before formatting: " + myDateObj);
    DateTimeFormatter myFormatObj = DateTimeFormatter.ofPattern("dd-MM-yyyy HH:mm:ss");

    String formattedDate = myDateObj.format(myFormatObj);
    System.out.println("After formatting: " + formattedDate);
  }
}
```

The output will be:
Before Formatting: 2023-02-03T06:33:22.646126
After Formatting: 03-02-2023 06:33:22

### How to convert Date to String in Java

Method 1: Using DateFormat.format() method

```java
// Java program to convert Date to String
import java.util.Calendar;
import java.util.Date;
import java.text.DateFormat;
import java.text.SimpleDateFormat;

class GFG {

	// Function to convert date to string
	public static String
	convertDateToString(String date)
	{
		// Converts the string
		// format to date object
		DateFormat df = new SimpleDateFormat(date);

		// Get the date using calendar object
		Date today = Calendar.getInstance()
						.getTime();

		// Convert the date into a
		// string using format() method
		String dateToString = df.format(today);

		// Return the result
		return (dateToString);
	}

	// Driver Code
	public static void main(String args[])
	{

		// Given Date
		String date = "07-27-2020";

		// Convert and print the result
		System.out.print(
			convertDateToString(date));
	}
}
```


