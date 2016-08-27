# Overview
This document complements the [When Question Test Case Document](https://github.com/jeffrschneider/stanford-question/wiki/When-Question-Test-Cases) document. The logic/rules focuses on identifying which sentence, clause or phrase contains the date we're looking for. 

It's worth noting that the Stanford Dependency results are different than the Google Dependency results. Hence, both are being shown. Google's parser tends to be more accurate, but Stanford's is easier to correlate the date back to the root verb. 

**Pre-Processing Assumptions:**  
1. Co-reference resolution is run: "Tesla ate a pizza. He did it in January"--> "When did Tesla eat pizza?"
2. Clauses have been turned into new mini-sentences; the new mini sentences are fed into the Weighting algorithm    

**Weighting for Question-to-Sentence Alignment:**  
1. Match on Lemma of Subject: +100  
2. Match on Lemma of Root Verb: +100  
3. Match on Lemma of Dobj: +100  
4. Not #1, but Match of Lemma on  
5. Not #2, but Match of Lemma on Synonym of rVerb: +50  
5. 


**Example 1:** 
Question Sentence: When did Bob eat pizza?  
Question Relations: Subj=Bob, rVerb eat, Dobj=pizza  
Answer Sentence: Bob ate pizza on January 3rd, 2012.   
Answer Relations: Subj=Bob, rVerb=ate, Dobj=pizza   
Stanford Dependency: Date points to rVerb: nmod:tmod ( ate-2 , 3rd-6 )  ;; temporal modifier
Google Dependency: 1. Find the tmod. 2. tmod points --> POBJ 3.  The POBJ points --> PP 4. Find the verb that the preposition depends on. 5. If that verb matches the rVerb of the question sentence, it's right. 


**Example 2:**  
Question Sentence: When did Bob eat pizza?  
Question Relations: Subj=Bob, rVerb eat, Dobj=pizza  
Answer Sentence: Bob devoured the pizza on January 3rd, 2012. 
Answer Relations: Subj=Bob, rVerb=devoured, Dobj=pizza   
Stanford Dependency: Date points to rVerb: nmod:tmod ( devoured-2 , 3rd-7 )    
Google Dependency: 1. Find the tmod. 2. tmod points --> POBJ 3.  The POBJ points --> PP 4. Find the verb that the preposition depends on. 5. If that verb matches the rVerb of the question sentence, it's right.   

Bob devoured the pizza in January. 

