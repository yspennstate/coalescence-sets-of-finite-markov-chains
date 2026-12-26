# Which sets of integers are coalescence sets of finite Markov chains?

Zenodo: [doi:10.5281/zenodo.25627066](https://doi.org/10.5281/zenodo.25627066) (all versions).

Yitzchak Shmalo

For an irreducible stochastic matrix P on a finite set, K(P) is the set of numbers of classes into which
the trajectories of a grand coupling of P can coalesce. Grimmett and Holmes asked whether K(P) can be
determined from P. The paper shows that a finite nonempty set of positive integers equals K(P) for some
irreducible P if and only if its least element divides all the others. It also shows that the sets obtained
from matrices with equal rows are the finite nonempty sets closed under taking divisors, using a theorem of
Luongo (arXiv:2612.29619), and that deciding whether k belongs to K(P) is NP-complete. A description of K(P)
for a given P remains open.

## Contents

- `paper.tex`: the paper.
- [`paper.pdf`](paper.pdf): the compiled paper.
- `check.py`: exact checks of the two examples and of the lemmas on random couplings.
- `check_output.txt`: its output.

## Running the check

The program needs Python 3 and no other package.

```
python check.py
```

An optional argument sets the random seed. The program first tests Lemmas 7 to 9 and Theorem 2(a) on 200 random
couplings with four to six states. It checks the example on four states in Section 3, which shows that the
necessary conditions of the paper are not sufficient. It then verifies the example with K(P) = {1, 3, 4} on twelve
states: the two doubly stochastic matrices have the property in Lemma 10, all entries of P are positive, the stated law is
invariant, and every nonempty proper set of states of mass 1/k with k at most 12 is a cylinder. All arithmetic
is exact. The program runs in under a minute and stops with an error if a check fails.
