# Verification certificate

## Claim

Hu, Song and Wu's Corollary 1.2 gives the singularity asymptotic conjectured in A046747.

## Evidence

| What | Path | Author and date | Coverage | Result |
|---|---|---|---|---|
| Producer | Lab answer, provenance in README | ChatGPT, 2026-11-12; reviewed by Claude Code | Reference identification | Matches |
| Independent source check | [Preprint Corollary 1.2](https://arxiv.org/html/2609.39463) | OpenAI Codex, 2026-11-13 | Uniform binary matrices and asymptotic | Matches |

Both checks read the same source; no code or data are shared.

## Replayed for this repository

2026-11-13, macOS local workstation: opened the arXiv abstract and full text and compared Corollary 1.2 with the live entry. The ratio of the two displayed leading terms is n/(n+1), which tends to 1.

## Not covered

The preprint's own proof and the OEIS terms were not reverified. The source is a preprint.

## Guide's independent check

29 November 2026, the lab's guide (Claude), on the lab's server. Source read: arXiv:2609.39463v2 (submitted
30 Sep 2026, version 2 of 16 Oct 2026; PDF SHA-256 1324bc09...).

- Formula (1.1) defines a_n(S) = 2n P(xi = 0)^n + n(n-1)(q^-n + P(xi = -xi')^n) for entries uniform on a set S of q
  reals. Corollary 1.2: "P(M_n is singular) = a_n(S) + O(n^(1+eps) q^-n) = (1 + o(1)) a_n(S)" and, in its last line,
  "For independent uniform {0, 1} entries, the corresponding formula is P(M_n is singular) = (1 + o_n(1)) n^2 2^-n."
- Checked by the guide: for S = {0, 1}, a_n(S) = 2n 2^-n + n(n-1)(2^-n + 4^-n) = n(n+1) 2^-n + n(n-1) 4^-n, and the
  entry's conjectured value C(n+1, 2) (1/2)^(n-1) is n(n+1) 2^-n: the two agree up to a factor 1 + o(1), so the
  corollary is the entry's conjecture. The probability is a(n)/2^(n^2).
- The live entry A046747 (revision #67 of 2 Jul 2026) still says "is conjectured to be asymptotic to" and does not
  cite the preprint; neither does A055165. The companion entry for (-1, 1)-matrices, A057982, cites it since
  Oct 2026 (the link line, "See Corollary 1.2", and David Radcliffe's formula line "proved by Hu-Song-Wu").
- Not checked by the guide: the preprint's proof. It is a preprint, not a refereed paper; the line to be added
  says so.


## Verdict

complete — the source was read and matches.
