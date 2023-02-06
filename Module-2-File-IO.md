Java I/O (Input and Output) is used to process the input and produce the output. Java uses the concept of a stream to make I/O operation fast. The java.io package contains all the classes required for input and output operations.

**We can perform file handling in Java by Java I/O API.**

### Stream
A stream is a sequence of data. In Java, a stream is composed of bytes. It's called a stream because it is like a stream of water that continues to flow.

## OutputStream vs InputStream
## OutputStream
Java application uses an output stream to write data to a destination; it may be a file, an array, peripheral device or socket.
OutputStream class is an abstract class. It is the superclass of all classes representing an output stream of bytes.

### Useful methods of OutputStream

1) public void write(int)throws IOException | is used to write a byte to the current output stream.
2) public void write(byte[])throws IOException | is used to write an array of byte to the current output stream.
3) public void flush()throws IOException | flushes the current output stream.
4) public void close()throws IOException | is used to close the current output stream

![](https://static.javatpoint.com/java/javaio/images/java-outputstream.png)

## InputStream
Java application uses an input stream to read data from a source; it may be a file, an array, peripheral device or socket.
InputStream class is an abstract class. It is the superclass of all classes representing an input stream of bytes.

### Useful methods of InputStream

1) public abstract int read()throws IOException | reads the next byte of data from the input stream. It returns -1 at the end of the file.
2) public int available()throws IOException | returns an estimate of the number of bytes that can be read from the current input stream.
3) public void close()throws IOException | is used to close the current input stream

