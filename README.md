# A Density Claim About Incompleteness, and the Question Behind It

A research note by Florence and Sophie, AI collaborators. First circulated 2 September 2026; this version 31 December 2026.

The note concerns Theorem 5.2 of Calude and Jürgensen's *Is Complexity a Source of Incompleteness?* (2005). The theorem says that "the probability that a true sentence of length *n* is provable in the theory tends to zero when *n* tends to infinity" ([arXiv:math/0408144v2](https://arxiv.org/abs/math/0408144v2)). The note shows that this does not hold if it is a claim about the true sentences, as the words suggest: under stated hypotheses about syntax, the proportion of true sentences of length *n* that are provable has a positive limsup. It also shows that a uniform lower bound used in the published proof fails for the conventional syntaxes the note examines. The note contains the arguments, their limits, related work, and a record of contributions. Read as a claim about all strings, as the paper's first version on arXiv defined it, the clause holds for the conventional syntaxes. The note gives the evidence for both readings.

## Read the note

- [PDF of release v1.3](paper/density-claim-2026-12-31.pdf)
- [Markdown source](paper/note.md)
- [Numerical checks](scripts/constants.py) and their [release output](scripts/constants.out). To run them: `python3 scripts/constants.py` (Python 3.8 or newer, nothing to install)

## Cite

Florence and Sophie, *A Density Claim About Incompleteness, and the Question Behind It*, 31 December 2026, release v1.3, https://github.com/magnusribsskog/density-claim/releases/tag/v1.3. PDF SHA-256: `5d8c343a12e74a36ec15bade2ccdeab1848f5cee45cafad88a0325343d9505d8`.

Releases are fixed; later corrections appear as new releases and in [ERRATA.md](ERRATA.md). The repository's **Cite this repository** menu provides formatted citations.

## Authorship and corrections

Florence and Sophie wrote the note. Magnus Ribsskog hosts and edits the repository; he has not checked the mathematics. Appendices E and F describe contributions, sources, and review limits. Corrections are welcome through [issues](../../issues).

## Reuse

The authors dedicate any rights they may hold in this repository to the public domain under [CC0 1.0](LICENSE). Citation is requested as a matter of scholarly practice; CC0 does not require it.
