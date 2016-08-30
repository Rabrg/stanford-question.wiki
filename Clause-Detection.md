# Current logic
1. Loop through sentence's dependencies
2. Build a list of all dependencies with a relation of **NSUBJ** (each **NSUBJ** will create a new subsentence)
3. Loop through the **NSUBJ** dependencies
4. Create a key-ordered map of word indices and the word (automatically orders the words in the subsentence)
5. Add the **NSUBJ** dependency to the map
6. Loop through all dependencies in the sentence
7. If the relationship is not **CONJ** or **PARATAXIS**, the relationship is not in the **IGNORE_RELATIONS** list, and the dependency has relationship with a word already in the map, add the **gov** and **dep** words to the map
8. If the relationship is **CONJ** or **PARATAXIS**, and the **dep** of the dependency is in word map, loop through all dependencies looking for a dependency with the relationship of **CC* for **CONJ** or **DEP** for **PARATAXIS**
9. If the relationship matches and the **gov** index of the **CC** or **DEP** dependency match the **gov** index of the **CONJ** or **PARATAXIS** add the dependency to a list of "exception" dependencies (so dependencies related to the exceptions are not added to the map)
10. Go to 6 until the size of the map does not change
11. Add all exceptions to the map
12. Use **String.join** to create a string from the word in the map and do additional cleanup such as capitalizing the first word and adding ending punctuation.

# Improvements
Create additional sentences with **CONJ** and **CC**, not just **NSUBJ**. For example, this is needed to get the last part of "Bell, a telecommunication company, which is based in Los Angeles, makes and distributes electronic, computer and building products."

# Estimated time required for improvements
Probably a couple of hours