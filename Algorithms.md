* [Week 1](#week_1)
  * [1.1 Union Find](#1_1)
    * [1.1.1 Algorithm 1 - Quick Find](#1_1_1)
    * [1.1.2 Algorithm 2 - Quick Union](#1_1_2)
    * [1.1.3 Improvement 1 - Weighted Quick Union](#1_1_3)
    * [1.1.4 Improvement 2 - Path Compression](#1_1_4)
    * [1.1.5 Union Find - Summary](#1_1_5)
    * [1.1.6 Union Find - Application: Percolation](#1_1_6)
  * [1.2 Analysis of Algorithms](#1_2)
    * [1.2.1 Mathematical models for running time](#1_2_1)
    * [1.2.2 Order-of-growth Classifications](#1_2_2)
    * [1.2.3 Theory of Algorithms](#1_2_3)
    * [1.2.4 Memory](#1_2_4)
    * [1.2.5 Summary - Analysis of Algorithms](#1_2_5)
* [Week 2](#week_2)
  * [2.1 Stacks and Queues](#2_1)
    * [2.1.1 Stacks](#2_1_1)
    * [2.1.2 Resizing Arrays](#2_1_2)
    * [2.1.3 Queues](#2_1_3)
    * [2.1.4 Java generics (泛型)](#2_1_4)
    * [2.1.5 Iteration](#2_1_5)
  * [2.2 Elementary Sorts](#2_2)
    * [2.2.1 Introduction](#2_2_1)
    * [2.2.2 Selection Sort](#2_2_2)
    * [2.2.3 Insertion Sort](#2_2_3)
    * [2.2.4 Shellsort](#2_2_4)
    * [2.2.5 Shuffling](#2_2_5)
    * [2.2.6 Convex Hull](#2_2_6)
* [Week 3](#week_3)
  * [3.1 Mergesort](#3_1)
  * [3.2 Quicksort](#3_2)

<h1 id="week_1">Week 1</h1>

<h2 id="1_1">1.1 Union-Find</h2>

Model the problem  

***Dynamic connectivity:*** Given a set of N objects.  
* Union command: connect two objects.  
* Find/connected query: is there a path connecting the two objects?

***Connections***.  
We assume "is connected to" is an equivalence relation:  
* Reflexive: *p* is connected to *p*.  
* Symmetric: if *p* is connected to *q*, then *q* is connected to *p*.  
* Transitive: if *p* is connected to *q* and *q* is connected to *r*,
then *p* is connected to *r*.  

***Connected components***  
Maximal set of objects that are mutually connected.

***Implementing the operations***  
* Union command: Replace components containing two objects
with their union.  
* Connected query: Check if two objects are in the same component.

<h3 id="1_1_1">1.1.1 Algorithm 1 - Quick Find</h3>

1. Data structure
Integer array id[] of length N; p and q are connected if and only if they have the same id.  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_1.png)
* Union command: To merge components containing p and q, change all entries whose id equals id[p] to id[q].  
* Connected query: Check if p and q have the same id.  

2. Implementation  
[Get access to complete code.](https://github.com/SaoYan/Coursera-Algorithms/tree/master/Week_1/QuickFind)
```
public boolean isConnected(int p, int q) {
  return id[q] == id[p];
}

public void union(int p, int q) {
  int pid = id[p];
  int qid = id[q];
  for (int i =0; i < id.length; i++) {
    if (id[i] == pid)
      id[i] = qid;
  }
}
```

3. Time complexity  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_2.png)

<h3 id="1_1_2">1.1.2 Algorithm 2 - Quick Union</h3>

1. Data structure
Integer array id[] of length N; id[i] is parent of i.  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_3.png)
* Union command: To merge components containing p and q, set the id of p's root to the id of q's root.  
* Connected query: Check if p and q have the same root.  

2. Implementation  
[Get access to complete code.](https://github.com/SaoYan/Coursera-Algorithms/tree/master/Week_1/QuickUnion)
```
private int findRoot(int p) {
  while (p != id[p])
    p = id[p];
  return p;
}

public boolean isConnected(int p, int q) {
  return findRoot(q) == findRoot(p);
}

public void union(int p, int q) {
  int rootp = findRoot(p);
  int rootq = findRoot(q);
  id[rootp] = rootq;
}
```

3. Time complexity  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_4.png)

<h3 id="1_1_3">1.1.3 Improvement 1 - Weighted Quick Union</h3>

1. The model  
* Goal: avoiding tall trees
* Keep track of size of each tree (number of objects).
* Always link root of smaller tree to root of larger tree.
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_5.png)  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_6.png)

2. Implementation  
[Get access to complete code.](https://github.com/SaoYan/Coursera-Algorithms/tree/master/Week_1/WeightedQuickUnion)
Function *isConnected*: unchanged  
Function *union*: changed
```
public void union(int p, int q) {
  int rootp = findRoot(p);
  int rootq = findRoot(q);
  if (size[rootp] < size[rootq]) {
    id[rootp] = id[rootq];
    size[rootq] += size[rootp];
  }
  else {
    id[rootq] = id[rootp];
    size[rootp] += size[rootq];
  }
}
```

3. Analysis  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_7.png)  
**Proof**  
The depth of *x* increases by 1 whenever tree *T1* containing *x* is merged into another tree *T2*.  
* The size of the tree containing *x* at least doubles since | *T2* | ≥ | *T1* |.  
* Size of tree containing x can double at most *log2 N* times.  
Thus the depth of *x* increases for at most *log2 N* times.  
Based on the above proposition, the time complexity of weighted quick union is as follows.
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_8.png)

<h3 id="1_1_4">1.1.4 Improvement 2 - Path Compression</h3>

1. The model  
Just after computing the root of p, set the id of each examined node to point to that root.  
Look at this simple demo:  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_9.png)  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_10.png)  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_11.png)  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_12.png)  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_13.png)  

2. Implementation  
[Get access to complete code.](https://github.com/SaoYan/Coursera-Algorithms/tree/master/Week_1/WeightedQuickUnionPC)
Modify the function *findRoot*.  
* "Full" Path Compression (just like the above demo): add second loop to *root()* to set the *id[]* of each examined node to the root.  
* "Half" Path Compression: Make every other node in path point to its grandparent (thereby halving path length).  
```
// "Half" Path Compression
private int findRoot(int p) {
  while (p != id[p]) {
    id[p] = id[id[p]];
    p = id[p];
  }
  return p;
}
```

3. Analysis  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_14.png)

<h3 id="1_1_5">1.1.5 Union Find - Summary</h3>

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_15.png)

<h3 id="1_1_6">1.1.6 Union Find - Application: Percolation</h3>

This is the first programming assignments for week 1.  

Refer to the slides or see [this webpage](http://coursera.cs.princeton.edu/algs4/assignments/percolation.html).  


<h2 id="1_2">1.2 Analysis of Algorithms</h2>

<h3 id="1_2_1">1.2.1 Mathematical models for running time</h3>

1. Total running time: sum of (cost × frequency) for all operations.  
* Need to analyze program to **determine set of operations**.
* **Cost** depends on machine, compiler.
* **Frequency** depends on algorithm, input data

2. Cost  
Cost of basic operations  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_16.png)  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_17.png)  

3. Frequency  

* 1st Example: 1-SUM
```
int count = 0;
for (int i = 0; i < N; i++)
  if (a[i] == 0)
    count++;
```
Given input size N    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_18.png)  

* 2nd Example: 2-SUM
```
int count = 0;
for (int i = 0; i < N; i++)
  for (int j = i+1; j < N; j++)
    if (a[i] + a[j] == 0)
      count++;
```
Given input size N    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_19.png)  

4. Simplifications  

* Cost model: Use some basic operation as a proxy for running time.  
For the 2-SUM example we use *array access* as cost model.    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_20.png)   

* Tilde notation  
  * Estimate running time (or memory) as a function of input size N.  
  * Ignore lower order terms.  
For the 2-SUM example:  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_21.png)  

**Supplementary - Some discrete sum that are often used**  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_22.png)  

<h3 id="1_2_2">1.2.2 Order-of-growth Classifications</h3>

1. Common order-of-growth classifications  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_23.png)

2. Practical implications of order-of-growth  
**Note: nowadays, we need linear or linearithmic algorithms in practical.**  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_24.png)  

3. Case Study: Binary search  

Goal. Given a sorted array and a key, find index of the key in the array?  
Binary search. Compare key against middle entry.
* Too small, go left.
* Too big, go right.
* Equal, found.  
```
public static int binarySearch(int[] a, int key) {
  int lo = 0, hi = a.length-1;
  while (lo <= hi) {
    int mid = lo + (hi - lo) / 2;
    if (key < a[mid])
      hi = mid - 1;
    else if (key > a[mid])
      lo = mid + 1;
    else
      return mid;
  }
  return -1;
}
```
Mathematical Analysis  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_25.png)

<h3 id="1_2_3">1.2.3 Theory of Algorithms</h3>

1. Types of analyses  
* Best case.
  * Lower bound on cost.
  * Determined by “easiest” input.
  * Provides a goal for all inputs.
* Worst case.
  * Upper bound on cost.
  * Determined by “most difficult” input.
  * Provides a guarantee for all inputs.
* Average case.
  * Expected cost for random input.
  * Need a model for “random” input.
  * Provides a way to predict performance.  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_26.png)

2. Why studying theory of algorithms?
* Goals
  * Establish “difficulty” of a problem.
  * Develop “optimal” algorithms.
* Approach
  * Suppress details in analysis: analyze “to within a constant factor”.
  * Eliminate variability in input model by focusing on the worst case.
* Optimal algorithm.
  * Performance guarantee (to within a constant factor) for any input.
  * No algorithm can provide a better performance guarantee.

3. Commonly-used notations in the theory of algorithms  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_27.png)

**Explanation 1**  
* If an algorithm is of O(g(n)), it means that the running time of the algorithm as n gets larger is **at most** proportional to g(n).
* If an algorithm is of Omega(g(n)), it means that the running time of the algorithm as n gets larger is **at least** proportional to g(n).

**Explanation 2**  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_28.png)

<h3 id="1_2_4">1.2.4 Memory</h3>

1. Typical memory usage for primitive types and arrays  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_29.png)

2. Typical memory usage for objects in Java
* Object overhead: 16 bytes
* Reference: 8 bytes
* Padding: Each object uses a multiple of 8 bytes

**Example 1**  
A Date object uses 32 bytes of memory.  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_30.png)

**Example 2**  
A virgin String of length N uses ~ 2N bytes of memory.  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_31.png)

<h3 id="1_2_5">1.2.5 Summary - Analysis of Algorithms</h3>  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_1_32.png)  

<h1 id="week_2">Week 2</h1>

<h2 id="2_1">2.1 Stacks and Queues</h2>  

* Stacks and queues  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_1.png)  
*Stack:* last in first out (LIFO)
*Queue:* first in first out (FIFO)
* Modular programming  
Key idea: separate interface and implementation  
*Client:* client has many implementation from which to choose; client can't know details of implementation  
*Implementation:* many clients can re-use the same implementation; implementation can't know details of client needs  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_2.png)  

<h3 id="2_1_1">2.1.1 Stacks</h3>

**Warmup - Simple demo: a stack of strings**  
1. API  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_3.png)  

2. Test client  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_4.png)

3. Linked-list implementation  
* push  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_5.png)  
* pop  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_6.png)  
* Analysis
  * Running time: Every operation takes constant time in the worst case.
  * Memory: A stack with N items uses ~ 40 N bytes. (This doesn't include the memory of strings themselves, which are owned by the clients.)  
  ![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_7.png)  

4. Array implementation  
Use array s[] to store N items on stack.  
* push(): add new item at s[N].  
* pop(): remove item from s[N-1].    
**Concerns (to be improved)**   
* Underflow: throw exception if the client pops from an empty stack.  
* Overflow: what if N exceeds capacity? (modification: [*resizing array*](#2_1_2))
* Null items: allow null items to be inserted
* Loitering: still holding a reference to an object when it is no longer needed (we need to modify this for efficient use of memory)  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_8.png)

<h3 id="2_1_2">2.1.2 Resizing Arrays</h3>  

Problem: Requiring client to provide capacity does not implement API!  
Question: How to grow and shrink the array?

1. Primitive solution  
* push(): increase the size of array by 1  
* pop(): decrease the size of array by 1  
**Too expensive!**  
* Need to copy all items to a new array
* Inserting first N items takes quadratic time.  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_9.png)  

2. Modification: ensure that array resizing happens **infrequently**  
* How to grow array: If array is full, double the size of array.  
* How to shrink array: If array is **one-quarter full**, halve the size of array.  
Q: Why not halve the size of array when it is one-half full?  
A: Too expensive in worst case. Consider push-pop-push-pop-... sequence when array is full, in which case each operation takes time proportional to N.
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_10.png)  

