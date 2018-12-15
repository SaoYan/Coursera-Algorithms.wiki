* [3.1 Mergesort](#3_1)
  * [3.1.1 Mergesort (Basic Ideas and Recursive Implementation)](#3_1_1)
  * [3.1.2 Bottom-up Mergesort](#3_1_2)
  * [3.1.3 Sorting Complexity](#3_1_3)
  * [3.1.4 Comparators](#3_1_4)
  * [3.1.5 Stability](#3_1_5)
* [3.2 Quicksort](#3_2)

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
