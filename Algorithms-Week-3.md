* [3.1 Mergesort](#3_1)
  * [3.1.1 Meaging](#3_1_1)
  * [3.1.2 Java Assertions](#3_1_2)
  * [3.1.3 Java Mergesort](#3_1_3)
  * [3.1.4 Analysis - Running Time](#3_1_4)
  * [3.1.5 Analysis - Memory](3_1_5)
  * [3.1.6 Practical Improvements](#3_1_6)
* [3.2 Quicksort](#3_2)

A wonderful online demo: [https://www.toptal.com/developers/sorting-algorithms](https://www.toptal.com/developers/sorting-algorithms)  

<h1 id="week_3">Week 3</h1>  

<h2 id="3_1">3.1 Mergesort</h2>   

The basic idea is simple  
* Divide array into two halves.  
* Recursively sort each half.  
* Merge two halves.

<h3 id="3_1_1">3.1.1 Merging</h3>  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_1.png)  

<h3 id="3_1_2">3.1.2 Java Assertions</h3>   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_2.png)  

<h3 id="3_1_3">3.1.3 Mergesort</h3>

* Java Implementation (recursive)  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_3.png)   

**Note** It's important to *not* create the auxiliary array in the recursive routine because that could lead to extensive cost of extra array creation. And you'll sometimes see Mergesort performing poorly because of that bug.

* Trace  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_4.png)   


<h3 id="3_1_4">3.1.4 Analysis - Running Time</h3>  

* Proposition   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_5.png)   

* Proof  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_6.png)  

If D(N) satisfies D(N) = 2 D(N / 2) + N for N > 1, with D(1) = 0, then D(N) = ?  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_7.png)  

<h3 id="3_1_5">3.1.5 Analysis - Memory</h3>   

**Proposition** Mergesort uses extra space proportional to N.  
**Proof** The array aux[] needs to be of size N for the last merge.  

<h3 id="3_1_6">3.1.6 Practical Improvements</h3>  

* Use insertion sort for small subarrays.   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_8.png)  

* Stop if already sorted. (helps with partially sorted arrays)  
If the biggest item in first half <= the smallest item in second half, then it is already done!  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_9.png)   

* Eliminate the copy to the auxiliary array by switching the role of the input and auxiliary array in each recursive call. (save time, but not space   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_3_10.png)   

<h2 id="3_2">3.2 Quicksort</h2>
