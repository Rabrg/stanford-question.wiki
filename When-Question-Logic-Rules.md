# Overview
This document complements the [When Question Test Case Document](https://github.com/jeffrschneider/stanford-question/wiki/When-Question-Test-Cases) document. The logic/rules focuses on identifying which sentence, clause or phrase contains the date we're looking for. 

**Case 1: Matches on Subj and Dobj, lemma match on rVerb**  
Question Sentence: When did Bob eat pizza?  
Question Relations: Subj=Bob, rVerb eat, Dobj=pizza  
Answer Sentence: Bob ate pizza on January 3rd, 2012.   
Answer Relations: Subj=Bob, rVerb=ate, Dobj=pizza   
Stanford Dependency: Date points to rVerb: nmod:tmod ( ate-2 , 3rd-6 )  ;; temporal modifier
Google Dependency: 1. Find the tmod. 2. It will likely point at a Prepositional Object (or POBJ) 3.  The POBJ will point at a Preposition (PP) 4. Find the verb that the preposition depends on. 5. If that verb matches the rVerb of the question sentence, it's right. 


**Case 2: Matches on Subj and Dobj, lemma+synonym match on rVerb**  
Question Sentence: When did Bob eat pizza?  
Question Relations: Subj=Bob, rVerb eat, Dobj=pizza  
Answer Sentence: Bob devoured the pizza on January 3rd, 2012. 
Answer Relations: Subj=Bob, rVerb=devoured, Dobj=pizza 
Temporal Modifier: Date points to rVerb: nmod:tmod ( devoured-2 , 3rd-7 )  



