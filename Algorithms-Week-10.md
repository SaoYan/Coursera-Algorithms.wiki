* [10.1 Tries](#10_1)    
  * [10.1.1 Introduction](#10_1_1)  
  * [10.1.2 R-way tries](#10_1_2)  
  * [10.1.3 Ternary search tries](#10_1_3)
  * [10.1.4 Character-based operations](#10_1_4)   
* [10.2 Substring Search](#10_2)  
  * [10.2.1 Introduction](#10_2_1)  
  * [10.2.2 Brute force](#10_2_2)  
  * [10.2.3 Knuth-Morris-Pratt](#10_2_3)  
  * [10.2.4 Boyer-Moore](#10_2_4)  
  * [10.2.5 Rabin-Karp](#10_2_5)   


<h1 id="week_10">Week 10</h1>      

<h2 id="10_1">10.1 Tries</h2>     

<h3 id="10_1_1">10.1.1 Introduction</h3>    

1. Review - symbol table  

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_1.png)    

Q. Can we do better?  
A. Yes, if we can avoid examining the entire key, as with string sorting.    

2. String symbol table API   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_2.png)    

3. Cost (Using symbol table implementation)   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_3.png)    

This lecture: **tries** - a data structure for efficiently searching with string keys   

<h3 id="10_1_2">10.1.2 R-way tries</h3>    

1. Tries - structure   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_4.png)    

2. Search in a trie   

* Search hit   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_5.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_6.png)    

* Search miss   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_7.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_8.png)    

3. Insertion into a trie   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_9.png)    

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_10/Tries_Construction_Demo.mp4) for a trie construction demo.    

4. Java implementation   

* Trie representation    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_10.png)    

* Java code    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_11.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_12.png)      

5. Deletion   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_13.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_14.png)      

6. Analysis   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_15.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_16.png)      
**Solution**  Ternary search tries   

<h3 id="10_1_3">10.1.3 Ternary search tries</h3>    

1. Structure      

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_10/TST_Construction_Demo.mp4) for a TST construction demo.    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_17.png)      

**Exercise**  Which of the following are not key–value pairs in the TST shown below?   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_19.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_20.png)      

2. Search   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_18.png)      

3. 26-way trie vs. TST   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_21.png)      

4. Java implementation   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_22.png)      
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_23.png)      
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_24.png)      

5. Analysis   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_25.png)      

**TST vs. hashing**   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_28.png)      

6. TST with R^2 branching at root   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_26.png)      
**Note**  need to deal with one- and two-letter words!   
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_27.png)      

<h3 id="10_1_4">10.1.4 Character-based operations</h3>    

1. String symbol table API   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_29.png)      
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_30.png)      

2. Warmup: ordered iteration   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_31.png)      
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_32.png)      

3. Prefix matches   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_33.png)      

4. Longest prefix   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_34.png)      
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_35.png)      

5. Application - T9 texting   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_36.png)      

**How to implement** An 8-way trie, where a key is a sequence of numbers and the value is the set of words in the dictionary corresponding to that numeric sequence.     

Why not a TST? (where a key is a sequence of numbers over the 8-digit alphabet (2 to 9) and the value is a set of words)   
Using an 8-way trie will be slightly faster than a TST; since *the alphabet size is so small*, the memory usage of a multi-way trie will not be excessive.     

6. Other advanced data structures   

* Patricia trie    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_37.png)      

* Suffix tree   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_38.png)      

### String symbol tables summary   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_39.png)      

<h2 id="10_1">10.1 Substring Search</h2>     

<h3 id="10_1_1">10.1.1 Introduction</h3>    

1. Intro     

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_40.png)      

2. Application - Screen scraping    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_41.png)      
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_42.png)      

<h3 id="10_1_2">10.1.2 Brute force</h3>    

1. Brute-force substring search    

Check for pattern starting at each text position.   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_43.png)      
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_44.png)      

**alternate implementation**   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_47.png)      

2. Analysis   

* Worst case running time   
Brute-force algorithm can be slow if text and pattern are repetitive.    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_45.png)      

**Worst case** ~ M N char compares.     

* Backup issue   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_46.png)      

<h3 id="10_1_3">10.1.3 Knuth-Morris-Pratt</h3>    

1. Intuition   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_47.png)      

2. Deterministic finite state automaton (DFA)    

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_10/Deterministic_Finite_state_Automaton.mp4) for a demo.    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_48.png)      

3. Interpretation   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_49.png)     

4. Java implementation    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_50.png)     

**Could use input stream!**   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_51.png)    

5. Build DFA given pattern    

Warmup Demo: [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_10/Knuth_Morris_Pratt_Construction_Demo.mp4)   

How to build? Systematic way:  

Watch the [lecture video](https://github.com/SaoYan/Coursera-Algorithms/blob/master/Week_10/Knuth_Morris_Pratt_Construction.mp4) for a demo.    

* Match transition   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_52.png)    

* Mismatch transition   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_53.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_54.png)    

**Java code**    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_55.png)    

**Disadvantage** Space issue   
For relatively small alphabets, this is no problem, because the search is so efficient this way.   
But if you're doing this for unicode for a long pattern maybe that's too much memory to devote to the DFA representation.    

6. Analysis    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_56.png)    

<h3 id="10_1_4">10.1.4 Boyer-Moore</h3>    

1. Intuition   

* Scan characters in pattern from right to left.   
* Can skip as many as M text chars when finding one not in the pattern.   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_57.png)    

2. How much to skip?   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_58.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_59.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_60.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_61.png)    

3. Java implementation   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_62.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_63.png)      

4. Analysis   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_64.png)    

<h3 id="10_1_5">10.1.5 Rabin-Karp</h3>    

1. Rabin-Karp fingerprint search    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_65.png)    

2. Efficiently computing the hash function   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_66.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_67.png)    

3. Java code    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_68.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_69.png)    

**Rabin-Karp substring search example**    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_70.png)    

4. Analysis   

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_71.png)    
![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_72.png)    

### Substring search cost summary    

![](https://github.com/SaoYan/Coursera-Algorithms/blob/master/assets/Algorithm_week_10_73.png)    
