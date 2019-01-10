* [12.1 Reductions](#12_1)    
  * [12.1.1 Introduction](#12_1_1)  
  * [12.1.2 Designing algorithms](#12_1_2)  
  * [12.1.3 Establishing lower bounds](#12_1_3)
  * [12.1.4 Classifying problems](#12_1_4)   
* [12.2 Linear Programming](#12_2)  
  * [12.2.1 Brewer’s problem](#12_2_1)  
  * [12.2.2 Simplex algorithm](#12_2_2)  
  * [12.2.3 Implementation](#12_2_3)  
  * [12.2.4 Reductions](#12_2_4)     
* [12.3 Intractability](#12_3)  
  * [12.3.1 Introduction](#12_3_1)  
  * [12.3.2 Search problems](#12_3_2)  
  * [12.3.3 P vs. NP](#12_3_3)  
  * [12.3.4 Classifying problems](#12_3_4)     
  * [12.3.5 NP-completeness](#12_3_5)     
  * [12.3.6 Coping with intractability](#12_3_6)     

<h1 id="week_12">Week 12</h1>      

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_1.png)    

<h2 id="12_1">12.1 Reductions</h2>     

<h3 id="12_1_1">12.1.1 Introduction</h3>    

1. Bird’s-eye view   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_2.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_3.png)    

2. Reduction - definition   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_4.png)    

**Examples**   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_5.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_6.png)    

<h3 id="12_1_2">12.1.2 Designing algorithms</h3>    

1. Reduction: design algorithms   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_7.png)    

**Examples**   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_13.png)    

2. Case study - Convex Hull  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_8.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_9.png)    

3. Case study - Shortest paths on undirected graph  

* Nonnegative weights  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_10.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_11.png)    

* Negative weights - simple reduction invalid!  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_12.png)    

<h3 id="12_1_3">12.1.3 Establishing lower bounds</h3>    

1. Lower bounds   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_14.png)    

2. Linear-time reduction   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_15.png)    

3. Case study - convex hull   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_16.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_17.png)    

### Summary   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_18.png)    

<h3 id="12_1_4">12.1.4 Classifying problems</h3>    

1. Overview  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_19.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_26.png)    

2. Caveat   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_20.png)    

3. Case study - Integer arithmetic reductions   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_21.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_22.png)    

4. Case study - Linear algebra reductions   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_23.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_24.png)    

### Reduction summary   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_25.png)    

<h2 id="12_2">12.2 Linear Programming</h2>     

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_12_27.png)    

<h3 id="12_2_1">12.2.1 Brewer’s problem</h3>    

<h3 id="12_2_2">12.2.2 Simplex algorithm</h3>    

<h3 id="12_2_3">12.2.3 Implementation</h3>    

<h3 id="12_2_4">12.2.4 Reductions</h3>    

<h2 id="12_3">12.3 Intractability</h2>     

<h3 id="12_3_1">12.3.1 Introduction</h3>    

<h3 id="12_3_2">12.3.2 Search problems</h3>    

<h3 id="12_3_3">12.3.3 P vs. NP</h3>    

<h3 id="12_3_4">12.3.4 Classifying problems</h3>    

<h3 id="12_3_5">12.3.5 NP-completeness</h3>    

<h3 id="12_3_6">12.3.6 Coping with intractability</h3>    
