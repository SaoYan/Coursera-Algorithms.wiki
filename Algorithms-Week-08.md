* [8.1 Minimum Spanning Trees](#8_1)    
  * [8.1.1 Introduction](#8_1_1)  
  * [8.1.2 Greedy algorithm](#8_1_2)
  * [8.1.3 Edge-weighted graph APIs](#8_1_3)  
  * [8.1.4 Kruskal's algorithm](#8_1_4)  
  * [8.1.5 Prim's algorithm](#8_1_5)    
  * [8.1.6 Context](#8_1_6)   
* [8.2 Shortest Path](#8_2)  
  * [8.2.1 APIs](#8_2_1)  
  * [8.2.2 Shortest-paths properties](#8_2_2)  
  * [8.2.3 Dijkstra's algorithm](#8_2_3)  
  * [8.2.4 Edge-weighted DAGs](#8_2_4)  
  * [8.2.5 Negative weights](#8_2_5)     


<h1 id="week_8">Week 8</h1>      

<h2 id="8_1">8.1 Minimum Spanning Trees</h2>     

<h3 id="8_1_1">8.1.1 Introduction</h3>    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_1.png)    

<h3 id="8_1_2">8.1.2 Greedy algorithm</h3>    

1. Simplifying assumptions   
* Edge weights are distinct.   
* Graph is connected.   

**Consequence** MST exists and is unique.   

2. Cut property   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_2.png)    

**Proof**   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_3.png)    

3. Greedy algorithm   

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_8/MST_Greedy_Algorithm.mp4) for a demo.    

* Start with all edges colored gray.   
* Find cut with no black crossing edges; color its min-weight edge black.   
* Repeat until V - 1 edges are colored black.   

**Correctness**    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_4.png)    

**How to implement**   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_5.png)    

4. Removing two simplifying assumptions    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_6.png)    

<h3 id="8_1_3">8.1.3 Edge-weighted graph APIs</h3>      

1. *Edge* abstraction    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_7.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_8.png)    

2. Edge-weighted graph APIs    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_9.png)    

3. Edge-weighted graph: adjacency-lists representation    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_10.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_11.png)    

4. MST representation    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_12.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_13.png)    

<h3 id="8_1_4">8.1.4 Kruskal's algorithm</h3>    

1. Demo    

Consider edges in ascending order of weight. Add next edge to tree T unless doing so would create a cycle.    

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_8/MST_Kruskal_Algorithm.mp4) for a demo.    

2. Correctness    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_14.png)    

3. Implementation challenge    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_15.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_16.png)    

4. Java code   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_17.png)    

5. Analysis    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_18.png)    

<h3 id="8_1_5">8.1.5 Prim's algorithm</h3>    

1. Demo   

* Start with vertex 0 and greedily grow tree T.   
* Add to T the min weight edge with exactly one endpoint in T.   
* Repeat until V - 1 edges.   

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_8/MST_Prim_Algorithm.mp4) for a demo.    

2. Correctness    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_19.png)    

3. **Implementation Challenge**** Find the min weight edge with exactly one endpoint in T.   

* Brute-force: try all edges :-( *liner time*   
* Lazy implement: Use priority queue (see 4).    
* Eager implementation: (see 5).  

4. Prim's algorithm: lazy implementation    

* Demo   
Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_8/MST_Prim_Algorithm_Lazy.mp4) for a demo.    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_20.png)    

* Code   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_21.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_22.png)    

* Analysis   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_23.png)    

**Disadvantage**: linear space :-(   

5. Prim's algorithm: eager implementation   

* Demo   
Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_8/MST_Prim_Algorithm_Eager.mp4) for a demo.    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_24.png)    

**How to decrease a key in MinPQ?**    
Use a new data structure: indexed priority queue (which is an extension of basic MinPQ)   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_25.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_26.png)    

* Analysis  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_27.png)    

<h3 id="8_1_6">8.1.6 Context</h3>    

Read the slides.   

<h2 id="8_2">8.2 Shortest Path</h2>     

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_28.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_29.png)    

<h3 id="8_2_1">8.2.1 APIs</h3>    

1. *Edge* abstraction     

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_30.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_31.png)    

2. Edge-weighted digraph APIs   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_32.png)    

3. Edge-weighted digraph: adjacency-lists representation   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_33.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_34.png)    

4. Single-source shortest paths APIs   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_35.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_36.png)    

<h3 id="8_2_2">8.2.2 Shortest-paths properties</h3>    

1. Data structures for single-source shortest paths   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_37.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_38.png)    

2. Edge relaxation   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_39.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_40.png)    

3. Shortest-paths optimality conditions    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_41.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_42.png)    

4. Generic shortest-paths algorithm   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_43.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_44.png)    

<h3 id="8_2_3">8.2.3 Dijkstra's algorithm</h3>    

1. Demo   

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_8/Dijkstra_Algorithm.mp4) for a demo.    

2. Correctness   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_45.png)    

3. Java code   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_46.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_8_47.png)    

<h3 id="8_2_4">8.2.4 Edge-weighted DAGs</h3>    

<h3 id="8_2_5">8.2.5 Negative weights</h3>   
