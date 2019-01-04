* [11.1 Regular Expressions](#11_1)    
  * [11.1.1 Regular expressions](#11_1_1)  
  * [11.1.2 REs and NFAs](#11_1_2)  
  * [11.1.3 NFA simulation](#11_1_3)
  * [11.1.4 NFA construction](#11_1_4)   
  * [11.1.5 Applications](#11_1_5)
* [11.2 Data Compression](#11_2)  
  * [11.2.1 Introduction](#11_2_1)  
  * [11.2.2 Run-length coding](#11_2_2)  
  * [11.2.3 Huffman compression](#11_2_3)  
  * [11.2.4 LZW compression](#11_2_4)     


<h1 id="week_11">Week 11</h1>      

<h2 id="11_1">11.1 Regular Expressions</h2>     

<h3 id="11_1_1">11.1.1 Regular expressions</h3>    

1. Pattern matching   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_1.png)    

2. Regular expressions   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_2.png)    

3. Regular expression shortcuts   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_3.png)    

4. Regular expression examples   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_4.png)    

5. Regular expression caveat   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_5.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_6.png)    

<h3 id="11_1_2">11.1.2 REs and NFAs</h3>    

1. Duality between REs and DFAs (deterministic finite automaton)   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_7.png)    

2. Pattern matching implementation: basic plan    

* first attempt    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_8.png)    

* revised    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_9.png)    

3. Nondeterministic finite-state automata (NFA)   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_10.png)    

**Example 1**    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_11.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_12.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_13.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_14.png)    

**Example 2**    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_15.png)    

4. Nondeterminism   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_16.png)    

<h3 id="11_1_3">11.1.3 NFA simulation</h3>    

1. NFA representation    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_17.png)    

2. NFA simulation    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_18.png)    

3. Digraph reachability  

 ![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_19.png)    

4. Java implementation   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_20.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_21.png)    

5. Analysis   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_22.png)    

<h3 id="11_1_4">11.1.4 NFA construction</h3>    

1. Demo: Building an NFA corresponding to an RE    

* **States** Include a state for each symbol in the RE, plus an accept state.   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_23.png)    

* **Concatenation** Add match-transition edge from state corresponding to characters in the alphabet to next state.   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_24.png)    

* **Parentheses** Add ε-transition edge from parentheses to next state.   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_25.png)    

* **Closure** Add three ε-transition edges for each * operator.   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_26.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_27.png)    

* **Or** Add two ε-transition edges for each | operator.   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_28.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_29.png)    

2. implementation   

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_11/NFA_Construction_Demo.mp4) for a NFA construction demo.    

<h3 id="11_1_5">11.1.5 Applications</h3>     

<h2 id="11_2">11.2 Data Compression</h2>     

<h3 id="11_2_1">11.2.1 Introduction</h3>    

<h3 id="11_2_2">11.2.2 Run-length coding</h3>    

<h3 id="11_2_3">11.2.3 Huffman compression</h3>    

<h3 id="11_2_4">11.2.4 LZW compression</h3>    
