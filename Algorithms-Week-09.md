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

### Summary   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_9_36.png)    

<h3 id="9_1_6">9.1.6 Applications</h3>    

Read the slides.   

<h2 id="9_2">9.2 String Sorts</h2>     

<h3 id="9_2_1">9.2.1 Strings in Java</h3>    



<h3 id="9_2_2">9.2.2 Key-indexed counting</h3>    

<h3 id="9_2_3">9.2.3 LSD radix sort</h3>    

<h3 id="9_2_4">9.2.4 MSD radix sort</h3>    

<h3 id="9_2_5">9.2.5 3-way radix quicksort</h3>    

<h3 id="9_2_6">9.2.6 Suffix arrays</h3>    
