* [3.1 Mergesort](#3_1)
  * [3.1.1 Mergesort (Basic Ideas and Recursive Implementation)](#3_1_1)
  * [3.1.2 Bottom-up Mergesort](#3_1_2)
  * [3.1.3 Sorting Complexity](#3_1_3)
  * [3.1.4 Comparators](#3_1_4)
  * [3.1.5 Stability](#3_1_5)
* [3.2 Quicksort](#3_2)
  * [3.2.1 Quicksort Overview](#3_2_1)
  * [3.2.2 Selection](#3_2_2)
  * [3.2.3 Duplicate keys](#3_2_3)
  * [3.2.4 System sorts](#3_2_4)
  * [3.2.5 Sorting Summary](#3_2_5)

A wonderful online demo: [https://www.toptal.com/developers/sorting-algorithms](https://www.toptal.com/developers/sorting-algorithms)  

<h1 id="week_3">Week 3</h1>  

<h2 id="3_1">3.1 Mergesort</h2>   

<h3 id="3_1_1">3.1.1 Mergesort (Basic Ideas and Recursive Implementation)</h3>  

The basic idea is simple  
* Divide array into two halves.  
* Recursively sort each half.  
* Merge two halves.

1. Merging operation

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_1.png)  

2. Java Assertions  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_2.png)  

3. Mergesort implementation  

* Java Implementation (recursive)  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_3.png)   

**Note** It's important to *not* create the auxiliary array in the recursive routine because that could lead to extensive cost of extra array creation. And you'll sometimes see Mergesort performing poorly because of that bug.

* Trace  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_4.png)   


4. Analysis - Running Time   

* Proposition   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_5.png)   

* Proof  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_6.png)  

If D(N) satisfies D(N) = 2 D(N / 2) + N for N > 1, with D(1) = 0, then D(N) = ?  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_7.png)  

5. Analysis - Memory   

**Proposition** Mergesort uses extra space proportional to N.  
**Proof** The array aux[] needs to be of size N for the last merge.  

6. Practical Improvements   

* Use insertion sort for small subarrays.   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_8.png)  

* Stop if already sorted. (helps with partially sorted arrays)  
If the biggest item in first half <= the smallest item in second half, then it is already done!  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_9.png)   

* Eliminate the copy to the auxiliary array by switching the role of the input and auxiliary array in each recursive call. (save time, but not space   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_10.png)   

<h3 id="3_1_2">3.1.2 Bottom-up Mergesort</h3>   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_11.png)   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_12.png)   

<h3 id="3_1_3">3.1.3 Sorting Complexity</h3>   

Read the slides!  

<h3 id="3_1_4">3.1.4 Comparators</h3>  

Comparators: a Java mechanism that helps us sort the same data on different sort keys  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_13.png)    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_14.png)   

Review [the demo in last week](https://github.com/SaoYan/Coursera-Algorithms/wiki/Algorithms-Week-2#2_2_1): sort an array of Date objects, implementing *Comparable* interface.   

Modify with *Comparator* interface: [code is here.](https://github.com/SaoYan/Coursera-Algorithms/tree/master/Week_3/ComparatorDemo)     

<h3 id="3_1_5">3.1.5 Stability</h3>   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_15.png)  

**Note:** stability statement depends on the implementation!   
* less() rather than less_or_equal()   
* (Merging operation in mergesort) Takes from left subarray if equal keys.   

1. Insertion sort is stable     

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_16.png)    

2. Selection sort is not stable     

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_17.png)   

3. Shellsort is not stable     

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_18.png)   

4. Mergesort is stable   

Mergesort is stable as long as the merge operation is stable. Whether that operation is going to be stable depends on how we code it. In our code, if the two keys are equal, it takes from the left subarray so that it will preserve the relative order.

<h2 id="3_2">3.2 Quicksort</h2>  

<h3 id="3_2_1">3.2.1 Quicksort Overview</h3>    

1. Basic idea  
* **Shuffle** the array.   
* **Partition** so that, for some j  
  * entry a[j] is in place   
  * no larger entry to the left of j   
  * no smaller entry to the right of j   
* Sort each piece recursively.  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_19.png)   

2. Partition Operation   

[Here is an animation of partition](http://www.cs.armstrong.edu/liang/animation/web/QuickSortPartition.html)   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_20.png)   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_21.png)    

3. Quicksort implementation  

* Java code  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_22.png)   

* Trace  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_23.png)   

4. Notes about Implementation Details   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_27.png)    

5. Analysis   

* Best case   

In the best case Quick Sort will divide everything exactly in half. Number of compares is ~*N lg N*.   

* Worst case  

In the worst case the random shuffle puts the items exactly in order. Number of compares is ~*1/2 N^2*. It's extremely unlikely to happen as long as we shuffled randomly.   

* Average-case analysis  

Refer to the slides for detailed proof.

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_24.png)   

* Memory  

**A sorting algorithm is in-place if it uses ≤ c log N extra memory.**    
(Insertion sort, selection sort, shellsort are in-place; mergesort is not in-place)   
Quicksort is in-place.  

* Stability  

Quicksort is not stable since it involves long-range exchanges.   

6. Pracice Improvements   

* (Like mergesort) Insertion sort small subarrays.   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_25.png)    

* Median of sample   

Try to estimate the partitioning element to be near the middle rather than just arbitrarily use the first element. One thing that we can do is **sample the items, and then take a median of the sample**. This is actually not worth the cost for enlarged samples, but for three it's worthwhile, slightly reducing the number of compares.   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_26.png)   

<h3 id="3_2_2">3.2.2 Selection</h3>    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_28.png)   

Use partition to solve this problem: refer to the slides~   

<h3 id="3_2_3">3.2.3 Duplicate Keys</h3>    

Q: What will happen when we have a huge array with a small number of key values (i.e. there are lots of duplicate keys)?   
A: Quicksort goes **quadratic** unless partitioning stops on equal keys!   

Modification of quick sort: quick sort with 3-way partition    

1. 3-way partitioning   

Partition array into 3 parts so that:   
* Entries between lt and gt equal to partition item v.    
* No larger entries to left of lt.   
* No smaller entries to right of gt.    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_29.png)   

How to implement:  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_30.png)   

2. Quicksort with 3-way partitioning - Java Implementation

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_31.png)    

<h3 id="3_2_4">3.2.4 System Sorts</h3>   

1. Java system sorts  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_32.png)   

Q: Why does Arrays.sort() in Java use mergesort instead of quicksort when sorting reference types?   
A: (1) stability (2) *N log N* guaranteed performance  

2. Which algorithm to use?   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_33.png)   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_34.png)     

<h3 id="3_2_5">3.2.5 Sorting Summary</h3>    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_35.png)   