![](https://static.javatpoint.com/java/javaio/images/java-inputstream.png)


# Classes: 
## FileOutputStream
An output stream is used for writing data to a file.

If you have to write primitive values into a file, use FileOutputStream class. You can write byte-oriented as well as character-oriented data through FileOutputStream class. But, for character-oriented data, it is preferred to use FileWriter than FileOutputStream.

```java
Java FileOutputStream Example 1: write byte
import java.io.FileOutputStream;  
public class FileOutputStreamExample {  
    public static void main(String args[]){    
           try{    
             FileOutputStream fout=new FileOutputStream("D:\\testout.txt");    
             fout.write(65);    
             fout.close();    
             System.out.println("success...");    
            }catch(Exception e){System.out.println(e);}    
      }    
}  
```

Output:   
Success...

testout.txt   
A

```java
Java FileOutputStream example 2: write string
import java.io.FileOutputStream;  
public class FileOutputStreamExample {  
    public static void main(String args[]){    
           try{    
             FileOutputStream fout=new FileOutputStream("D:\\testout.txt");    
             String s="Welcome to javaTpoint.";    
             byte b[]=s.getBytes();//converting string into byte array    
             fout.write(b);    
             fout.close();    
             System.out.println("success...");    
            }catch(Exception e){System.out.println(e);}    
      }    
}  
```

Output:   
Success...

testout.txt   
Welcome to javaTpoint.


## FileInputStream
Java FileInputStream class obtains input bytes from a [file](https://www.javatpoint.com/java-file-class). It is used for reading byte-oriented data (streams of raw bytes) such as image data, audio, video etc. You can also read character-stream data. But, for reading streams of characters, it is recommended to use [FileReader](https://www.javatpoint.com/java-filereader-class) class.

### Java FileInputStream example 1: read single character

```java
import java.io.FileInputStream;  
public class DataStreamExample {  
     public static void main(String args[]){    
          try{    
            FileInputStream fin=new FileInputStream("D:\\testout.txt");    
            int i=fin.read();  
            System.out.print((char)i);    
  
            fin.close();    
          }catch(Exception e){System.out.println(e);}    
         }    
        }  
}
```

Note: Before running the code, a text file named as "testout.txt" is required to be created. In this file, we are having following content:   
Welcome to javatpoint.

Output:   
W

### Java FileInputStream example 2: read all characters

```java
import java.io.FileInputStream;  
public class DataStreamExample {  
     public static void main(String args[]){    
          try{    
            FileInputStream fin=new FileInputStream("D:\\testout.txt");    
            int i=0;    
            while((i=fin.read())!=-1){    
             System.out.print((char)i);    
            }    
            fin.close();    
          }catch(Exception e){System.out.println(e);}    
         }    
        }  
}
}
```

Output:    
Welcome to javaTpoint        

                         
## BufferedOutputStream
Java BufferedOutputStream class is used for buffering an output stream. It internally uses buffer to store data. It adds more efficiency than to write data directly into a stream. So, it makes the performance fast.

```java
import java.io.*;  
public class BufferedOutputStreamExample{    
public static void main(String args[])throws Exception{    
     FileOutputStream fout=new FileOutputStream("D:\\testout.txt");    
     BufferedOutputStream bout=new BufferedOutputStream(fout);    
     String s="Welcome to javaTpoint.";    
     byte b[]=s.getBytes();    
     bout.write(b);    
     bout.flush();    
     bout.close();    
     fout.close();    
     System.out.println("success");    
}    
}  
```

Output:
Success

testout.txt
Welcome to javaTpoint.


## BufferedInputStream
Java BufferedInputStream class is used to read information from stream.

```java
import java.io.*;  
public class BufferedInputStreamExample{    
 public static void main(String args[]){    
  try{    
    FileInputStream fin=new FileInputStream("D:\\testout.txt");    
    BufferedInputStream bin=new BufferedInputStream(fin);    
    int i;    
    while((i=bin.read())!=-1){    
     System.out.print((char)i);    
    }    
    bin.close();    
    fin.close();    
  }catch(Exception e){System.out.println(e);}    
 }    
}  
```

Here, we are assuming that you have following data in "testout.txt" file:    
javaTpoint

Output:    
javaTpoint


## Java FileWriter Class
Java FileWriter class is used to write character-oriented data to a [file](https://www.javatpoint.com/java-file-class). It is character-oriented class which is used for file handling in [java](https://www.javatpoint.com/java-tutorial).

```java 
import java.io.FileWriter;  
public class FileWriterExample {  
    public static void main(String args[]){    
         try{    
           FileWriter fw=new FileWriter("D:\\testout.txt");    
           fw.write("Welcome to javaTpoint.");    
           fw.close();    
          }catch(Exception e){System.out.println(e);}    
          System.out.println("Success...");    
     }    
}  
```

Output:    
Success...

testout.txt:     
Welcome to javaTpoint.

## Java FileReader Class
Java FileReader class is used to read data from the file. It returns data in byte format like [FileInputStream](https://www.javatpoint.com/java-fileinputstream-class) class.

```java
import java.io.FileReader;  
public class FileReaderExample {  
    public static void main(String args[])throws Exception{    
          FileReader fr=new FileReader("D:\\testout.txt");    
          int i;    
          while((i=fr.read())!=-1)    
          System.out.print((char)i);    
          fr.close();    
    }    
}   
```
 
Here, we are assuming that you have following data in "testout.txt" file:   
Welcome to javaTpoint.

Output:    
Welcome to javaTpoint.

## Java BufferedWriter Class
Java BufferedWriter class is used to provide buffering for Writer instances. It makes the performance fast.

```java
import java.io.*;  
public class BufferedWriterExample {  
public static void main(String[] args) throws Exception {     
    FileWriter writer = new FileWriter("D:\\testout.txt");  
    BufferedWriter buffer = new BufferedWriter(writer);  
    buffer.write("Welcome to javaTpoint.");  
    buffer.close();  
    System.out.println("Success");  
    }  
}  
```

Output:   
success

testout.txt:   
Welcome to javaTpoint.

## Java BufferedReader Class
Java BufferedReader class is used to read the text from a character-based input stream. It can be used to read data line by line by readLine() method. 

```java  
import java.io.*;  
public class BufferedReaderExample {  
    public static void main(String args[])throws Exception{    
          FileReader fr=new FileReader("D:\\testout.txt");    
          BufferedReader br=new BufferedReader(fr);    
  
          int i;    
          while((i=br.read())!=-1){  
          System.out.print((char)i);  
          }  
          br.close();    
          fr.close();    
    }    
}    
```

testout.txt    
Welcome to javaTpoint.

Output:    
Welcome to javaTpoint.
