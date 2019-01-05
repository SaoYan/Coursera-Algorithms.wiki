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

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_11/NFA_Simulation_Demo.mp4) for a NFA simulation demo.    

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

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_30.png)    

3. Java code    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_31.png)    

4. Analysis   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_32.png)    

**One more thing**    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_33.png)    

<h3 id="11_1_5">11.1.5 Applications</h3>     

[lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_11/RE_Applications.mp4)   

1. Generalized regular expression print (Grep)   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_34.png)    

**Industrial-strength grep implementation**    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_35.png)    

2. Crossword puzzles   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_36.png)    

3. Regular expressions in Java   

* Validity checking   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_37.png)    

* Harvesting information   

Goal. Print all substrings of input that match a RE.   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_39.png)    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_40.png)    

4. Regular expressions in other languages   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_38.png)    

5. Algorithmic complexity attacks   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_41.png)    

6. Not-so-regular expressions     

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_42.png)    

### Context   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_43.png)    

### Pattern-matching summary    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_44.png)    

<h2 id="11_2">11.2 Data Compression</h2>     

<h3 id="11_2_1">11.2.1 Introduction</h3>    

1. Lossless compression and expansion    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_45.png)    

2. Food for thought   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_46.png)    

3. Case study: genomic code    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_47.png)    

4. Dealing with binary data    

* Binary standard input and standard output   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_48.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_49.png)    

* Binary dumps   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_50.png)    

5. Universal data compression?   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_51.png)    

<h3 id="11_2_2">11.2.2 Run-length coding</h3>    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_52.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_53.png)    

<h3 id="11_2_3">11.2.3 Huffman compression</h3>    

1. Variable-length codes    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_54.png)    

Q: How do we avoid ambiguity?   
A: Ensure that no codeword is a prefix of another.   

2. Prefix-free codes: trie representation   

Q: How to represent the prefix-free code?    
A: A binary trie!  
* Chars in leaves.   
* Codeword is path from root to leaf.   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_56.png)      
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_55.png)    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_57.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_58.png)    

2. Prefix-free codes: how to transmit the model   

Q: How to write the trie?   
A: Write preorder traversal of trie; mark leaf and internal nodes with a bit.   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_59.png)    

Q: How to read in the trie?  
A: Reconstruct from preorder traversal of trie.  
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_60.png)    

3. Huffman codes   

Q: How to find the **best** (using minimum number of bits) prefix-free code?   

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_11/Huffman_Codes_Demo.mp4) for a demo.    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_61.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_62.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_63.png)    

<h3 id="11_2_4">11.2.4 LZW compression</h3>    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_64.png)    

1. Lempel-Ziv-Welch (LZW) compression   

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_11/LZW_Compression_Demo.mp4) for a demo.    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_67.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_65.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_66.png)    

2. LZW expansion     

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_11/LZW_Expansion_Demo.mp4) for a demo.    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_68.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_69.png)    

**Tricky case**   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_70.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_71.png)    

3. LZW implementation details   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_72.png)    

4. LZW in the real world   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_73.png)    

### Data compression summary   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_74.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_11_75.png)    
