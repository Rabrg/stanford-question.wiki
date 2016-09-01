# Document existing logic
### Building the tags
1. Loop through all sentences in the dataset
2. Loop through all of the Google NER tagged words in the sentence that have the tag of **ORGANIZATION** or **PERSON**
3. For each **ORGANIZATION** or **PERSON** tag obtain more (specific) tags with DBPedia and Google Knowledge Graph
4. Loop through all **POS** tags in the sentence looking for **NOUN**s
5. For each **NOUN** tag create NER tags using WordNet's hypernyms

# Document future logic (improvements)
I don't think the statistical approach, at least how it's currently being done, is the best approach, but I don't have an
alternative right now.

I think it could be benefecial if Google Knowledge Graph & DBPedia were reran on all of the nouns in a sentence. Google's needs to be
reran on NER tags as well because it bugged out and produced the same set of incorrect tags for dozens of sentences.


# Estimate # hours for future logic
Rerunning the tags is easy, it'll just take coputation time. Probably like 3-4 hours if doing all nouns.

Since I'm not sure how to improve the statistical approach/replace it with a better alternative I don't have a time on that.