3. Performance analysis  
Here we use [amortized analysis](https://en.wikipedia.org/wiki/Amortized_analysis): Average running time per operation over a worst-case sequence of operations.  
**Proposition**: Starting from an empty stack, any sequence of M push and
pop operations takes time proportional to M. (and so the amortized cost would be constant time)  
A simple example: the cost of inserting first N items is  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_11.png)  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_12.png)  

4. Which implementation to choose: resizing array vs. linked list  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_13.png)    
Case study: Let's say in an Internet switch where packets are coming through at a great rate, you wouldn't want to be in a situation where you're missing some data because something got slow all of a sudden. Therefore, resizing array wouldn't be suitable in this situation.  
* If the client wants to be sure that every operation's going to be fast, then linked list is the choice.  
* If the client cares about the total amount of time, then the resizing array always has much less total cost, because individual operations are fast.  

<h3 id="2_1_3">2.1.3 Queues</h3>

1. Linked-list implementation  

* enqueue  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_14.png)

* dequeue  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_15.png)  

注意和stacks的实现区别：  
stacks：从linked-list的first进入，也从first出  
queue：从linked-list的last进入，从first出  
所以dequeue和pop的实现是一样的  

2. Array implementation  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_16.png)

**This would be the programming exercise for this week!**

<h3 id="2_1_4">2.1.4 Java generics (泛型机制)</h3>  

