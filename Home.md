Welcome to the Online_Cache_Simulator wiki!

There's a dump of notes here.

William Kuszmaul1:54 PM

Encode operation: increment(a, b) and kill a

Want to encode it in terms of operations of the form:
(1) increment prefix [0, i), and then increment-all  by some amount k
(2) increment suffix [j, infty), and then increment-all by some amount k, and then kill j

Can encode with two messages:
increment prefix [0, b), and then increment all by 0
increment suffix [a, infty), ad then increment-all by-1, and then kill a

Bradley Kuszmaul2:16 PM
Zipfian: pick ith item with probability proportional to 1/i.
The actual probability is to pick the ith item with probability 1/(i log n)
n is the size of the uniform
Bradley Kuszmaul2:17 PM
1/(i ln n)
1/(i H(n))
Pick k between 1 and log n.
Bradley Kuszmaul2:18 PM
Then pick a number in [0, 2^k)