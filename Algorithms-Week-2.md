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