We implemented: StackOfStrings.  
We also want: StackOfURLs, StackOfInts, StackOfVans, ...  

We don't have to implement a separate stack class for each type! Use Java generics!  
* Avoid casting in client.  
* Discover type mismatch errors at compile-time instead of run-time.  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_17.png)  

1. Generic stack: linked-list implementation  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_18.png)  

2. Generic stack: array implementation - non-trivial!  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_19.png)   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_20.png)  

Doing that ugly cast is not the optimal solution to this technical problem, but solving this problem is beyond this course.

3. Autoboxing  

In terms of primitive types, use their **wrapper** object types!  
Autoboxing. Automatic cast between a primitive type and its wrapper.  

e.g. instead of
```
Stack<int> stack = Stack<int>()
```
do
```
Stack<Integer> stack = Stack<Integer>()
```

<h3 id="2_1_5">2.1.5 Iteration</h3>

Q: How to support iteration over out own data structure?  
A: Make stack implement the *java.lang.Iterable* interface.  

Q: What is *Iterable*?  
A: Has a method that returns an *Iterator*.  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_21.png)

Q: What is an *Iterator*?  
A: Has methods *hasNext()* and *next()*.  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_22.png)

Q: Why bother implementing all these?  
A: Java supports elegant client code.  

After implementing these, the client can write the following "foreach" statement:
```
for (String s : stack) /*which means: for each s in stack*/
  StdOut.println(s);
```

