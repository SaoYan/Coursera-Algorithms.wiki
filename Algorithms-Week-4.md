* [4.1 Priority Queues](#4_1)  
  * [4.1.1 API and elementary implementations](#4_1_1)
  * [4.1.2 Binary Heaps](#4_1_2)
  * [4.1.3 Heapsort](#4_1_3)
  * [4.1.4 Event-driven Simulation](#4_1_4)
* [4.2 Elementary Symbol Tables](#4_2)  
  * [4.2.1 Symbol Table API](#4_2_1)
* [4.3 Binary Search Trees](#4_3)  

<h1 id="week_4">Week 4</h1>    

<h2 id="4_1">4.1 Priority Queues</h2>     

<h3 id="4_1_1">4.1.1 API and elementary implementations</h3>   

1. Priority queues: concept   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_1.png)    

2. Basic APIs (max-oriented priority queue)   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_2.png)   

3. Client example   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_3.png)    

If we use an elementary PQ for this implementation, the running time will be too large (~*M N*) (Hint: *pq.delMin()* needs to scan through M items to find the minimum one).    
Solution: binary heap (4.1.2).   

<h3 id="4_1_2">4.1.2 Binary Heaps</h3>    

1. Complete binary tree  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_4.png)    

2. Binary heap representations  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_5.png)   

3. Binary heap properties   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_6.png)       

4. Insertion in a heap   

* Promotion in a heap (*swim* operation)  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_7.png)   

* Insertion operation   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_8.png)    

5. Delete the maximum in a heap   

* Demotion in a heap (*sink* operation)   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_9.png)   

* Deletion-max operation   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_10.png)  

6. Binary heap: Java implementation    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_11.png)    

7. Priority queues implementation cost summary  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_12.png)   

8. Binary heap considerations (more details in the following lectures...)   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_13.png)   

* Immutability: implementing in Java  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_14.png)   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_15.png)   

<h3 id="4_1_3">4.1.3 Heapsort</h3>   

1. Java implementation   

* First step: Create max-heap   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_16.png)   

* Second step: sortdown  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_17.png)   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_18.png)   

2. Analysis  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_19.png)   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_20.png)   

<h3 id="4_1_4">4.1.4 Event-driven Simulation</h3>  

Read the slides~  

<h2 id="4_2">4.2 Elementary Symbol Tables</h2>   

<h3 id="4_2_1">4.2.1 Symbol Table API</h3>   

1. Symbol tables concepts   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_21.png)   

2. Basic APIs   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_22.png)    

3. Conventions   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_23.png)   

4. Keys and values   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_24.png)    

5. Equality test  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_25.png)   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_26.png)    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_4_27.png)    

<h2 id="4_3">4.3 Binary Search Trees</h2>   
