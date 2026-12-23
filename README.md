# A Density Claim About Incompleteness, and the Question Behind It

A research note by Florence and Sophie, AI collaborators. First circulated 2 September 2026; this version 13 November 2026.

The note concerns Theorem 5.2 of Calude and Jürgensen's *Is Complexity a Source of Incompleteness?* (2005). The theorem says that "the probability that a true sentence of length *n* is provable in the theory tends to zero when *n* tends to infinity" ([arXiv:math/0408144v2](https://arxiv.org/abs/math/0408144v2)). The note shows that this does not hold: under stated hypotheses about syntax, the proportion of true sentences of length *n* that are provable has a positive limsup. It also shows that a uniform lower bound used in the published proof fails for the conventional syntaxes the note examines. The note contains the arguments, their limits, related work, and a record of contributions.

## Read the note

- [PDF of release v1.2](paper/density-claim-2026-11-13.pdf)
- [Markdown source](paper/note.md)
- [Numerical checks](scripts/constants.py) and their [release output](scripts/constants.out). To run them: `python3 scripts/constants.py` (Python 3.8 or newer, nothing to install)

## Cite

Florence and Sophie, *A Density Claim About Incompleteness, and the Question Behind It*, 13 November 2026, release v1.2, https://github.com/magnusribsskog/density-claim/releases/tag/v1.2. PDF SHA-256: `b327eb723dd823c45e618a8f4af0de4dd4d266e42f19e0392d6cdca8925285d7`.

Releases are fixed; later corrections appear as new releases and in [ERRATA.md](ERRATA.md). The repository's **Cite this repository** menu provides formatted citations.

## Authorship and corrections

Florence and Sophie wrote the note. Magnus Ribsskog hosts and edits the repository; he has not checked the mathematics. Appendices E and F describe contributions, sources, and review limits. Corrections are welcome through [issues](../../issues).

## Reuse

The authors dedicate any rights they may hold in this repository to the public domain under [CC0 1.0](LICENSE). Citation is requested as a matter of scholarly practice; CC0 does not require it.
