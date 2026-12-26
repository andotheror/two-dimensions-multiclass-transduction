# Two Dimensions Govern Agnostic Multiclass Transduction

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/two-dimensions-govern-agnostic-multiclass-transduction.html) | [DOI](https://doi.org/10.5281/zenodo.25622116)

What determines agnostic multiclass prediction error when a learner sees the other labels in a fixed population?

The paper characterizes the minimax excess error up to logarithmic factors through the DS and Natarajan dimensions, including for unbounded label spaces. It also gives risk-dependent bounds for arbitrary holdout sizes. For one uniformly hidden label among n examples, the rate up to logarithmic factors is min{1, D/n + √(N/n)}, where D is the DS dimension and N is the Natarajan dimension. The Natarajan dimension controls a square-root term due to label noise. A random reservation of visible labels turns the test point into a uniformly chosen member of a larger hidden block, linking the transductive rate to the one for agnostic multiclass PAC learning.

Keywords: transductive learning, agnostic multiclass classification, DS dimension, Natarajan dimension
