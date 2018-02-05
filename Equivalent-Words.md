# Linking two words, one modification at a time

Our task was to write a code that, given a dictionary* of English words (we provide the repository with one: [words_alpha.txt](https://github.com/dwyl/english-words/blob/master/words_alpha.txt)), was able to modify one word (`first` in the code) into a second one (`last`). All the intermediate words in the pathway had to be contained in the dictionary too. 

Two kinds of approach have been requested: a [simplified](https://github.com/frasca17/4th-Assignment/blob/master/SimplifiedEquivalentWords.py) one, in which the two words have to be linked by only substitutions of single letters at a time, and a general one, in which the linkage accepts also deletions and insertions.

We tried many approaches, some failing, some others too slow, until we got to know about Graphs and graph theory. Even if actually we are not expert about graph theory, we fully understood its potential in solving our problem [as a data structure](https://en.wikipedia.org/wiki/Graph_(abstract_data_type)). 

Very briefly, graphs are a system of _nodes_ that can be linked through _edges_ to many others. 
In our example, each word in the dictionary is a node that is linked to one other only if we can turn it into the other in a single step respecting the conditions of the tasks. Many linkages can be established from every single node. Once we are provided with the right tool for building a graph, it should also be able to navigate through it and so to provide some algorithms of its own for finding the best pathway in linking two nodes, and the game is won. Our chosen tool has been [NetworkX](https://networkx.github.io/) module.

At that point, the challenge had changed: we had now to build the graph in an efficient way that didn't need hours to be built. After a lot of struggle and discussions, also with other groups, we managed to make it through in a very smart way. We were trying to count every time for each couple an Edit or a Hamming distance, without thinking about the concepts that those distances relied on. We had to change our point of view. Let's analyze together our code to understand what we did**.

### Protograph construction 
All the words linked one to each other have in common a set of letters with a different one in a certain position, or. It's not just about couples of words, but even very large clusters of words can be formed around that common structure with a single variable letter. Again, following the same logic, many different clusters can be built, with all the words of the dictionary. In the following step, we build up a dictionary in which all the possible clusters are collected inside lists associated, as a value, to a key = to the common part of the words contained.

Now, it's not hard to imagine that many words do actually fit in more than one cluster.
These words in common between various clusters will be the key for building the complete graph at the end of the following step.
This is the reason why this dictionary is called protograph: it creates a trace for all the edges that will link the nodes in the graph.

### Graph construction and finding the pathway.




***


*The codes have been written to work with the provided dictionary, but easy changements can be done to adapt it to other kinds of dictionaries.

**Here is purposed the example of the generalized version, that anyway differs from the simplified version for a broader combination of possible cluster names from single words. Another difference is that the protograph in the simplified version is formed starting from a smaller fraction of the original dictionary, the one containing only the words with the same length of `first` and `last`. Anyway, these differences are minimal and the rationale behind the codes can be applied in the same way to both of them.