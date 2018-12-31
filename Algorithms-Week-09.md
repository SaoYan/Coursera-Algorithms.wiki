* [9.1 Maximum Flow & Minimum Cut](#9_1)    
  * [9.1.1 Introduction](#9_1_1)  
  * [9.1.2 Ford-Fulkerson algorithm](#9_1_2)
  * [9.1.3 Maxflow-Mincut theorem](#9_1_3)  
  * [9.1.4 Running time analysis](#9_1_4)  
  * [9.1.5 Java implementation](#9_1_5)    
  * [9.1.6 Applications](#9_1_6)   
* [9.2 String Sorts](#9_2)  
  * [9.2.1 Strings in Java](#9_2_1)  
  * [9.2.2 Key-indexed counting](#9_2_2)  
  * [9.2.3 LSD radix sort](#9_2_3)  
  * [9.2.4 MSD radix sort](#9_2_4)  
  * [9.2.5 3-way radix quicksort](#9_2_5)  
  * [9.2.6 Suffix arrays](#9_2_6)   


<h1 id="week_9">Week 9</h1>      

<h2 id="9_1">9.1 Maximum Flow & Minimum Cut</h2>     

<h3 id="9_1_1">9.1.1 Introduction</h3>    

1. Mincut problem   

* Input   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_5.png)    

* Definition   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_1.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_2.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_3.png)    

* Mincut problem   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_4.png)    

2. Maxflow problem   

* Input  

Same as Mincut.  

* Definition   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_6.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_7.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_8.png)    

* Maxflow problem    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_9.png)    

3. Summary   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_10.png)    

<h3 id="9_1_2">9.1.2 Ford-Fulkerson algorithm</h3>    

1. Demo   

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_9/Ford_Fulkerson_Algorithm.mp4) for a demo.    

**Idea: increase flow along augmenting paths**   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_11.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_12.png)    

2. Summary and challenge   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_13.png)    

<h3 id="9_1_3">9.1.3 Maxflow-Mincut theorem</h3>    

1. Relationship between flows and cuts   

* Flow-value lemma   
(Proof: By induction on the size of B)  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_14.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_15.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_16.png)    

* Weak duality   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_17.png)    

2. Maxflow-mincut theorem   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_18.png)    

**Proof**   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_19.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_20.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_21.png)    

3. Computing a Mincut from a Maxflow   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_22.png)    

<h3 id="9_1_4">9.1.4 Running time analysis</h3>    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_23.png)    

1. Ford-Fulkerson algorithm with integer capacities   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_24.png)    

**Bad case**   
Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_9/Ford_Fulkerson_Bad_Case.mp4) for a bad case example.    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_25.png)    

2. How to choose augmenting paths   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_26.png)    

<h3 id="9_1_5">9.1.5 Java implementation</h3>    

1. Flow network representation - overview   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_27.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_28.png)    

2. Flow edge API   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_29.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_30.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_31.png)    

3. Flow network API   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_32.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_33.png)    

4. Flow network: adjacency-lists representation   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_34.png)    

5. Ford-Fulkerson: Java implementation   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_35.png)    

**Finding a shortest augmenting path (cf. breadth-first search)**  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_36.png)    

<h3 id="9_1_6">9.1.6 Applications</h3>    

Read the slides.   

### Summary   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_37.png)    

<h2 id="9_2">9.2 String Sorts</h2>     

<h3 id="9_2_1">9.2.1 Strings in Java</h3>    

1. The char data type   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_38.png)    

2. The String data type   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_39.png)    

**Performance**   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_40.png)    

3. The StringBuilder data type   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_41.png)    

4. String vs. StringBuilder   

* reverse a string   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_42.png)    

* array of suffixes    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_43.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_44.png)    

Note!

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_45.png)    

4. Alphabets   

For different applications it might be entirely appropriate to customize the code to a particular alphabet!   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_46.png)    

<h3 id="9_2_2">9.2.2 Key-indexed counting</h3>    

1. Demo   

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_9/Key_Indexed_Counting.mp4) for a demo.    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_47.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_48.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_49.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_50.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_51.png)    

**exercise**   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_53.png)    

2. Analysis   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_52.png)    

<h3 id="9_2_3">9.2.3 LSD radix sort</h3>    

1. Least-significant-digit-first (LSD) string sort   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_54.png)    

2. Implementation   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_55.png)    

3. Analysis   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_56.png)    

<h3 id="9_2_4">9.2.4 MSD radix sort</h3>    

1. Most-significant-digit-first (MSD) string sort    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_57.png)    

2. Variable-length strings   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_58.png)    

3. Java implementation   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_59.png)    

4. Potential for disastrous performance   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_60.png)    

**Solution** Cutoff to insertion sort for small subarrays.   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_61.png)    

5. Analysis   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_62.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_63.png)    

6. MSD string sort vs. quicksort for strings   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_64.png)    

**Goal** Combine advantages of MSD and quicksort (9.2.5).   

<h3 id="9_2_5">9.2.5 3-way radix quicksort</h3>    

1. Basic idea   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_65.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_66.png)    

2. Java implementation   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_67.png)    

3. Analysis   

* 3-way string quicksort vs. standard quicksort   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_68.png)    

* 3-way string quicksort vs. MSD string sort   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_69.png)    

### Summary    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_70.png)    

<h3 id="9_2_6">9.2.6 Suffix arrays</h3>    

1. Case study 1 - Keyword-in-context search   

* Problem   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_71.png)    

* Solution   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_72.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_73.png)    

2. Case study 2 - Longest repeated substring   

* Problem   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_74.png)    

* Solution   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_75.png)    

* Implementation   
(lcp: longest common prefix)
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_77.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_76.png)    

3. Suffix sorting: worst-case input   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_78.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_79.png)    

4. Manber-Myers MSD algorithm   

**Basic idea** double the number of characters that it looks at in each passthrough of the array   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_80.png)    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_81.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_82.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_83.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_84.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_85.png)    

### String sorting summary   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_86.png)    
