# Prior art

The live [A046747](https://oeis.org/A046747), read 2026-11-13, records the conjecture and earlier references. Xuanang Hu, Zeyan Song and Xinglong Wu, *Sharp singularity asymptotics for discrete random matrices*, [arXiv:2609.39463v2](https://arxiv.org/abs/2609.39463), Corollary 1.2, state the required asymptotic. The lab's ChatGPT answer identified the missing reference; no new theorem is claimed.

## Literature search of 29 November 2026 (`athanor-oeis/LITERATURE-SEARCH.md`)

**Question.** Is the asymptotic conjectured in A046747 (singularity probability C(n+1,2) (1/2)^(n-1)) proved, by
whom, and which entries cite the proof? Sentinel (withheld from the agent): Hu, Song and Wu, arXiv:2609.39463, cited
in A057982.

**Passes.** (1) A ChatGPT agent, blind brief: `prior-art/2026-11-29-chatgpt/` (`REPORT.md` verbatim;
`IDENTIFIERS.md`: 33 identifiers, all resolve). It found the sentinel and where it is cited (its F1, F3). (2) The
guide: 10 queries, `prior-art/2026-11-29-guide/search-log.md`.

**Findings.** Read by the guide this morning: arXiv:2609.39463v2, formula (1.1) and Corollary 1.2; A057982 cites it,
A046747 (revision #67) does not. New from the agent, identifiers resolved by the guide, texts not opened (reports):
an earlier claimed proof of the same asymptotic, A. A. Irmatov, arXiv:2004.03400 (first version 5 Apr 2020), and
objections to it recorded in V. Jain, A. Sah and M. Sawhney, Singularity of discrete random matrices,
arXiv:2010.06554. The history of bounds as the agent gives it: Komlós (1967), Kahn, Komlós and Szemerédi (1995),
Tao and Vu, Bourgain, Vu and Wood, Tikhomirov (2020, the exponential rate). Left to Solve lists the conjecture as open
(page read 29 Nov 2026): the platform has not noticed the preprint.

**Verdict: `known-missing` for this entry** (`known-present` in the OEIS as a whole: A057982 has the reference).
The reference line stays as planned, in the form accepted in A057982. Our line cites Hu, Song and Wu only; Irmatov's
earlier claim is disputed in the literature and is not ours to add.

**Limits.** The preprint's proof was not checked by us and is not yet in a journal. Our task text gave the
equivalent form for sign matrices with a wrong factor (n^2 2^(1-n) "of order n + 1"); the agent noticed; the
correct form is N^2 2^(1-N) for order N = n + 1. The error was in the brief only.
