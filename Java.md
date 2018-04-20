Basic notes on Java programming  
This note is for my own use. It is not meant to provide a comprehensive introduction.

* [2018.4.12](#20180412)
  * [Arrays](#arrays)
  * [Static or not?](#static)
    * [Java static variable](#static_var)
    * [Java static method](#static_method)
  * [Designing and Implementing abstract data types](#adt)
    * [Scope](#scope)
    * [Equality](#equality)
    * [Exceptions and Errors](#error)
    * [Assertions](#assert)
* [2018.4.13](#20180413)
  * [Subclass v.s. Subtype](#sub)
  * [Class](#class)
  * [Abstract Class](#abclass)
  * [Interface](#interface)
    * [Declare an Interface](#declare_interface)
    * [Implementing an Interface](#implement_interface)
    * [Implementing Multiple Interfaces](#implement_multiple_interface)
    * [Default Method in Interface](#interface_default_method)
    * [Static Method in Interface](#interface_static_method)
    * [Interface inheritance](#interface_inheritance)
* [2018.4.14](#20180414)
  * [Encapsulation](#encapsulation)
  * [Inheritance](#inheritance)
  * [Polymorphism](#polymorphism)

<h1 id="20180412">2018.4.12</h1>

<h2 id="arrays">Arrays</h2>

* Long form code  
```
N = 100;
double[] a; // declaration
a = new double[N]; // creation
for (int i = 0; i < N; i++)
  a[i] = 0.0; //initialization
```
* Short form code  
Combine declaration and creation within one line of code.  
Take advantage of Java's default array initialization: zero for numeric types and false for type boolean.  
```
N = 100;
doubld[] a = new double[N];
```
* Initializing declaration
Declare an array and mutually initialize it.
```
int[] a = {0, 1, 2, 3, 4, 5, 6, 7, 8, 9};
```
* Aliasing  
If we assign one array name to another, then both refer to the same array. Change the value of one will influence another.
```
int[] a = new int[100];
a[0] = 50;
int[] b = a;
b[0] = 25; // a[0] is also 25
```

<h2 id="static">Static or not?</h2>

<h3 id="static_var">Java static variable</h3>

* The static variable can be used to refer the common property of all objects (that is not unique for each object).
* The static variable gets memory only once in class area at the time of class loading.
* advantage: memory efficient!
Class definition without static variable
```
public class Student
{
  private int ID;
  private String Name;
  private String College = "SFU";
}
```
New memory is required each time we instantiate a *Student* object. Since *College* is common property for all objects, making it static will save lots of memory.
```
public class Student
{
  private int ID;
  private String Name;
  private static String College = "SFU";

  public Student(int id, String name)
  {
    ID = id;
    Name = name;
  }

  public void display()
  {
    System.out.printf("%s student info: ID: %d Name: %s", College, ID, Name);
  }
}
```
In this case with static variable, the memory look like:  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Java_figure_1.jpg)

<h3 id="static_method">Java static method</h3>

properties of static methods:  
* Static methods belong to the class rather than object of a class.  
* Static methods can be invoked without the need for creating an instance of a class.  
* Static methods can access static data member and can change the value of it.  

Restrictions of static methods:
* Static methods can not use non-static data member or call non-static methods directly.
* *this* and *super* cannot be used in static context.

Generally speaking, you can ask yourself **"Does it make sense to call this method, even if no objects has been constructed yet?"** If so, it should definitely be static.

<h2 id="adt">Designing and Implementing abstract data types</h2>

ADTs can be implemented with a Java class consisting the following contents.
1. Instance variables
  * ***static*** or not?
  * visibility modifier: ***public*** or ***private***?
  * whether to be changed once initialized： ***final*** or not?
  * default initial value (if not initialized in the constructor): 0 for primitive numeric types, false for boolean, and null
2. Constructors
  * always share the same name as the class
  * can be overloaded
  * no return value
3. Instance methods
  * ***static*** or not?
  * ***public*** or ***private***  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Java_figure_2.jpg)  

<h3 id="scope">Scope</h3>

Instance methods use three kinds of variables.
* parameter variables: specified in the method signature and initialized with client values when the method is called; **Scope: the entire method**
* local variables: declared and initialized within the method body; **Scope: following statements in the block where they are defined**
* instance variables: whenever there is an ambiguity, you can use the *this* prefix to identify instance variables; **Scope: the entire class**  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Java_figure_3.jpg)  

<h3 id="equality">Equality</h3>

Every Java type inherits the method *equals()* from *Object*. When we define our own data types we need to override *equals()*. There are some convention about *equals()* method in Java.    
1. *equals()* must be an equivalence relation:
  * Reflexive: x.equals(x) is true.
  * Symmetric: x.equals(y) is true if and only if y.equals(x) is true.
  * Transitive: if x.equals(y) and y.equals(z) are true, then so is x.equals(z).
2. Consistent: multiple invocations of x.equals(y) consistently return the same value, provided neither object is modified.
3. Not null: x.equals(null) returns false.

<h3 id="error">Exceptions and Errors</h3>

Some commonly seen exceptions and errors:
* ArithmeticException. Thrown when an exceptional arithmetic condition (such as integer division by zero) occurs.
* ArrayIndexOutOfBoundsException. Thrown when an array is accessed with an illegal index.
* NullPointerException. Thrown when null is used where an object is required.
* OutOfMemoryError. Thrown when the Java Virtual Machine cannot allocate an object because it is out of memory.
* StackOverflowError. Thrown when a recursive method recurs too deeply.
You can also create your own exceptions. The simplest kind is a *RuntimeException* that terminates execution of the program and prints an error message.
```
throw new RuntimeException("Error message here.");
```

<h3 id="assert">Assertions</h3>

Assertions are boolean expressions which verify assumptions that we make within code we develop. If the expression is false, the program will terminate and report an error message.  
By default, assertions are disabled. You can enable them from the command line by using the *-enableassertions* flag (*-ea* for short).  
**Assertions are for debugging**: your program should not rely on assertions for normal operation.

> Suppose that you have a computed value that you might use to index into an array. If this value were negative, it would cause an *ArrayIndexOutOfBoundsException* sometime later. But if you write the code  
> `assert index >= 0;`  
> you can pinpoint the place where the error occurred.

<h1 id="20180413">2018.4.13</h1>

<h2 id="sub">Subclass v.s. Subtype</h2>

1. What is "type"?  
When we say that the number 5 is of **type** integer, we are stating the following aspects:
 * 5 belongs to a set of possible values
 * There is a valid set of methods can be performed on the value (such as addition and subtraction).
 * There are a set of properties that are always satisfied
2. What is "subtype"
Subtype is also a type, which has a relation to another type, called *parent type* (or *super type*). The subtype must satisfy the all the features (values, methods and properties) of the parent type.

Consider the following pseudo codes, which define type *List of integers*.
```
class List
{
  data = new Array();

  Integer size()
  {
    return data.length;
  }

  void extend(Integer anInteger)
  {
    data[end+1] = anInteger;
  }
}

```
Then let's define *Set of integers* as a **subclass** of the *List of integers*.
```
class Set, inheriting from: List
{
  void extend(Integer anInteger)
  {
    if (data.notContains(anInteger))
    {
      super.extend(anInteger);
    }
  }
}

```
*Set of integers* is a **subclass** of *List of Integers*, but is not a **subtype**, because the definition of the method *extend()* has been changed (override).

<h2 id="class">Class</h2>

<h2 id="abclass">Abstract Class</h2>

<h2 id="interface">Interface</h2>

Usually, a Java interface cannot contain an implementation of the methods, only the signature (name, parameters and exceptions) of the method. Java interface is a way to achieve **polymorphism**.   

Q: what is the relationship between classes and interfaces?  
A:  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Java_figure_4.jpg)

<h3 id="declare_interface">Declare an Interface</h3>

An interface is declared using the *interface* keyword. Here we declare two interfaces.  
```
public interface Speak_1
{
  public String hello = "Hello";
  public void sayHello();
}

public interface Speak_2
{
  public void sayGoodbye();
}
```
The interface *Speak_1* contains one variable and one method. The variable can be accessed directly from the interface (similar to accessing a static variable in a class).  
```
System.out.println(Speak_1.hello);
```
Note that in most cased **it does not makes sense to place variables in an interface**. Here we just use *Speak_1* as an example.  

<h3 id="implement_interface">Implementing an Interface</h3>

The methods of an interface need to be implemented by some class before you can access it. A class that implements an interface must implement all the methods declared in the interface. The methods must have the exact same signature as declared in the interface.  
```
public class Person_1
  implements Speak_1
{
  public void sayHello()
  {
    System.out.println("Hello");
  }
}
```
Once a Java class implements an Java interface you can use an instance of that class as an instance of that interface.  
```
Speak_1 speak = new Person_1();
speak.sayHello();
```
You cannot create instances of a Java interface by itself. You must always create an instance of some class that implements the interface.

<h3 id="implement_multiple_interface">Implementing Multiple Interfaces</h3>

A Java class can implement multiple Java interfaces. In that case the class must implement all the methods declared in all the interfaces implemented.
```
public class Person
  implements Speak_1, Speak_2
{
  public void sayHello()
  {
    System.out.println("Hello");
  }

  public void sayGoodbye()
  {
    System.out.println("Goodbye");
  }
}
```

<h3 id="interface_default_method">Default Method in Interface</h3>

Q: Is it really true that Java interfaces cannot contain an implementation of the methods?  
A: Not exactly.  

> Suppose an API needs to add a method to one of its interfaces. If the API just adds the method to the desired interface, all classes that implements the interface must implement that new method. That couble be fine if all the classes are located within the API. But if some classes are located in client code of the API, then that code breaks.  
> To alleviate this problem, Java 8 has added the concept of ***interface default methods*** to Java interfaces.  

You mark a method as a default method using the *default* keyword. Classes that implement the interface but contain no implementation for the default methods will then automatically get the default implementation. A class can also override the implementation of default methods.    
Now let's add a default method to *Speak_2*.  
```
public interface Speak_2
{
  public void sayGoodbye();

  default public void sayMorning()
  {
    System.out.println("Good Morning");
  }
}
```

<h3 id="interface_static_method">Static Method in Interface</h3>

Since Java 8, static methods are allowed in interfaces.  
```
public interface Speak_2
{
  public void sayGoodbye();

  public static void sayMorning()
  {
    System.out.println("Good Morning");
  }
}
```
Then we can invoke *sayMorning()* without an interface instance.
```
Speak_2.sayMorning();
```

<h3 id="interface_inheritance">Interface inheritance</h3>

It is possible for a Java interface to inherit from another Java interface, using the *extends* keyword.  
```
public interface SubSpeak_2
  extends Speak_2
{
  public void sayEvening();
}
```
In this case, if a class implements *SubSpeak_2*, that class has to implement all methods defined in both *Speak_2* and *SubSpeak_2*.  
An interface can inherit from multiple super-interfaces (while a class can only inherit from one super-class).
```
public interface SubSpeak
  extends Speak_1, Speak_2
{
  public void sayEvening();
}
```