1. Stack iterator: linked-list implementation  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_23.png)

2. Stack iterator: array implementation  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_24.png)

<h2 id="2_2">2.2 Elementary Sorts</h2>

<h3 id="2_2_1">2.2.1 Introduction</h3>

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_25.png)

1. Callbacks: roadmap  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_26.png)

2. Callbacks: example - sort an array of Dates
```
// Define Date class
public class Date implements Comparable<Date> {
  private final int year, month, day;

  public Date(int y, int m, int d) {
    year  = y;
    month = m;
    day   = d;
  }

  public void display() {
    System.out.printf("\nyear: %d month: %02d day: %02d\n", year, month, day);
  }

  public int compareTo(Date date) {
    if (this.year < date.year) return -1;
    if (this.year > date.year) return 1;
    if (this.month < date.month) return -1;
    if (this.month > date.month) return 1;
    if (this.day < date.day) return -1;
    if (this.day > date.day) return 1;
    return 0;
  }
}

// Define API & client use API to sort
public class SortSimpleDemo {
  public static void sort(Comparable[] a) {
    for (int i = 0; i < a.length; i++) {
      int min = i;
      for (int j = i+1; j < a.length; j++) {
        if (less(a, j, min))
          min = j;
      }
      exchange(a, i, min);
    }
  }

  public static boolean isSorted(Comparable[] a) {
    for (int i = 1; i < a.length; i++) {
      if (less(a, i, i-1))
        return false;
    }
    return true;
  }

  private static boolean less(Comparable[] a, int i, int j) {
    // retun true if a[i] is less than a[j]
    return (a[i].compareTo(a[j]) < 0);
  }

  private static void exchange(Comparable[] a, int i, int j) {
    // exchange the ith and the jth elements in a
    Comparable temp = a[i];
    a[i] = a[j];
    a[j] = temp;
  }

  public static void main(String[] args) {
    Date dates[] = {new Date(2018,7,12), new Date(1996,5,31), new Date(1970,10,1), new Date(2018,9,11)};

    System.out.println("\nOriginal Array:");
    for (int i = 0; i < dates.length; i ++) {
      dates[i].display();
    }

    SortSimpleDemo.sort(dates);

    System.out.println("\nSorted Array:");
    for (int i = 0; i < dates.length; i ++) {
      dates[i].display();
    }

    System.out.println("\nIs the array sorted?");
    System.out.println(SortSimpleDemo.isSorted(dates));
  }
}
```

