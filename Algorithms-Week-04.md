* [4.1 Priority Queues](#4_1)  
  * [4.1.1 API and elementary implementations](#4_1_1)
  * [4.1.2 Binary Heaps](#4_1_2)
  * [4.1.3 Heapsort](#4_1_3)
  * [4.1.4 Event-driven Simulation](#4_1_4)
* [4.2 Elementary Symbol Tables](#4_2)  
  * [4.2.1 Symbol Table - Elementary APIs](#4_2_1)
  * [4.2.2 Symbol Table - Elementary Implementations](#4_2_2)
  * [4.2.3 Ordered Symbol Table - APIs](#4_2_3)
* [4.3 Binary Search Trees](#4_3)  
  * [4.3.1 Concepts](#4_3_1)
  * [4.3.2 Basic Operations](#4_3_2)
  * [4.3.3 Ordered Operations](#4_3_3)
  * [4.3.4 Deletion Operation](#4_3_4)

<h1 id="week_4">Week 4</h1>    

<h2 id="4_1">4.1 Priority Queues</h2>     

<h3 id="4_1_1">4.1.1 API and elementary implementations</h3>   

1. Priority queues: concept   

![](assets/Algorithm_week_4_1.png)    

2. Basic APIs (max-oriented priority queue)   

![](assets/Algorithm_week_4_2.png)   

3. Client example   

![](assets/Algorithm_week_4_3.png)    

If we use an elementary PQ for this implementation, the running time will be too large (~*M N*) (Hint: *pq.delMin()* needs to scan through M items to find the minimum one).    
Solution: binary heap (4.1.2).   

<h3 id="4_1_2">4.1.2 Binary Heaps</h3>    

1. Complete binary tree  

![](assets/Algorithm_week_4_4.png)    

2. Binary heap representations  

![](assets/Algorithm_week_4_5.png)   

3. Binary heap properties   

![](assets/Algorithm_week_4_6.png)       

4. Insertion in a heap   

* Promotion in a heap (*swim* operation)  

![](assets/Algorithm_week_4_7.png)   

* Insertion operation   

![](assets/Algorithm_week_4_8.png)    

5. Delete the maximum in a heap   

* Demotion in a heap (*sink* operation)   

![](assets/Algorithm_week_4_9.png)   

* Deletion-max operation   

![](assets/Algorithm_week_4_10.png)  

6. Binary heap: Java implementation    

![](assets/Algorithm_week_4_11.png)    

7. Priority queues implementation cost summary  

![](assets/Algorithm_week_4_12.png)   

8. Binary heap considerations   

![](assets/Algorithm_week_4_13.png)   

* Immutability: implementing in Java  

![](assets/Algorithm_week_4_14.png)   

![](assets/Algorithm_week_4_15.png)   

<h3 id="4_1_3">4.1.3 Heapsort</h3>   

1. Java implementation   

* First step: Create max-heap   

![](assets/Algorithm_week_4_16.png)   

* Second step: sortdown  

![](assets/Algorithm_week_4_17.png)   

![](assets/Algorithm_week_4_18.png)   

2. Analysis  

![](assets/Algorithm_week_4_19.png)   

![](assets/Algorithm_week_4_20.png)   

<h3 id="4_1_4">4.1.4 Event-driven Simulation</h3>  

Read the slides~  

<h2 id="4_2">4.2 Elementary Symbol Tables</h2>   

<h3 id="4_2_1">4.2.1 Symbol Table - Elementary APIs</h3>   

1. Symbol tables concepts   

![](assets/Algorithm_week_4_21.png)   

2. Basic APIs   

![](assets/Algorithm_week_4_22.png)    

3. Conventions   

![](assets/Algorithm_week_4_23.png)   

4. Keys and values   

![](assets/Algorithm_week_4_24.png)    

5. Equality test  

![](assets/Algorithm_week_4_25.png)   

![](assets/Algorithm_week_4_26.png)    

![](assets/Algorithm_week_4_27.png)    

<h3 id="4_2_2">4.2.2 Symbol Table - Elementary Implementations</h3>    

1. Sequential search in a linked list   

![](assets/Algorithm_week_4_28.png)  

2. Binary search in an ordered array  

* Data structure: Maintain two ordered arrays, one for keys (*k*) and the other for values (*v*).    
* **Search**: find the index (*i*) associated with the key in array *k* --> get the value *v[i]*.    
* **Insert**: need to shift all greater keys over (as the array is ordered).    

3. Running time analysis   

![](assets/Algorithm_week_4_29.png)   

<h3 id="4_2_3">4.2.3 Ordered Symbol Table - APIs</h3>    

![](assets/Algorithm_week_4_30.png)    

![](assets/Algorithm_week_4_31.png)   

**How to implement all the methods efficiently?**   
**Binary Search Trees!**   

<h2 id="4_3">4.3 Binary Search Trees (BST)</h2>   

<h3 id="4_3_1">4.3.1 Concepts</h3>   

![](assets/Algorithm_week_4_32.png)

Java representations:   

![](assets/Algorithm_week_4_33.png)      

<h3 id="4_3_2">4.3.2 Basic Operations</h3>    

1. **Search**: If less, go left; if greater, go right; if equal, search hit.     

2. **Insert**: If less, go left; if greater, go right; if null, insert.   

3. **Get**: Return value corresponding to given key, or null if no such key.    

![](assets/Algorithm_week_4_34.png)    

4. **Put**   

![](assets/Algorithm_week_4_35.png)   

![](assets/Algorithm_week_4_36.png)   

5. Analysis   

![](assets/Algorithm_week_4_37.png)   

![](assets/Algorithm_week_4_38.png)    

![](assets/Algorithm_week_4_39.png)  

<h3 id="4_3_3">4.3.3 Ordered Operations</h3>   

1. min & max   

* **Minimum**: (Smallest key in table) move LEFT from the root, until we find a null key       
* **Maximum**: (Largest key in table) move RIGHT from the root, until we find a null key    

2. floor & ceiling   

* **Floor**: Largest key ≤ a given key (a)   

![](assets/Algorithm_week_4_40.png)   

![](assets/Algorithm_week_4_41.png)  

* **Ceiling**: Smallest key ≥ a given key (a)  
The implementation is similar to *floor*  

3. Subtree counts   
In each node, we store the number of nodes in the subtree rooted at that node; to implement size(), return the count at the root.  

![](assets/Algorithm_week_4_42.png)   

4. **Rank**: How many keys < k ?   

![](assets/Algorithm_week_4_43.png)   

5. Inorder traversal   

![](assets/Algorithm_week_4_44.png)       

<h3 id="4_3_4">4.3.4 Deletion Operation</h3>   

1. Lazy approach  

![](assets/Algorithm_week_4_46.png)   

2. A simpler case: deleting the minimum   

![](assets/Algorithm_week_4_47.png)  

3. Hibbard deletion  

To delete a node with key k: search for node t containing key k.   

* Case 0 [0 children] Delete *t* by setting parent link to null.   

![](assets/Algorithm_week_4_48.png)  

* Case 1 [1 child] Delete t by replacing parent link.    

![](assets/Algorithm_week_4_49.png)   

* Case 2 [2 children]  

![](assets/Algorithm_week_4_50.png)  

* Overall Java implementation   

![](assets/Algorithm_week_4_51.png)   

4. Problem of Hibbard deletion   

After a sufficiently long sequence of random inserts and the deletes, the height of the tree becomes square root of n, not log n. Square root it much bigger than log (unacceptable performance!)   

**Stay tuned~**    

![](assets/Algorithm_week_4_45.png)   

![](assets/Algorithm_week_4_52.png)
