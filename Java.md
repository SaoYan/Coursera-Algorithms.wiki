Basic notes on Java programming  
This note is for my own use. It is not meant to provide a comprehensive introduction.

* [2018.4.12](#20180412)
    * [Arrays](#arrays)
    * [Static or not?](#static)
        * [Java static variable](#static_var)
        * [Java static method](#static_method)
    * []
* [Part II The proposed CNN model](#Part2)
    * [2.1 The method in the reference paper](#2.1)
    * [2.2 My model](#2.2)
        * [2.2.1 Generate background image](#2.2.1)
        * [2.2.2 CNN for background subtraction](#2.2.2)
* [Part III Experiment details](#Part3)
    * [3.1 Dataset](#3.1)
    * [3.2 Training](#3.2)
    * [3.3 Challenges](#3.3)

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
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Java_figure_1.JPG)

<h3 id="static_method">Java static method</h3>

properties of static methods:  
* Static methods belong to the class rather than object of a class.  
* Static methods can be invoked without the need for creating an instance of a class.  
* Static methods can access static data member and can change the value of it.  

Restrictions of static methods:
* Static methods can not use non-static data member or call non-static methods directly.
* *this* and *super* cannot be used in static context.

Generally speaking, you can ask yourself **"Does it make sense to call this method, even if no objects has been constructed yet?"** If so, it should definitely be static.
