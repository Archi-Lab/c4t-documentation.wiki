# Variables in Java

A variable is a name which is associated with a value that can be changed. For
example when I write int i=10; here variable name is i which is associated with
value 10, int is a data type that represents that this variable can hold integer
values.

## Declare Variables

To declare a variable follow this syntax:

```java
data_type variable_name = value;
```

Here value is optional because in java, you can declare the variable first and
then later assign the value to it. Here num is a variable and int is a data type:

```java
int num; 
```

Similarly we can assign the values to the variables while declaring
them, like this:

```java
char ch = 'A'; int number = 100; 
```

or we can do it like this:

```java
char ch; int number; ... ch = 'A'; number = 100; 
```

## Variables naming convention in Java

1. Variables naming cannot contain white spaces, for example: int num ber = 100;
   is invalid because the variable name has space in it.
2. Variable name can begin with special characters such as \$ and \_ but should be avoided
3. As per the java coding standards the variable name should begin with a lower
   case letter, for example int number; For lengthy variables names that has
   more than one words do it like this: int smallNumber; int bigNumber; (start
   the second word with capital letter).
4. Variable names are case sensitive in Java.

## Types of variables
The Java programming language defines the following kinds of variables:

- Instance Variables (Non-Static Fields): Used to store states of objects.

- Class Variables (Static Fields): A class variable is any field declared with the static modifier. this tells the compiler that there is exactly one copy of this variable in existence.

- Local Variables: Similar to how an object stores its state in fields, a method will often store its temporary state in local variables. As such, local variables are only visible to the methods in which they are declared. they are not accessible from the rest of the class.

- Parameters: Variables which are given to methods as an input.

## Data types

Data types define the values that a variable can take, for example if a variable has int data type, it can only take integer values. In java we have two categories of data type: 

- Primitive data types: single values <br>(int, char, float etc.)
- Non-primitive data types: multiple values built out of primitive data types <br>(Arrays, Strings)

Java is a statically typed language. A language is statically typed, if the data type of a variable is known at compile time. This means that you must specify the type of the variable (Declare the variable) before you can use it.

### Primitive data types
In Java, we have eight primitive data types: boolean, char, byte, short, int, long, float and double. Java developers included these data types to maintain the portability of java as the size of these primitive data types do not change from one operating system to another:

- byte, short, int and long data types are used for storing whole numbers.

- float and double are used for fractional numbers.

- char is used for storing characters(letters).

- boolean data type is used for variables that holds either true or false.

#### Size in bytes and range
Although some data types hold the same type of value they can differ in their range:

| Type    | Size in bytes | Range                                                                        |
|---------|---------------|------------------------------------------------------------------------------|
| byte    | 1             | -128 to 127                                                                  |
| short   | 2             | -32,768 to 32,767                                                            |
| int     | 4             | -2,147,483,648 to 2,147,483, 647                                             |
| long    | 8             | -9,223,372,036,854,775,808 to   9,223,372,036,854,775,807                    |
| float   | 4             | approximately ±3.40282347E+38F   (6-7 significant decimal digits)            |
| double  | 8             | approximately ±1.79769313486231570E+308   (15-16 significant decimal digits) |
| char    | 2             | 0 to 65,536                                                                  |
| boolean | *             | true or false                                                                |

### Literals

A literal is a fixed value that we assign to a variable in a Program. Here value 10 is a Integer literal:

```java
int num=10;
```

#### Integer Literal
Integer literals are assigned to the variables of data type byte, short, int and long.

```java
byte b = 100;
short s = 200;
int num = 13313131;
long l = 928389283L;
```

#### Float Literals
Used for data type float and double. Note: Always suffix float value with the “f” else compiler will consider it as double.

```java
double num1 = 22.4;
float num2 = 22.4f;
```

#### Char and String Literal
Used for char and String type.

```java
char ch = 'Z';
String str = "BeginnersBook";
```

Source: 
- https://beginnersbook.com/2017/08/variables-in-java/ 
- https://beginnersbook.com/2017/08/data-types-in-java/
- https://docs.oracle.com/javase/tutorial/java/nutsandbolts/variables.html
- http://cs-fundamentals.com/java-programming/java-primitive-data-types.php
