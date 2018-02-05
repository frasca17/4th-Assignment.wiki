# Linking two words, one modification at a time

Our task was to write a code that, given a dictionary* of English words (we provide the repository with one: [words_alpha.txt](https://github.com/dwyl/english-words/blob/master/words_alpha.txt)), was able to modify one word (`first` in the code) into a second one (`last`). All the intermediate words in the pathway had to be contained in the dictionary too. 

Two kinds of approach have been requested: a simplified one, in which the two words have to be linked by only substitutions of single letters at a time, and a general one, in which the linkage accepts also deletions and insertions.

We tried many approaches, some failing, some others too slow, until we got to know about Graphs and graph theory. Even if actually we are not expert about graph theory, we fully understood it's potential in solving our problem [as a data structure](https://en.wikipedia.org/wiki/Graph_(abstract_data_type)). 

Very briefly, graphs are a system of _nodes_ that can be linked through _edges_ to many others. 
In our example, each word in the dictionary is a node that is linked to one other only if we can turn it into the other in a single step respecting the conditions of the tasks. Many linkages can be established from every single node. Once we are provided with the right tool for building a graph, it should also be able to navigate through it and so to provide some algorithms of its own for finding the best pathway in linking two nodes, and the game is won. Our chosen tool has been [NetworkX](https://networkx.github.io/) module.


