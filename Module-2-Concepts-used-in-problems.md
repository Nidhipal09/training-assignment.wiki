**Concepts used in solving problems of module-2.**

# JavaBean class
A JavaBean is just a standard. It is a regular Java class, except it follows certain conventions:

1. All properties are private (use getters/setters).
2. A public no-argument constructor.
3. Implements Serializable.

# Serializable interface
The serializability of a class is enabled by the class implementing the java.io.Serializable interface. Classes that do not implement this interface will not have any of their state serialized or deserialized. The serialization interface has no methods or fields and serves only to identify the semantics of being serializable.

Serializable objects can be written to streams, and hence files, object databases, or anything.

### "Serialization"- 
A process that converts an instance into a stream of bytes. Those bytes can be stored in files, sent over a network connection, etc., and have enough information to allow a JVM (at least, one that knows about the object's type) to reconstruct the object later possibly in a different instance of the application, or even on a whole other machine!
Serialization is a mechanism for converting the state of an object into a byte stream. Deserialization is the reverse process where the byte stream is used to recreate the actual Java object in memory. This mechanism is used to persist the object. _**The byte stream created is platform-independent. **_So, the object serialized on one platform can be deserialized on a different platform. To make a Java object serializable we implement the java.io.Serializable interface.
![](https://media.geeksforgeeks.org/wp-content/cdn-uploads/gq/2016/01/serialize-deserialize-java.png)

# Java file handling
In Java, a File is an abstract data type. A named location used to store related information is known as a File. There are several File Operations like creating a new File, getting information about a File, writing into a File, reading from a File and deleting a File.

### Stream- 
A series of data is referred to as a stream. In Java, Stream is classified into two types, i.e., Byte Stream and Character Stream.

**Byte Stream**- Byte Stream is mainly involved with byte data. A file-handling process with a byte stream is a process in which an input is provided and executed with the byte data.  
**Character Stream**- Character Stream is mainly involved with character data. A file-handling process with a character stream is a process in which an input is provided and executed with the character data.



