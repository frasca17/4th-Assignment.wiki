# Linking two words, one modification at a time

Our task is to write a code that, given a dictionary[*](#notes) of English words (we provide the repository with one: [words_alpha.txt](https://github.com/dwyl/english-words/blob/master/words_alpha.txt)), is able to modify one word (`first` in the code) into a second one (`last`). All the intermediate words in the pathway have to be contained in the dictionary too. 

Two kinds of approaches have been requested: a [simplified](https://github.com/frasca17/4th-Assignment/blob/master/SimplifiedEquivalentWords.py) one, in which the two words have to be linked by only substitutions of single letters at a time, and a [generalized](https://github.com/frasca17/4th-Assignment/blob/master/GeneralizedEquivalentWords.py) one, in which the linkage accepts also deletions and insertions.

We tried many approaches, some failing, some others too slow, until we got to know about Graphs and graph theory. Even if actually we are not expert about graph theory, we fully understood its potential in solving our problem [as a data structure](https://en.wikipedia.org/wiki/Graph_(abstract_data_type)). 

Very briefly, graphs are a system of _nodes_ that can be linked through _edges_ to many others. 
In our example, each word in the dictionary is a node that is linked to one other only if we can turn it into the other in a single step respecting the conditions of the tasks. Many linkages can be established from every single node. Once we are provided with the right tool for building a graph, it should also be able to navigate through it and so to provide some algorithms of its own for finding the best pathway in linking two nodes, and the game is won. Our chosen tool has been [NetworkX](https://networkx.github.io/) module.

At that point, the challenge had changed: we had now to build the graph in an efficient way that didn't need hours to be built. After a lot of struggle and discussions, also with other groups, we managed to make it through in a very smart way. We were trying to count every time for each couple an Edit or a Hamming distance, without thinking about the concepts that those distances relied on. We had to change our point of view. Let's analyze together our code to understand what we did[**](#notes).

### Protograph construction 
All the words linked one to each other have in common an ordered set of letters, and they might differ for a different letter in one position. So, for example, the word 'head' may be linked to the words 'read', 'heal' and 'held'. We reasoned about what they had in common: 'head' with 'read', for example, has in common the letters 'ead', with the letter in the first position changing. But 'head' could also be changed in another set of words changing always the letter in that position, and this with almost all the positions inside it. We decide so to represent the common and the varying parts together with '\*ead', 'h\*ad' and so on. These kinds of particles do actually reunite many different words around them, creating some groups that we named clusters. Take for instance, again, '\*ead'. It reunites the words in the dictionary 'head','read','lead','bead' and so on and so forth. With this mechanism, all the words linked by single substitutions in each position of 'head' can be clustered around all its possible particles. So, it's not just about single couples of words, but even very large clusters of words can be formed around that common structure with a single variable letter. Again, following the same logic, many different clusters can be built with all the words of the dictionary. The best way we found to create and store all the possible clusters was to build a dictionary (`protograph`), in which the keys would have been the clustering particles, and the values lists containing all the words fitting in the cluster. Let's analyze our clustering strategy. 

![Protograph Builder](https://github.com/frasca17/4th-Assignment/blob/master/Building%20protograph.PNG?raw=true) 

We take each word in the dictionary, and we build all possible clustering particles, putting them in a list that is initialized again for each following word (`clusters`). Then we iterate over the clustering particles (shortened as cp in the following lines). If the cp is not yet present in the protograph (as a key), we initialize it and we associate it to a list containing the word that created it (which will be the first one in the associated cluster). Supposing that the first word in the dictionary is 'head', we'll have created at the end of our first cycle 4 clusters containing 'head', each one associated with a different cp. Suppose now that the second word in the dictionary is 'heal'. It will generate again 4 cps, but one of them (hea*) will be already present in the protograph. In that case, we'll enter the associated if statement that just adds the word to the cluster associated with that cp. Now we have created 3 new clusters and updated an already existing one with the new word (such that we have the key 'hea*' in the protograph associated with the list ['head','heal']). This mechanism will create at the end all the possible clusters from all the words in the dictionary.

Now, it's not hard to imagine that many words do actually fit in more than one cluster. These words in common between various clusters will be the key for building the complete graph at the end of the following step.
This is the reason why this dictionary is called protograph: it creates a trace for all the edges that will link the nodes in the graph.

### Graph construction and finding the pathway.

Our protograph is now ready. The relevance of its structure is so massive that for building the complete graph from it two lines of code will be sufficient. 


***

## Notes

*The codes have been written to work with the provided dictionary, but easy enhancements can be done to adapt it to other kinds of dictionaries.

**Here is purposed the example of the generalized version, that anyway differs from the simplified version mainly for a broader combination of possible cluster names from single words. Another difference is that the protograph in the simplified version is formed starting from a smaller fraction of the original dictionary, the one containing only the words with the same length of `first` and `last`. Anyway, these differences are minimal and the rationale behind the codes can be applied in the same way to both of them.