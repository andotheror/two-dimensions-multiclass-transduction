# Two Dimensions Govern Agnostic Multiclass Transduction

## Abstract

In transductive classification, an adversary fixes a labeled population, one label is hidden uniformly, and the learner sees all remaining labels. For binary classes, agnostic transductive and PAC learning have the same minimax rate. Whether this extends to multiclass learning was open, especially for unbounded label spaces where uniform convergence can fail.

We resolve the question up to logarithmic factors. For every multiclass class $\mathcal H$ with DS dimension $d_{\mathrm{DS}}$ and Natarajan dimension $d_{\mathrm{N}}$, the optimal agnostic transductive excess error satisfies

$$\widetilde\Theta\\!\left(\frac{d_{\mathrm{DS}}}{n}+\sqrt{\frac{d_{\mathrm{N}}}{n}}\right).$$

The result holds for arbitrary label spaces. The two terms are both necessary. A DS pseudo-cube gives the realizable $d_{\mathrm{DS}}/n$ obstruction, while a Natarajan cube with repeated points and fair labels gives the agnostic $\sqrt{d_{\mathrm{N}}/n}$ obstruction.

The upper bound uses a random-reservation principle. The learner deliberately ignores a constant fraction of the visible labels, which makes the true test point uniform in a large unseen block. We combine realizable compression, a label-space reduction, and inside-menu agnostic compression across this finite-population split. A new without-replacement multiplicative-weights lemma preserves the fast $d_{\mathrm{DS}}/n$ term. Consequently, agnostic multiclass PAC and transductive learning obey the same two-dimension law up to logarithmic factors.

## Main results

**Theorem (Two-dimension law for agnostic multiclass transduction).** Let $\epsilon^{\mathrm{tr}}_{\mathcal H}(n)$ denote the optimal agnostic transductive excess error at population size $n$. For every class $\mathcal H$ over an arbitrary label space,

$$c\min\\{1,\tfrac{d_{\mathrm{DS}}}{n}+\sqrt{\tfrac{d_{\mathrm{N}}}{n}}\\}\ \le\ \epsilon^{\mathrm{tr}}_{\mathcal H}(n)\ \le\ C\min\\{1,\tfrac{d_{\mathrm{DS}}\log^2(en)}{n}+\sqrt{\tfrac{d_{\mathrm{N}}\log^3(en)}{n}}\\}.$$

The label space may be infinite or uncountable. This answers the multiclass instance of the open question of Dughmi et al. (2025).

**Why this was not immediate.** PAC proofs average over independent samples, while transductive guarantees must hold for every fixed population. Empirical minimization over a finite reconstructed family can have constant leave-one-out error even when the family has only $n$ members. That instability is the obstacle the open problem names, and it is why the known agnostic PAC complexity $d_{\mathrm{DS}}/\varepsilon+d_{\mathrm{N}}/\varepsilon^2$ does not by itself produce a transductive learner.

**Random reservation.** Given the hidden index, the learner draws three disjoint random blocks from the $n-1$ visible examples and ignores every other visible label. Equivalently the blocks may be drawn first, after which the hidden index is uniform in their complement. Discarding information on purpose is what makes the single hidden label behave like a uniformly random point of a large unseen block, which delivers finite-population generalization without requiring leave-one-out stability.

**Without-replacement multiplicative weights.** The three-stage label-space reduction is adapted to a fixed population. The new ingredient is a menu lemma for sampling without replacement, with miss probability $O(\log|F|/n)$. Although examples arrive without replacement, the expected number of rewards earned by sampled experts stays constant, because each expert can newly cover only a disjoint part of the population. This is what preserves the fast $d_{\mathrm{DS}}/n$ term rather than degrading it.

**Both dimensions are necessary in the transductive model.** For the Natarajan term, repeat each shattered point and independently assign one of its two witness labels, so the hidden label is an independent fair bit while the best hypothesis picks each block majority after seeing the whole population. For the DS term, orient the coordinate fibers of a pseudo-cube. Every orientation has average outdegree proportional to the pseudo-cube dimension, even after the population is padded by repetitions.

## Scope

The result is information-theoretic. Like the underlying one-inclusion and compression constructions it need not be computationally efficient, and it does not give a black-box PAC-to-transductive reduction for arbitrary bounded losses. The remaining logarithmic gap comes from boosting weak learners into compression, enumerating reconstructed families, and inside-menu compression. Removing it may require a direct weighted orientation of the multiclass agnostic Hamming hypergraph.

## Keywords

multiclass learning, transductive learning, agnostic learning, DS dimension, Natarajan dimension, sample compression, one-inclusion graph, multiplicative weights, sampling without replacement, minimax rates

## Files

- `main_old_2026-08-10.pdf`, the paper as first published, with its OpenTimestamps proof `main_old_2026-08-10.pdf.ots`.
- `main.pdf`, the current version.
- source: `iclr2027_conference.bst`, `iclr2027_conference.sty`, `main.tex`, `references.bib`.
- also: `main.bbl`.
