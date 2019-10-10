# Object-oriented programming

Object-oriented programming is a paradigm which focuses on modelling software in the form of objects which are conceptually similar to real world objects. For example a dog, a house, a bicycle or a car could be considered objects.

## Objects

Real-world objects share two characteristics: They all have state and behavior. Dogs have state (name, color, breed, hungry) and behavior (barking, fetching, wagging tail). Bicycles also have state (current gear, current pedal cadence, current speed) and behavior (changing gear, changing pedal cadence, applying brakes). In programming the state of an object is expressed through fields and the behaviour is expressed through methods.

## Classes

A class is the blueprint from which individual objects are created. For example, a bicycle is an instance of the class of objects known as bicycles. 


# Packages
A package is a namespace that organizes a set of related classes. Conceptually you can think of packages as being similar to different folders which are used to categorize files.

# Entry point of a program

In Java, every application begins with a class which name must match the
filename and a main function. The main function is the entry point of the
application. The following program prints out a "Hello World" message:

```java
public class MyClass {
  public static void main(String[] args) {
    System.out.println("Hello World");
  }
}
```

Source: 
- https://www.w3schools.com/java/java_getstarted.asp
- https://docs.oracle.com/javase/tutorial/java/concepts/index.html
