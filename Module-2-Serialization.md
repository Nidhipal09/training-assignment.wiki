# Serializable interface
**Serializability of a class is enabled by the class implementing the java.io.Serializable interface.** Classes that do not implement this interface will not have any of their state serialized or deserialized. **The serialization interface has no methods or fields and serves only to identify the semantics of being serializable.**

Serializable objects can be written to streams, and hence files, object databases, anything really.

### "Serialization"- 
A process that **converts an instance into a stream of bytes**. **Those bytes can be stored in files, sent over a network connection, etc.**, and have enough information to allow a JVM (at least, one that knows about the object's type) to reconstruct the object later possibly in a different instance of the application, or even on a whole other machine!
Serialization is a mechanism for converting the state of an object into a byte stream. Deserialization is the reverse process where the byte stream is used to recreate the actual Java object in memory. This mechanism is used to persist the object.
**The byte stream created is platform-independent. ** So, the object serialized on one platform can be deserialized on a different platform. To make a Java object serializable we implement the java.io.Serializable interface.
![](https://media.geeksforgeeks.org/wp-content/cdn-uploads/gq/2016/01/serialize-deserialize-java.png)

## ObjectOutputStream
It extends the OutputStream abstract class.

### Working of ObjectOutputStream
Basically, the ObjectOutputStream encodes Java objects using the class name and object values. And, hence generates corresponding streams. This process is known as serialization.

### Create an ObjectOutputStream
In order to create an object output stream, we must import the java.io.ObjectOutputStream package first. Once we import the package, here is how we can create an output stream.

```java
// Creates a FileOutputStream where objects from ObjectOutputStream are written
FileOutputStream fileStream = new FileOutputStream(String file);

// Creates the ObjectOutputStream
ObjectOutputStream objStream = new ObjectOutputStream(fileStream);
```

### Methods of ObjectOutputStream
The ObjectOutputStream class provides implementations for different methods present in the OutputStream class.

* write() Method
* write() - writes a byte of data to the output stream
* writeBoolean() - writes data in the boolean form
* writeChar() - writes data in character form
* writeInt() - writes data in integer form
* writeObject() - writes the object to the output stream

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;

class Main {
    public static void main(String[] args) {

        int data1 = 5;
        String data2 = "hello";

        try {

            FileOutputStream file = new FileOutputStream("file.txt");

            // Creates an ObjectOutputStream
            ObjectOutputStream output = new ObjectOutputStream(file);

            // writes objects to output stream
            output.writeInt(data1);
            output.writeObject(data2);

            // Reads data using the ObjectInputStream
            FileInputStream fileStream = new FileInputStream("file.txt");
            ObjectInputStream objStream = new ObjectInputStream(fileStream);

            System.out.println("Integer data :" + objStream.readInt());
            System.out.println("String data: " + objStream.readObject());

            output.close();
            objStream.close();
        }

        catch (Exception e) {
            e.getStackTrace();
        }
    }
}
```

Output   
Integer data: 5
String data: hello


## ObjectInputStream
It extends the InputStream abstract class.

### Working of ObjectInputStream
The ObjectInputStream is mainly **used to read data written by the ObjectOutputStream**.

Basically, the ObjectOutputStream **converts Java objects into corresponding streams**. This is known as serialization. Those converted streams can be stored in files or transferred through networks.

### Create an ObjectInputStream
In order to create an object input stream, we must import the java.io.ObjectInputStream package first. Once we import the package, here is how we can create an input stream.

```java
// Creates a file input stream linked with the specified file
FileInputStream fileStream = new FileInputStream(String file);

// Creates an object input stream using the file input stream
ObjectInputStream objStream = new ObjectInputStream(fileStream);
```

### Methods of ObjectInputStream
The ObjectInputStream class provides implementations of different methods present in the InputStream class.

* read() Method
* read() - reads a byte of data from the input stream
* readBoolean() - reads data in the boolean form
* readChar() - reads data in character form
* readInt() - reads data in integer form
* readObject() - reads the object from the input stream

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;

class Main {
    public static void main(String[] args) {

        int data1 = 5;
        String data2 = "hello";

        try {
            FileOutputStream file = new FileOutputStream("file.txt");
            ObjectOutputStream output = new ObjectOutputStream(file);

            // Writing to the file using ObjectOutputStream
            output.writeInt(data1);
            output.writeObject(data2);

            FileInputStream fileStream = new FileInputStream("file.txt");
            // Creating an object input stream
            ObjectInputStream objStream = new ObjectInputStream(fileStream);

            //Using the readInt() method
            System.out.println("Integer data :" + objStream.readInt());

            // Using the readObject() method
            System.out.println("String data: " + objStream.readObject());

            output.close();
            objStream.close();
        }
        catch (Exception e) {
            e.getStackTrace();
        }
    }
}
```

Output    
Integer data: 5
String data: hello

## writeObject and readObject

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.io.Serializable;

class Dog implements Serializable {

    String name;
    String breed;

    public Dog(String name, String breed) {
        this.name = name;
        this.breed = breed;
    }
}

class Main {
    public static void main(String[] args) {

        // Creates an object of the Dog class
        Dog dog = new Dog("Tyson", "Labrador");

        try {
            FileOutputStream file = new FileOutputStream("file.txt");

            // Creates an ObjectOutputStream
            ObjectOutputStream output = new ObjectOutputStream(file);

            // Writes objects to the output stream
            output.writeObject(dog);

            FileInputStream fileStream = new FileInputStream("file.txt");

            // Creates an ObjectInputStream
            ObjectInputStream input = new ObjectInputStream(fileStream);

            // Reads the objects
            Dog newDog = (Dog) input.readObject();

            System.out.println("Dog Name: " + newDog.name);
            System.out.println("Dog Breed: " + newDog.breed);

            output.close();
            input.close();
        }

        catch (Exception e) {
            e.getStackTrace();
        }
    }
}
```

Output:     
Dog Name: Tyson
Dog Breed: Labrador

