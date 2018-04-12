Basic notes on Java programming  
This note is for my own use. It is not meant to provide a comprehensive introduction.

# 2018.4.12

## Arrays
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
