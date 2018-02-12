Two players play the following game with a nucleotide sequence of
length n = nA + nT + nC + nG , where nA, nT , nC , and nG are the
number of A,T,C, and G in the sequence. 

These sequences are composed by 4 nucleotides each, 
and each column belong to a single type of nucleotide.

At every turn a player may delete either one or two nucleotides, 
taking them from the same column or from different columns. 

The player who is left with a uni-nucleotide sequence of an arbitrary
length (i.e., the sequence containing only one of 4 possible
nucleotides) loses. Who will win?

Our solving strategy is started thinking at this situation as a sort of "four columns Pebble Game", in which every column is a nucleotide sequence. Here instead of having 2 piles of equal number of pebbles, we have 4, and the way of picking the "nucleotides/pebbles" is similar, because the players can choose to pick a single nucleotide or two nucleotides from a single column or from different ones. At the end, not as in Pebble Game, the player who is left with a uni-nucleotide column of any length loses. 
So trying to play at this game we saw that, if during the game, it develops a situation in which a column is fixed, the winning strategy (supposing that both players are playing "at their best") is keeping the other player with a multiple of 3 nucleotides.
But this strategy is not "universal" because, if the "fixed column" is modified, the rule of keeping the other player with a multiple of 3 nucleotides it's broken.
We also tried  to give a definition of winning and loosing combinations:

1) Winning Combo: is to lead the other player(supposing that both players are playing "at their best") to a lethal combination
2) Loosing Combo: is when one player is led to a situation in which whatever moves he/she tries to do(always supposing that both players are playing "at their best"), he/she cannot win, because the player is in front of a lethal combination

We found some lethal combinations. 
Here below some examples:
![](https://github.com/frasca17/4th-Assignment/blob/master/Example%20of%20lethal%20combinations.JPG?raw=true)

Although our effort we did not find a general analitic solution.


