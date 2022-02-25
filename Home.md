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