<h3 id="2_2_2">2.2.2 Selection Sort</h3>

* In iteration i, find index min of smallest remaining entry.
* Swap a[i] and a[min].  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_27.png)

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_28.png)  
* Running time is insensitive to input. Quadratic time, even if input is sorted

<h3 id="2_2_3">2.2.3 Insertion Sort</h3>

* In iteration i, swap a[i] with each larger entry to its left.  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_29.png)  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_30.png)  

* Running time is sensitive to input!
  * Best case. If the array is in ascending order, insertion sort makes N - 1 compares and 0 exchanges.
  * Worst case. If the array is in descending order (and no duplicates), insertion sort makes ~ ½ N 2 compares and ~ ½ N 2 exchanges  

More discussion: what about partially-sorted arrays?  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_31.png)  

<h3 id="2_2_4">2.2.4 Shellsort</h3>  

1. h-sorted array   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_32.png)  

Q: How to h-sort an array?   
A: Insertion sort, with stride length h.   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_33.png)  

2. Shelsort  

* Intuition   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_34.png)  
**NOTE** The proof of this face is more subtle than you'd think!  

* Which increment sequence to use?    
  * *Powers of two:* 1, 2, 4, 8, 16, 32, ...  --> No!! (not comparing elements in even positions with elements in the odd positions until the 1-sort, which means performance can be bad)  
  * *Powers of two minus one (Shell's original idea):* 1, 3, 7, 15, 31, 63, ...
  * *3x + 1 (Donald Knuth, 1960s):* 1, 4, 13, 40, 121, 364, ...
  * *merging of (9⨉4^i)–(9⨉2^i)+1 and 4^i–(3⨉2^i)+1 (Robert Sedgewick):*  1, 5, 19, 41, 109, 209, 505, 929, 2161, 3905, ...   

**Finding the best increment sequence is still an open problem!**  

* Implementation  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_35.png)    

* Analysis  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_36.png)  
**Accurate model has not yet been discovered (!)**  

<h3 id="2_2_5">2.2.5 Shuffling</h3>   
**Goal** Rearrange array so that result is a uniformly random permutation.  

1. Shuffle sort  
* Generate a random real number for each array entry  
* Sort the array using the real numbers as keys  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_37.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_38.png)  

2. Knuth shuffling  

The drawback of shuffle sort: need to pay cost of sort operation.  

We can do better.

* In iteration i, pick integer r between 0 and i uniformly at random.
* Swap a[i] and a[r].  

*Proposition:* Knuth shuffling algorithm produces a uniformly random permutation of the input array in linear time.  

3. Case study  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_39.png)  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_2_40.png)   

<h3 id="2_2_6">2.2.6 Convex Hull</h3>    

This is an application of sorting in the field of computational geometry.   

See slides for details.  

<h1 id="week_3">Week 3</h1>  

<h2 id="3_1">3.1 Mergesort</h2>  

<h2 id="3_2">3.2 Quicksort</h2>
