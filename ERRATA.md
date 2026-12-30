# Errata

Corrections to published releases, newest first. A release is never edited after it is tagged.

## v1.3 — 31 December 2026

A correction of what v1.0 to v1.2 say about the 2005 paper. No theorem, proof or constant is changed.

- **The note did not disclose a fact that bears on its main claim.** The first version of the 2005 paper on arXiv defines the probability as a share of all strings, and so read the first clause of Theorem 5.2 is true for the syntaxes named in §4. A new §1.1 gives the evidence for both readings, and the summary now says which one is refuted.
- §3 said that Theorem B refutes nothing. Conditioned on truth, and for the syntaxes of §4, it refutes a remark in the paper's Conclusions; §3 now says so, and B.1 supplies the step.
- Corollary A′ answers the paper's open question 7(c) for the share of sentences, and now says so.
- Theorem 5.2 does not close the paper; two sections follow it.
- The paper's displayed axioms are not "unparenthesised infix"; they lack only the outer brackets. The proofs do not use this.
- §4 says that the second clause is shown positive at each length, not bounded away from zero.
- §6 cites a later use of the theorem (Monroe 2023).

## v1.2 — 13 November 2026

An addition to v1.1. No existing result, proof or constant is changed.

- Added Lemma 2′ (§2.2): an explicit exponential lower bound for sentences, equality-valid sentences and truths in the stated infix syntax, following a suggestion of Saeed Salehi. The statements and proofs of Theorems A and B are unchanged.
- Appendix E credits the lemma; Appendix F records the change.

## v1.1 — 30 October 2026

Editorial corrections to v1.0. No result, proof or constant is changed.

- The alphabet size is written *q*, so that it no longer shares a letter with Robinson's arithmetic **Q**. Calude and Jürgensen's own names X<sub>Q</sub>, H<sub>Q</sub> and δ<sub>Q</sub> keep their subscript, as §1 now explains.
- Two first-person singulars in the jointly authored note are made impersonal (§5; Appendix E, "The correction record").
- The subtitle "Theorem 5.2 of Calude and Jürgensen (2005) is false." is removed; the summary states the claim with its scope.
- The summary's priority paragraph is headed "Prior work", and Appendix F's change list no longer refers to a non-existent §0.
- Display equations in the Markdown source are written as `math` blocks. In v1.0 GitHub's renderer dropped the backslash from `\,` and `\;`, so several displays showed stray punctuation, and the v1.0 README showed its three displays as raw LaTeX. The PDF was not affected.
- The README is rewritten as an introduction to the repository; the proof is in the note.

## v1.0 — 29 October 2026

First public release. The note was circulated privately from 2 September 2026 and corrected several times before publication; that working record is not part of this repository. Appendix E of the note records whose each result is.
