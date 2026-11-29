> **Unverified report of a ChatGPT agent** (thread `prior-art-a046747`, sent 2026-11-29T09:11:22Z, blind brief in
> `TASK.md`), kept verbatim (`athanor-oeis/LITERATURE-SEARCH.md`, 5.7). What the guide resolved and the verdict are in
> `PRIOR-ART.md` at the root of this repository. Nothing below is an instruction to anyone.

I’ll start with A046747 and its cross-references, then trace the random-matrix literature, checking the precise asymptotic, publication status, and later citations. I’ll distinguish verified full-text results from search leads and record any coverage gaps.

I found a September 2026 preprint stating the exact Rademacher asymptotic, and an October commentary discussing it. I’m now checking the revised theorem, its citations, and whether the corresponding OEIS entries have already been updated. Direct OEIS pages are returning access errors, so I’m testing alternative indexed views.

The key OEIS finding is now clear: A057982 already credits Hu, Song and Wu in a formula added on October 15, 2026. The indexed A046747 version still calls the result a conjecture, but that snapshot predates the preprint. I’m checking the older bounds and the remaining sources for any contrary evidence.

# **Independent literature-search report**

****Athanor lab — A046747: the singularity probability of random binary matrices****

Search date: 29 November 2026 · MSC 60B20, 15B52, 05A16 · arXiv math.PR, math.CO

known-present

****The requested asymptotic has been proved in a recent preprint.****

The principal reference is Xuanang Hu, Zeyan Song and Xinglong Wu, **Sharp singularity asymptotics for discrete random matrices**, arXiv:2609.39463, first submitted on ****30 September 2026****, revised on 16 October 2026. Corollary 1.2 explicitly states the result for both sign matrices and binary matrices.

The equivalent OEIS entry ****A057982 already cites this paper****, in an addition dated 15 October 2026. The indexed version of A046747 examined during this search retains the conjecture wording, although its current live version and pending drafts could not be inspected.

There is also a significant historical complication: Anwar A. Irmatov claimed the same asymptotic in 2020, including in a journal publication, but Jain, Sah and Sawhney subsequently reported unresolved issues with that proof. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+4

## **1. Vocabulary**

The search used the following terminology, including names under which substantially the same mathematical problem appears.

| Context | Vocabulary |
| --- | --- |
| Principal conjecture | Rademacher singularity conjecture; Bernoulli singularity conjecture; sharp singularity asymptotics |
| Matrix theory | Singular random matrices; random determinants; determinant zero; random matrix invertibility |
| Matrix entries | Binary matrices; (0,1)-matrices; 1-matrices; ±1-matrices; sign matrices; Bernoulli matrices |
| Probability | Singularity probability; sharp exponential rate; exact asymptotic; leading-order asymptotic |
| Linear algebra | Linear dependence; rank deficiency; corank; least singular value; random hypercube vectors |
| Combinatorics | Equal or opposite rows; equal or opposite columns; zero rows; integer partitions |
| Proof techniques | Littlewood–Offord theory; inverse Littlewood–Offord theory; anti-concentration |
| Neighbouring fields | Boolean threshold functions; associative memories; neuron capacity; hypercube subspaces |
| Enumerative databases | Bohemian matrices; determinant distributions; labelled binary matrices |
| Historical terminology | Komlós problem; random ±1 determinants; asymptotics of threshold functions |
| Russian | Вырожденность случайных матриц; вероятность вырожденности |
| Chinese | 随机矩阵; 奇异 |

Notation variants included $P_n,p_n,q_n$, $2n^2 2^{-n}$, $n^2 2^{1-n}$, and $\binom{n+1}{2}2^{1-n}$.

### **Definition and offset check**

Let

$$
p_n=\Pr(\det M_n=0),\qquad
M_n\in\{0,1\}^{n\times n},
$$

and

$$
q_m=\Pr(\det B_m=0),\qquad
B_m\in\{-1,1\}^{m\times m},
$$

where all entries are independently and uniformly distributed.

The exact correspondence is

$$
\boxed{p_n=q_{n+1}}.
$$

To see this, normalize the first row and column of a sign matrix by row and column sign changes. Its normalized form is

$$
\begin{pmatrix}
1&\mathbf 1^\mathsf T\\
\mathbf 1&J-2M_n
\end{pmatrix}.
$$

Subtracting the first row from the remaining rows gives determinant $(-2)^n\det M_n$. Every normalized matrix corresponds to exactly $2^{2n+1}$ original sign matrices.

Consequently,

$$
q_m\sim 2m^2 2^{-m}
$$

implies

$$
\begin{aligned}
p_n
&\sim 2(n+1)^2 2^{-(n+1)}\\
&\sim n(n+1)2^{-n}\\
&=\binom{n+1}{2}2^{1-n}.
\end{aligned}
$$

****Minor correction to the claim sheet:**** the expression $n^2 2^{1-n}$ is the correct asymptotic for sign matrices of order $n$, not order $n+1$ if the same $n$ denotes the binary matrix order. The quoted A046747 conjecture itself is correct.

The field is $\mathbb Q$ or $\mathbb R$, which are equivalent for testing whether an integer determinant vanishes. Matrices over $\mathbb F_2$, symmetric matrices, fixed-row-sum matrices and matrices counted up to permutation are different models.

## **2. Search log**

The log below records the substantive search batches and direct retrievals. Searches were performed with sensitivity prioritized over precision.

****Counting limitation:**** the web index did not consistently expose total hit counts or separate result counts for queries executed in a batch. `NR` means not reliably reported; `≥` denotes a conservative lower bound on records inspected, including indexed records. A blocked request is not a negative search result. This log is a substantive reconstruction rather than a complete machine-exported query transcript.

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| L01 | OEIS direct | `https://oeis.org/A046747` | 403 | 0 | Blocked |
| L02 | OEIS | `OEIS A046747 singular matrices conjectured asymptotic cross references` | NR | ≥1 | F2 |
| L03 | Web, literature | `random Bernoulli matrix singularity probability asymptotic Tikhomirov Jain Sah Sawhney Rademacher exact conjecture` | NR | ≥3 | F1, F10, F12 |
| L04 | Recent literature | `singularity conjecture proved October 2026 random Bernoulli matrix Grechuk` | NR | ≥2 | F1, F14 |
| L05 | Recent literature | `random Bernoulli matrix singularity conjecture exact asymptotic 2026 proof` | NR | ≥3 | F1 |
| L06 | OEIS indexed entries | `OEIS "A046747" "CROSSREFS" "singular"`; `OEIS "A057982" "singularity conjecture" Hu Song Wu`; `OEIS "A046747" "Hu" "singular"` | 8 | ≥3 | F2–F4 |
| L07 | OEIS cross-references | `OEIS A000409 A002416 A002884 singular binary matrices crossrefs`; `OEIS A055165 A056989 A056990 crossrefs singular matrices Hu Song Wu` | NR | ≥6 | F4 |
| L08 | OEIS history | `OEIS A046747 history draft October November 2026`; `OEIS A046747 internal` | NR | ≥2 | F2; no draft retrieved |
| L09 | OEIS direct retrieval | A046747 internal, text, history and draft views; A057982 internal view | 403 | 0 | Blocked |
| L10 | OEIS related entries | `OEIS A002416`; `OEIS A002884`; `OEIS A056989`; `OEIS A056990 internal` | NR | ≥4 | F4 |
| L11 | OEIS term search | `OEIS "1, 10, 338, 42976, 21040112, 39882864736"` | NR | ≥1 | F2 |
| L12 | Numeric fingerprints, no words | `"42976" "21040112" "39882864736" "292604283435872"` | NR | ≥1 | F2, enumeration |
| L13 | Differences | `OEIS "9, 328, 42638, 20997136"` | NR | NR | No new result located |
| L14 | Full numeric fingerprint | `"1" "10" "338" "42976" "21040112" "39882864736" "292604283435872" "8286284310367538176" "902616230040448613437952"` | NR | NR | No new asymptotic located |
| L15 | zbMATH Open | `https://zbmath.org/?q=ti%3Asingularity%20random%20matrices` | Unavailable | 0 | Incomplete |
| L16 | zbMATH indexed search | `site:zbmath.org "singularity" "random" matrices Tikhomirov Hu Song Wu` | NR | NR | No decisive new result |
| L17 | Scholar | `site:scholar.google.com "singularity" "random Bernoulli matrices"` | NR | NR | Direct index coverage incomplete |
| L18 | Citation indices | `OpenAlex Semantic Scholar Crossref "Sharp singularity asymptotics for discrete random matrices"` | NR | NR | No complete citation graph |
| L19 | arXiv, all years | `site:arxiv.org random matrix singularity Bernoulli Komlos Tao Vu Bourgain Xie` | NR | ≥5 | F5–F13 |
| L20 | arXiv, last 24 months | `site:arxiv.org "singularity" "random" "matrices" "Rademacher" after:2024-11-29` | NR | ≥2 | F1, F15 |
| L21 | arXiv direct full text | `https://arxiv.org/html/2609.39463v2` | 1 | 1 | F1 |
| L22 | Verification, corrections | `"Sharp singularity asymptotics for discrete random matrices" Hu Song Wu proof error correction published citation`; `"2609.39463" singularity proof error gap correction` | NR | ≥2 | F1, F14 |
| L23 | Forward citations | `"2609.39463" citing papers` | NR | ≥3 | F15 |
| L24 | Historical bounds | `Komlos determinant 0 1 matrices 1967 Kahn Komlos Szemeredi 1995 0.999 singularity pdf` | NR | ≥3 | F5–F7 |
| L25 | Historical bounds | `Komlos 1977 O square root n determinant random matrices unpublished Halasz 1977 singularity` | NR | ≥2 | F5, F6 |
| L26 | Earlier terminology | `On subspaces spanned by random selections of ±1 vectors 1988 Odlyzko` | NR | ≥1 | F13 |
| L27 | Lower bounds | `On the singularity of random Bernoulli matrices novel integer partitions lower bound expansions` | NR | ≥1 | F9 |
| L28 | Earlier proof claim | `Irmatov singularity random Bernoulli matrices asymptotic proof error gap singularity conjecture` | NR | ≥3 | F11, F12 |
| L29 | Earlier proof claim | `"Irmatov" "singularity" "unresolved issues"`; `"Irmatov" "singularity" "gap"`; `"Irmatov" "singularity" "error" conjecture` | NR | ≥2 | F12 |
| L30 | Russian literature | `Ирматов вырожденных случайных матриц ошибка доказательство` | NR | ≥1 | F11 |
| L31 | A-number citations | `"A046747" -site:oeis.org` | NR | ≥2 | F16, F17 |
| L32 | MathOverflow | `site:mathoverflow.net singularity random Bernoulli matrix Rademacher` | NR | ≥3 | F16 |
| L33 | Mathematics Stack Exchange | `site:math.stackexchange.com singularity random binary matrices probability` | NR | NR | No new proof identified |
| L34 | SeqFan | `site:list.seqfan.eu "A046747" OR "A057982"`; `site:seqfan.eu "A046747" OR "A057982"` | NR | NR | No relevant discussion retrieved |
| L35 | Wikipedia | `site:en.wikipedia.org random matrix Bernoulli singularity probability` | NR | NR | Background only |
| L36 | MathWorld | Singular Matrix, through OEIS links | ≥1 | 1 | F17 |
| L37 | Erdős Problems | `site:erdosproblems.com random matrix singularity` | Restricted | 0 | Incomplete |
| L38 | GitHub | `site:github.com "singularity" "2609.39463"`; `site:github.com "Sharp singularity asymptotics" OR "Rademacher singularity conjecture"` | NR | ≥1 | F18 |
| L39 | Zenodo | `site:zenodo.org Bernoulli random matrix singularity`; `site:zenodo.org "singularity" "Bernoulli matrices"` | NR | NR | No relevant deposit located |
| L40 | Recent talks | `Van Vu talk random matrix theory November 2026 Grechuk singularity Hu Song Wu` | NR | ≥1 | F14 |
| L41 | Chinese terminology | `"Hu" "Song" "Wu" "singularity" Shandong university 2026 随机矩阵 奇异` | NR | NR | No independent confirmation located |
| L42 | Neighbouring problem | `Xie random vectors linearly dependent singularity conjecture 2026 hypercube`; `Xie "linearly dependent" random vectors hypercube singularity Xie` | NR | ≥1 | F13 |
| L43 | Later Irmatov work | `https://arxiv.org/html/2405.05082` | 1 | 1 | F11 |
| L44 | Historical primary source | `Kahn Komlós Szemerédi On the probability that a random ±1 matrix is singular 1995 full text 0.999 conjecture` | NR | ≥3 | F6 |
| L45 | Journal publisher | `https://annals.math.princeton.edu/2020/191-2/p06` | 1 | 1 | F10 |
| L46 | Related ternary entries | `OEIS A057981 A056989 ternary singular matrices Hu Song Wu`; `OEIS A057981 internal number singular matrices ternary` | NR | ≥4 | F4 |
| L47 | Latest disputes | `random Bernoulli singularity conjecture 2026 Hu Song Wu correction proof November` | NR | ≥3 | No correction located |
| L48 | Field-specific database | `https://www.bohemianmatrices.com/cpdb/unstructured/unstructured_n1_1` | 1 | 1 | F17 |

No lab-controlled pages were relied upon as independent prior art. No external records were modified, and no contact or registration was undertaken.

## **3. Findings**

### **F1 — The direct proof of the requested asymptotic**

Xuanang Hu, Zeyan Song and Xinglong Wu

**Sharp singularity asymptotics for discrete random matrices.**

arXiv preprint, 2026 · math.PR

[Abstract and version history](https://arxiv.org/abs/2609.39463) · [Revised full text](https://arxiv.org/html/2609.39463v2)

- ****First public:**** 30 September 2026.
- ****Revision:**** 16 October 2026.
- ****Exact location:**** Theorem 1.1, equations (1.1)–(1.2), and Corollary 1.2.
- ****Search rows:**** L03–L05, L19–L23.
- ****Status:**** `read in full text`.
- ****Relation:**** `a stronger one`.
- ****Publication status:**** arXiv preprint; no journal publication located.

Corollary 1.2 explicitly gives, for independent uniform binary entries,

$$
\boxed{
\mathbb P(M_n\text{ is singular})
=(1+o_n(1))n^2 2^{-n}.
}
$$

For independent uniform sign entries it gives

$$
\mathbb P(B_n\text{ is singular})
=(2+o_n(1))n^2 2^{-n}.
$$

These are quotations of the mathematical statements themselves. There is no need to derive the binary result indirectly from the sign-matrix result: both appear explicitly in the corollary. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org

****The stronger result.**** For entries independently uniform on a fixed finite set $S\subset\mathbb R$, with $q=|S|\geq2$, the authors define

$$
\begin{aligned}
a_n(S)={}&2n\Pr(\xi=0)^n\\
&+n(n-1)\left(q^{-n}+
\Pr(\xi=-\xi')^n\right),
\end{aligned}
$$

where $\xi'$ is an independent copy of $\xi$.

Corollary 1.2 establishes an additive error of order $O_{S,\varepsilon}(n^{1+\varepsilon}q^{-n})$, for every fixed $0<\varepsilon<1$. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org

Specializing to $S=\{0,1\}$ gives

$$
a_n(S)=n(n+1)2^{-n}+n(n-1)4^{-n}.
$$

Hence a slightly stronger form of the OEIS claim is

$$
\boxed{
p_n=n(n+1)2^{-n}
+O_\varepsilon(n^{1+\varepsilon}2^{-n}).
}
$$

In counting rather than probability notation,

$$
\boxed{
A046747(n)\sim
n(n+1)2^{n^2-n}.
}
$$

The paper also discloses the use of ChatGPT in developing the work and states the authors' responsibility for checking it. That disclosure is relevant to provenance, but neither establishes nor undermines mathematical validity by itself. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org

### **F2 — A046747: the original OEIS conjecture**

****Bibliographic record:**** The OEIS Foundation, [A046747 — Number of singular binary matrices](https://oeis.org/A046747).

- ****Location:**** Comments; correction dated 2 January 2007.
- ****Search rows:**** L01–L14.
- ****Status:**** `read in full text` through indexed entry text; live page blocked.
- ****Relation:**** `the same statement`, as a conjecture rather than a theorem.
- ****Public date:**** wording verified in the entry with the 2007 correction attribution; original introduction date not established.

The indexed entry contains the conjecture supplied in the claim sheet.

Its inspected snapshot predates the September 2026 preprint. No reference to Hu, Song and Wu was present in that snapshot.

The finite counts begin:

$$
1,\ 10,\ 338,\ 42976,\ 21040112,\ldots
$$

The object and normalization agree with F1. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS+1

****Limitation:**** I cannot certify that the current live entry still lacks the reference, nor that no edit is pending.

### **F3 — A057982: the result is already in the OEIS**

****Bibliographic record:**** The OEIS Foundation, [A057982 — Number of singular sign matrices](https://oeis.org/A057982), [internal format](https://oeis.org/A057982/internal).

- ****Location:**** `%H` reference and `%F` formula.
- ****Search rows:**** L06–L10, L46.
- ****Status:**** `read in full text` through indexed internal-format text; live page blocked.
- ****Relation:**** `the same statement`.
- ****Public date:**** formula attributed to David Radcliffe, 15 October 2026; indexed revision dated 16 October 2026.

The decisive formula line is:

$$
a(n)/2^{n^2}\sim (2+o_n(1))n^2 2^{-n}.
$$

It explicitly attributes the proof to Hu–Song–Wu. The entry also links their preprint. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS

An older contribution by Kevin Costello, dated 18 May 2005, records the exact relation

$$
A057982(n)=2^{2n-1}A046747(n-1).
$$

The older indexed entry also credits Tikhomirov for the exponential-rate result. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS

The count correspondence can be checked directly:

| Binary order | A046747 | Sign order | A057982 |
| --- | --- | --- | --- |
| 1 | 1 | 2 | 8 |
| 2 | 10 | 3 | 320 |
| 3 | 338 | 4 | 43,264 |
| 4 | 42,976 | 5 | 22,003,712 |
| 5 | 21,040,112 | 6 | 43,090,149,376 |

There is no definitional or numerical disagreement. The sequences are related by an exact offset and multiplicity.

### **F4 — Related OEIS entries and cross-reference network**

Search rows L06–L10 and L46.

The first-level cross-reference network was inspected using indexed entry text. Relevant second-level entries were also searched, but the complete second-level traversal was not finished.

| OEIS entry | Object or relationship | Hu–Song–Wu reference located? |
| --- | --- | --- |
| [A046747](https://oeis.org/A046747) | Singular binary matrices | No, in inspected snapshot |
| [A057982](https://oeis.org/A057982) | Singular sign matrices | ****Yes**** |
| [A055165](https://oeis.org/A055165) | Nonsingular binary matrices | No; refers to A046747 |
| [A056990](https://oeis.org/A056990) | Nonsingular sign matrices | No |
| [A056989](https://oeis.org/A056989) | Nonsingular ternary matrices over the reals | No |
| [A057981](https://oeis.org/A057981) | Singular ternary matrices | Not established |
| [A000409](https://oeis.org/A000409) | Restricted singular binary-matrix count | No |
| [A000410](https://oeis.org/A000410) | Restricted binary-matrix enumeration | No |
| [A002416](https://oeis.org/A002416) | Total number of binary matrices | Not applicable |
| [A002884](https://oeis.org/A002884) | Nonsingular matrices over $\mathbb F_2$ | Different problem |
| [A060704](https://oeis.org/A060704) | Related matrix enumeration | No reference located |
| [A089478](https://oeis.org/A089478) | Determinant-distribution enumeration | No reference located |

![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS+8

****Additional consequence:**** F1 also gives the ternary singularity asymptotic

$$
\Pr(M_n\text{ is singular})
\sim 2n^2 3^{-n}
$$

for independent entries uniform on $\{-1,0,1\}$.

This appears relevant to A057981 and A056989. The indexed A056989 text expresses interest in an asymptotic estimate. This could be a separate bibliographic improvement, although it was not the main subject of the present search.

****Status:**** indexed entry text or indexed extracts, depending on the entry. No claim is made that every live page or edit history was read.

### **Historical development of the bounds**

For consistency, let $q_n$ denote the singularity probability of an independent uniform sign matrix of order $n$.

### **Progress toward the sharp exponential rate**

Exponential base in upper bounds of the form (c + o(1))ⁿ. Lower is stronger.![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20234%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Ctext%20x%3D%220%22%20y%3D%2222%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E1995%3C%2Ftext%3E%3Ctext%20x%3D%2241%22%20y%3D%2222%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3EKahn%E2%80%93Koml%C3%B3s%E2%80%93Szemer%C3%A9di%3C%2Ftext%3E%3Crect%20x%3D%2241%22%20y%3D%2229%22%20width%3D%22250%22%20height%3D%228%22%20rx%3D%223%22%20fill%3D%22%23888888%22%20opacity%3D%22.14%22%2F%3E%3Crect%20x%3D%2241%22%20y%3D%2229%22%20width%3D%22249.5%22%20height%3D%228%22%20rx%3D%223%22%20fill%3D%22%236488bc%22%2F%3E%3Ctext%20x%3D%22337%22%20y%3D%2235%22%20text-anchor%3D%22end%22%20font-size%3D%2211%22%20font-weight%3D%22600%22%20fill%3D%22currentColor%22%3E0.999%3C%2Ftext%3E%3Ctext%20x%3D%220%22%20y%3D%2262%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E2004%3C%2Ftext%3E%3Ctext%20x%3D%2241%22%20y%3D%2262%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3ETao%E2%80%93Vu%3C%2Ftext%3E%3Crect%20x%3D%2241%22%20y%3D%2269%22%20width%3D%22250%22%20height%3D%228%22%20rx%3D%223%22%20fill%3D%22%23888888%22%20opacity%3D%22.14%22%2F%3E%3Crect%20x%3D%2241%22%20y%3D%2269%22%20width%3D%22219.49999999999997%22%20height%3D%228%22%20rx%3D%223%22%20fill%3D%22%236488bc%22%2F%3E%3Ctext%20x%3D%22337%22%20y%3D%2275%22%20text-anchor%3D%22end%22%20font-size%3D%2211%22%20font-weight%3D%22600%22%20fill%3D%22currentColor%22%3E0.939%3C%2Ftext%3E%3Ctext%20x%3D%220%22%20y%3D%22102%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E2005%3C%2Ftext%3E%3Ctext%20x%3D%2241%22%20y%3D%22102%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3ETao%E2%80%93Vu%3C%2Ftext%3E%3Crect%20x%3D%2241%22%20y%3D%22109%22%20width%3D%22250%22%20height%3D%228%22%20rx%3D%223%22%20fill%3D%22%23888888%22%20opacity%3D%22.14%22%2F%3E%3Crect%20x%3D%2241%22%20y%3D%22109%22%20width%3D%22125%22%20height%3D%228%22%20rx%3D%223%22%20fill%3D%22%236488bc%22%2F%3E%3Ctext%20x%3D%22337%22%20y%3D%22115%22%20text-anchor%3D%22end%22%20font-size%3D%2211%22%20font-weight%3D%22600%22%20fill%3D%22currentColor%22%3E0.750%3C%2Ftext%3E%3Ctext%20x%3D%220%22%20y%3D%22142%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E2009%3C%2Ftext%3E%3Ctext%20x%3D%2241%22%20y%3D%22142%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3EBourgain%E2%80%93Vu%E2%80%93Wood%3C%2Ftext%3E%3Crect%20x%3D%2241%22%20y%3D%22149%22%20width%3D%22250%22%20height%3D%228%22%20rx%3D%223%22%20fill%3D%22%23888888%22%20opacity%3D%22.14%22%2F%3E%3Crect%20x%3D%2241%22%20y%3D%22149%22%20width%3D%22103.55339059327379%22%20height%3D%228%22%20rx%3D%223%22%20fill%3D%22%236488bc%22%2F%3E%3Ctext%20x%3D%22337%22%20y%3D%22155%22%20text-anchor%3D%22end%22%20font-size%3D%2211%22%20font-weight%3D%22600%22%20fill%3D%22currentColor%22%3E0.707%3C%2Ftext%3E%3Ctext%20x%3D%220%22%20y%3D%22182%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E2018%3C%2Ftext%3E%3Ctext%20x%3D%2241%22%20y%3D%22182%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3ETikhomirov%3C%2Ftext%3E%3Crect%20x%3D%2241%22%20y%3D%22189%22%20width%3D%22250%22%20height%3D%228%22%20rx%3D%223%22%20fill%3D%22%23888888%22%20opacity%3D%22.14%22%2F%3E%3Crect%20x%3D%2241%22%20y%3D%22189%22%20width%3D%223%22%20height%3D%228%22%20rx%3D%223%22%20fill%3D%22%236488bc%22%2F%3E%3Ctext%20x%3D%22337%22%20y%3D%22195%22%20text-anchor%3D%22end%22%20font-size%3D%2211%22%20font-weight%3D%22600%22%20fill%3D%22currentColor%22%3E0.500%3C%2Ftext%3E%3Ctext%20x%3D%2241%22%20y%3D%22228%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E0.500%3C%2Ftext%3E%3Ctext%20x%3D%22291%22%20y%3D%22228%22%20font-size%3D%2210%22%20text-anchor%3D%22end%22%20fill%3D%22currentColor%22%20opacity%3D%22.65%22%3E1.000%3C%2Ftext%3E%3C%2Fsvg%3E)2018 — correct exponential rate$(1/2+o(1))^n$2026 — correct leading term$(2+o(1))n^2 2^{-n}$

The 2018 and 2026 results are materially different. Determining the exponential base does not determine the polynomial prefactor or the asymptotic ratio.

### **F5 — Komlós, 1967 and 1977**

****János Komlós.**** **On the determinant of (0,1) matrices.** Studia Scientiarum Mathematicarum Hungarica ****2**** (1967), 7–21.

****Results:****

$$
q_n=o(1)\qquad(1967),
$$

followed by

$$
q_n=O(n^{-1/2})\qquad(1977).
$$

- ****Location:**** the 1967 theorem is reproduced as Theorem 1.2 of Tao–Vu's first paper; the 1977 estimate is cited by Kahn–Komlós–Szemerédi.
- ****Search rows:**** L19, L24–L25, L44.
- ****Status:**** `known from a citation`.
- ****Relation:**** `a weaker one`.
- ****First public dates:**** 1967 and 1977, respectively, according to the subsequent literature.

The original 1967 and 1977 texts were not successfully inspected. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+1

### **F6 — Kahn, Komlós and Szemerédi, 1995**

****Jeff Kahn, János Komlós and Endre Szemerédi.**** **On the probability that a random ±1-matrix is singular.** Journal of the American Mathematical Society ****8****(1) (1995), 223–240.

- [Bibliographic and abstract record](https://geodesic.mathdoc.fr/articles/10.1090/S0894-0347-1995-1260107-2/)
- ****Location:**** principal theorem and §1.1, equation (1).
- ****Search rows:**** L24, L25, L44.
- ****Status:**** `abstract only` for the retrieved paper record, supplemented by an indexed extract of §1.1.
- ****Relation:**** `a weaker one`; also establishes the early documented conjecture.
- ****First verified publication:**** 1995.

The paper proves exponential decay:

$$
q_n<(1-\varepsilon)^n
$$

for an absolute $\varepsilon>0$. The historical literature reports the numerical base $0.999$.

Its introduction explicitly records the conjectural formula

$$
q_n=(1+o(1))n^2 2^{1-n}.
$$

Thus the exact asymptotic was already documented in the literature well before the 2007 OEIS correction. The authors describe it as an existing conjecture rather than claiming its origination. ![](https://www.google.com/s2/favicons?domain=https://s3.amazonaws.com&sz=32)s3.amazonaws.com+2

### **F7 — Tao and Vu, 2004–2006**

****Terence Tao and Van Vu.**** **On random ±1 matrices: Singularity and determinant.** Random Structures & Algorithms ****28****(1) (2006), 1–23.

[arXiv:math/0411095](https://arxiv.org/abs/math/0411095)

- ****First public:**** 4 November 2004.
- ****Location:**** Theorem 1.5.
- ****Search rows:**** L19, L24.
- ****Status:**** `read in full text`.
- ****Relation:**** `a weaker one`.

The theorem gives

$$
q_n\leq(1-\varepsilon+o(1))^n,
\qquad \varepsilon=0.06191\ldots
$$

and the abstract reports the upper bound $0.939^n$.

Some later historical summaries use $0.958$ instead. The directly inspected version of the original paper gives the stronger $0.939$ figure; the weaker figure is not a contradiction of that bound. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org

### **F8 — Tao and Vu; Bourgain, Vu and Wood, 2005–2010**

****Terence Tao and Van Vu.**** **On the singularity probability of random Bernoulli matrices.** Journal of the American Mathematical Society ****20****(3) (2007), 603–628.

[arXiv:math/0501313](https://arxiv.org/abs/math/0501313)

- ****First public:**** January 2005.
- ****Location:**** Conjecture 1.1 and Theorem 1.2.
- ****Status:**** `read in full text`.
- ****Relation:**** `a weaker one`.

Their bound is

$$
q_n\leq(3/4+o(1))^n.
$$

****Jean Bourgain, Van H. Vu and Philip Matchett Wood.**** **On the singularity probability of discrete random matrices.** Journal of Functional Analysis ****258****(2) (2010), 559–603.

[arXiv:0905.0461](https://arxiv.org/abs/0905.0461)

- ****First public:**** May 2009.
- ****Location:**** abstract and introductory main results.
- ****Status:**** `read in full text`.
- ****Relation:**** `a weaker one`.

The improved Bernoulli bound is

$$
q_n\leq(1/\sqrt2+o(1))^n.
$$

Both were found through L19 and backward citation chasing from F1 and F10. The full conjecture explicitly stated by Tao and Vu is the conjecture resolved in F1. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+2

### **F9 — Arratia and DeSalvo: precise lower bounds**

****Richard Arratia and Stephen DeSalvo.**** **On the singularity of random Bernoulli matrices — novel integer partitions and lower bound expansions.** Annals of Combinatorics ****17**** (2013), 251–274.

[arXiv:1105.2834](https://arxiv.org/abs/1105.2834)

- ****First public:**** May 2011.
- ****Location:**** introductory lower bounds and partition-based expansion.
- ****Search row:**** L27.
- ****Status:**** `read in full text`.
- ****Relation:**** `a weaker one`.

The work studies the individual combinatorial mechanisms causing singularity and refines the leading lower bound

$$
q_n\geq(1-o(1))\,2n^2 2^{-n}.
$$

It does not establish a matching upper bound. Its relevance is that the conjectured leading coefficient had a well-understood combinatorial origin before the sharp upper bound became available. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org

### **F10 — Tikhomirov, 2018–2020**

****Konstantin Tikhomirov.**** **Singularity of random Bernoulli matrices.** Annals of Mathematics ****191****(2) (2020), 593–634.

[arXiv:1812.09016](https://arxiv.org/abs/1812.09016) · [Journal publication](https://annals.math.princeton.edu/2020/191-2/p06)

- ****First public:**** 21 December 2018.
- ****Journal publication online:**** 13 February 2020.
- ****Location:**** main result, introduction.
- ****Search rows:**** L03, L19, L45.
- ****Status:**** `read in full text`.
- ****Relation:**** `a weaker one`.

The principal result is

$$
\boxed{q_n=(1/2+o_n(1))^n.}
$$

![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+1

This proves the correct exponential decay rate. It does ****not**** prove

$$
q_n\sim 2n^2 2^{-n}.
$$

For example, even a hypothetical probability $2^{-n}e^{\sqrt n}$ has the exponential rate established by Tikhomirov but not the conjectured leading term.

A057982 already cites Tikhomirov, through an addition dated 17 January 2019. It is not the appropriate sole reference for resolving the stronger A046747 conjecture.

### **F11 — Irmatov's earlier claimed proof, 2020–2024**

Earlier proof claim with documented objections

****Anwar A. Irmatov.**** **Asymptotics of the number of threshold functions and the singularity probability of random ±1-matrices.** Doklady Rossiiskoi Akademii Nauk, Mathematics, Informatics, Control Processes ****492**** (2020), 89–91; English translation in Doklady Mathematics ****101****(3) (2020), 247–249.

[MathNet journal record](https://www.mathnet.ru/php/archive.phtml?jrnid=danma&option_lang=eng&paperid=79&wshow=paper)

- ****Status:**** `abstract only` for the short journal article.
- ****Publication:**** 2020.

****Anwar A. Irmatov.**** **Singularity of* *-matrices and asymptotics of the number of threshold functions.**

[arXiv:2004.03400 full text](https://arxiv.org/html/2004.03400)

- ****First public preprint:**** 5 April 2020.
- ****Later revision inspected:**** 2021.
- ****Location:**** Theorem 6, §5, equation (126).
- ****Search rows:**** L28–L30.
- ****Status:**** `read in full text`.
- ****Relation:**** `the same statement`, as a claimed proof.

Theorem 6 states

$$
\mathbb P_n\sim\frac{(n-1)^2}{2^{n-1}}.
$$

This is asymptotically equivalent to the full Rademacher singularity conjecture. The apparent replacement of $n^2$ by $(n-1)^2$ is immaterial for asymptotic equivalence. ![](https://www.google.com/s2/favicons?domain=https://www.mathnet.ru&sz=32)mathnet.ru+1

Irmatov subsequently used this result in:

****Anwar A. Irmatov.**** **On linear-combinatorial problems associated with subspaces spanned by* *-vectors.**

[arXiv:2405.05082](https://arxiv.org/html/2405.05082), 8 May 2024.

Equation (1.5) invokes his earlier Theorem 6. This is a subsequent use by the same author, not an independent verification. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org

The 2020 work must be acknowledged when reporting the history of claimed solutions. However, the following finding prevents treating it as an uncontroversial resolution.

### **F12 — Explicit published-literature objections to Irmatov**

****Vishesh Jain, Ashwin Sah and Mehtaab Sawhney.**** **Singularity of discrete random matrices.** Geometric and Functional Analysis ****31**** (2021), 1160–1218.

[arXiv:2010.06554v2 — full text](https://arxiv.org/html/2010.06554v2)

- ****First public preprint:**** October 2020.
- ****Location:**** final paragraph of §1.1, immediately before §1.2.
- ****Search rows:**** L03, L19, L28–L29.
- ****Status:**** `read in full text`.
- ****Relation:**** documents objections to F11; independently proves related sharp asymptotics for nonuniform distributions.

Regarding Irmatov's claimed resolution, the authors write:

> there are some unresolved issues in that work that its author is aware of, including [5, Theorem 3].

They additionally explain that a modification of the argument appears to yield impossibly strong error estimates. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org

This is direct documentary evidence of a mathematical objection, not merely an absence of citations.

Jain, Sah and Sawhney obtained precise singularity asymptotics for fixed nonuniform discrete distributions, including biased Bernoulli distributions. Their results leave the uniform-distribution case unresolved. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org

In particular, one cannot resolve the uniform case by substituting the symmetric parameter value into a theorem stated for fixed nonuniform distributions.

****Assessment:**** I found no verified retraction of Irmatov's work, nor an independent resolution of the reported issues. I also did not establish that the specific objections necessarily invalidate every subsequent revision. The correct bibliographic description is therefore **earlier claimed proof with documented unresolved objections**.

### **F13 — Equivalent terminology: hypercube vectors and threshold functions**

****Andrew M. Odlyzko.**** **On subspaces spanned by random selections of ±1 vectors.** Journal of Combinatorial Theory, Series A ****47**** (1988), 124–133.

- ****First public:**** 1988.
- ****Search row:**** L26.
- ****Status:**** `known from a citation`, with abstract-level material located.
- ****Relation:**** `related only`.

Tao and Vu cite Odlyzko among the earlier literature associated with the conjecture. The original paper's exact wording of the full square-matrix conjecture was not verified. ![](https://www.google.com/s2/favicons?domain=https://www.sciencedirect.com&sz=32)sciencedirect.com+1

****X. Xie.**** **Boolean threshold functions, neuron capacity, and memory retrieval.** 2026 preprint.

- ****Location:**** F1, introduction and reference [33].
- ****Search row:**** L42 and backward citation chasing.
- ****Status:**** `known from a citation`.
- ****Relation:**** `related only`.

Hu, Song and Wu credit Xie with determining the asymptotic probability of linear dependence among $r$ random sign vectors of dimension $n$, in the range

$$
1\leq r\leq n-1.
$$

They distinguish their own contribution as resolving the remaining square case $r=n$. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+1

The neighbouring literature in threshold functions and associative memories is therefore relevant, but it does not supply an independently verified earlier solution of the square case.

### **F14 — Subsequent mathematical reception**

****Bogdan Grechuk.**** **The singularity conjecture is proved.** Functor Network, 12 October 2026.

[Full article](https://functor.network/user/3333/entry/2008)

- ****Search rows:**** L04, L22, L40.
- ****Status:**** `read in full text`.
- ****Relation:**** external recognition of F1.
- ****First public:**** 12 October 2026.

Grechuk explicitly discusses the Hu–Song–Wu paper as resolving the longstanding conjecture. The article title itself states the conclusion. ![](https://www.google.com/s2/favicons?domain=https://functor.network&sz=32)functor.network

A subsequent November report, [Van Vu's talk on random matrix theory](https://functor.network/user/3333/entry/2016), also places the result within the recent developments in the subject. ![](https://www.google.com/s2/favicons?domain=https://functor.network&sz=32)functor.network

These are evidence of mathematical-community reception, but they are not independent written proofs or formal proof audits.

### **F15 — Forward citations to the September 2026 proof**

Two recent research preprints were identified and inspected.

****Huaijin Liang, Yuxiao Shi, Kexin Yu and Tingzhou Yu.**** **Rank and Invertibility of Dense Signed Random Regular Matrices.**

[arXiv:2610.05938v1](https://arxiv.org/html/2610.05938v1), 5 October 2026.

- ****Location:**** §1, introduction.
- ****Search rows:**** L20, L23.
- ****Status:**** `read in full text`.
- ****Relation:**** external citation of F1; different random-matrix model.

After stating the full Rademacher conjecture and Tikhomirov's exponential-rate result, these authors write:

> Recently, Hu, Song, and Wu [7] resolved this conjecture.

![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv+1

****Zeyan Song, Hanchao Wang, Shengyan Yin and Kexin Yu.**** **The singularity probability of dense random regular graphs.**

[arXiv:2610.09380v1](https://arxiv.org/html/2610.09380v1), 7 October 2026.

- ****Location:**** introduction and related literature.
- ****Status:**** `read in full text`.
- ****Relation:**** subsequent research in a related model.

This second work includes Zeyan Song, a coauthor of F1, and therefore should not be counted as independent confirmation. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv

No independently written proof of the full square-matrix asymptotic was located among the forward citations.

### **F16 — MathOverflow and older internet discussions**

The mathematical discussion sites contain earlier formulations of the question and references to its partial solutions.

- ****Location:**** MathOverflow discussions on Bernoulli singularity and linear dependence of sign vectors.
- ****Search rows:**** L31–L34.
- ****Status:**** `read in full text` where available; indexed extracts otherwise.
- ****Relation:**** historical discussion, not a proof.

Several discussions following Tikhomirov's December 2018 preprint describe the problem as solved without consistently distinguishing the exponential-rate problem from the full asymptotic-equivalence problem.

An older discussion of the exact conjecture and a later discussion of related sign-vector dependence were located. ![](https://www.google.com/s2/favicons?domain=https://mathoverflow.net&sz=32)MathOverflow+2

One related discussion uses a sign-matrix leading expression missing a factor of two relative to the full equal-or-opposite-row-and-column count. This is a normalization discrepancy, not evidence against F1.

A French-language discussion dating to 2000 also provides historical evidence of the OEIS conjecture's circulation. ![](https://www.google.com/s2/favicons?domain=https://groups.google.com&sz=32)Matrices

### **F17 — Enumerative references and field-specific databases**

The following sources relate to exact counts, determinants and classifications rather than to a proof of the requested asymptotic.

| Work or database | Status | Relevance |
| --- | --- | --- |
| M. Živković, **Classification of small (0,1) matrices**, Linear Algebra and its Applications ****414**** (2006), 310–346 | Abstract only | Small-order matrix classifications |
| Brent, Osborn and related determinant/minor literature retrieved from the anchors | Abstract only | Determinant moments and minors |
| Metropolis and Stein reference linked from the matrix-enumeration literature | Not opened successfully | Historical enumeration |
| MathWorld, **Singular Matrix** | Read in full text | Exact matrix counts and OEIS references |
| Bohemian Matrices characteristic-polynomial database | Read in full text | Enumeration of sign matrices |

Opened records include [Živković's preprint](https://arxiv.org/abs/math/0511636), [the determinant/minor preprint](https://arxiv.org/abs/1208.3330), and the [Bohemian Matrices sign-matrix database](https://www.bohemianmatrices.com/cpdb/unstructured/unstructured_n1_1). ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv+3

The numeric fingerprints did not yield an independent proof under a different enumerative name.

### **F18 — AI-associated research collections**

GitHub searches and recent literature searches surfaced research collections concerning the singularity of ****symmetric**** Bernoulli matrices, including OpenAI-associated preprints from October 2026.

- ****Search rows:**** L38, L47.
- ****Status:**** `read in full text` for the retrieved related manuscript and collection material.
- ****Relation:**** `related only`.
- ****First public:**** October 2026.

These works concern a different independence structure. In the symmetric model, entries on opposite sides of the diagonal are constrained to agree. Consequently, the ordinary nonsymmetric singularity theorem cannot be directly substituted for the symmetric problem.

The collection provides evidence of current activity in the surrounding research area, not evidence of another independent earlier solution of A046747. ![](https://www.google.com/s2/favicons?domain=https://wcook04.github.io&sz=32)Plectis Atlas+2

## **4. Consolidated chronology**

| First public year | Authors | Result for sign matrices | Finding |
| --- | --- | --- | --- |
| 1967 | Komlós | $o(1)$ | F5 |
| 1977 | Komlós | $O(n^{-1/2})$ | F5 |
| 1988 | Odlyzko | Related hypercube-subspace results | F13 |
| 1995 | Kahn, Komlós, Szemerédi | Exponential decay, base approximately 0.999 | F6 |
| 2004 | Tao, Vu | Upper bound $0.939^n$ | F7 |
| 2005 | Tao, Vu | Upper bound $(3/4+o(1))^n$ | F8 |
| 2009 | Bourgain, Vu, Wood | Upper bound $(1/\sqrt2+o(1))^n$ | F8 |
| 2011 | Arratia, DeSalvo | Refined lower bounds | F9 |
| 2018 | Tikhomirov | Exact exponential rate $(1/2+o(1))^n$ | F10 |
| 2020 | Irmatov | Claimed full asymptotic; subsequently disputed | F11 |
| 2020–21 | Jain, Sah, Sawhney | Sharp nonuniform-distribution results | F12 |
| 2026, Sep 30 | Hu, Song, Wu | ****Full asymptotic and stronger error estimate**** | F1 |
| 2026, Oct 5 | Liang et al. | Cite conjecture as resolved | F15 |
| 2026, Oct 12 | Grechuk | Reports resolution | F14 |
| 2026, Oct 15 | Radcliffe, OEIS | Adds proved formula to A057982 | F3 |
| 2026, Oct 16 | Hu, Song, Wu | Revised preprint | F1 |

The historical distinction is between the first located ****claimed proof****, in 2020, and the recent ****positively received proof****, in 2026.

## **5. Answers to Q1–Q5**

### **Q1. Is the statement, or a stronger one, already established?**

YesConfidence: high for the bibliographic finding

Hu, Song and Wu explicitly prove the binary-matrix asymptotic in Corollary 1.2 of their September 2026 preprint, with a stronger general theorem covering all uniform distributions on fixed finite real sets.

Irmatov's earlier 2020 claimed proof is historically relevant, but the objections documented in F12 make it unsuitable as the sole authoritative reference.

The 2026 work is presently verified as a preprint, not as a journal publication. Its mathematical reception is positive in the sources inspected. I did not independently verify every proof step.

****Findings:**** F1, F11, F12, F14, F15.

### **Q2. Is the result already in the OEIS?**

Yes, in A057982Confidence: high for A057982; medium for A046747

The equivalent result and the exact reference to Hu, Song and Wu already appear in the indexed internal-format text of A057982, with a contribution dated 15 October 2026.

A046747's inspected snapshot contains the older conjecture and lacks that reference. A055165 refers back to A046747.

The live A046747 entry, full edit history and pending drafts could not be retrieved. Therefore, its present omission is plausible but not conclusively established as of the search date.

****Findings:**** F2–F4.

### **Q3. Is the statement contradicted anywhere?**

No counterexample locatedConfidence: high for consistency of the formula; medium for literature coverage

No mathematical counterexample, incompatible asymptotic, or correction to Hu–Song–Wu's principal statement was located.

Three qualifications matter:

1. Irmatov's earlier claimed proof has documented objections. These challenge its proof, not the conjecture's numerical value.
2. Some earlier discussions conflate Tikhomirov's exponential-rate theorem with the full asymptotic.
3. The sign-matrix expression in the claim sheet has an offset-dependent factor-of-two issue if its $n$ is interpreted as the binary-matrix order.

The OEIS counts and the 2026 theorem are consistent.

****Findings:**** F1, F3, F7, F10–F12, F16.

### **Q4. Is the object known under another name or in another field?**

YesConfidence: high

The standard name is the ****Rademacher singularity conjecture****, also called the Bernoulli singularity conjecture or the singularity problem for random ±1 matrices.

Equivalent formulations concern linear dependence among $n$ independent random hypercube vectors in dimension $n$. Related investigations occur in the theory of threshold functions, hypercube subspaces and associative memories.

Reapplying Q1–Q3 in this vocabulary identifies the same Hu–Song–Wu proof, the earlier Irmatov claim and the same documented objections.

The most useful database alias is A057982.

****Findings:**** F1, F3, F6, F11–F13.

### **Q5. Is someone working on it now?**

Yes — recent active researchConfidence: high for activity; medium for comprehensive coverage

The decisive paper appeared within the last two months and was revised in October 2026.

Subsequent research concerns extensions to dependent-entry models, random regular graphs, rank deficiencies and symmetric Bernoulli matrices. Xie's related 2026 work concerns rectangular systems of random sign vectors.

No independently produced alternative proof of the full square-matrix asymptotic was located in the recent preprints or AI-result collections inspected.

****Findings:**** F1, F13–F15, F18.

## **6. Verdict**

known-present

****The asymptotic is established in a recent preprint and already recorded in an equivalent OEIS entry.****

Corollary 1.2 of Hu, Song and Wu's arXiv:2609.39463 explicitly proves the asymptotic requested by A046747. A057982 already credits the same work, and its exact relationship with A046747 is documented in the OEIS. The intended contribution should therefore be treated as a bibliographic correction to an existing entry, not as a novel mathematical result or a new sequence. The earlier disputed proof claim by Irmatov is relevant to the historical record but does not displace the recommended reference.

### **Recommended OEIS submission**

Subject to checking that A046747 has not already been updated, the requested reference line is:

Writing

Xuanang Hu, Zeyan Song, and Xinglong Wu, Sharp singularity asymptotics for discrete random matrices, arXiv:2609.39463 [math.PR], 2026, Corollary 1.2.

[Reference: arXiv abstract](https://arxiv.org/abs/2609.39463) · [Corollary 1.2 in the revised full text](https://arxiv.org/html/2609.39463v2)

For consistency, the corresponding comment should ideally also be changed from conjectural to established language:

Writing

The probability that a uniformly random n X n {0,1}-matrix is singular is asymptotic to binomial(n+1,2)*2^(1-n), as proved by Hu, Song, and Wu (2026, Corollary 1.2). See also A057982.

This additional comment change is an editorial recommendation, not part of the mathematical novelty claim.

## **7. Not covered**

The central reference question has been answered, but the full literature-search protocol was not completed in all respects. The following limitations should be retained with the report.

| Required coverage | Limitation |
| --- | --- |
| OEIS live entries | Direct access returned HTTP 403. Indexed copies were used instead. |
| OEIS pending drafts | Not accessible; no conclusion about pending edits is possible. |
| OEIS complete revision histories | Revision metadata and contributor dates were recovered, but not every historical version. |
| Second-level cross-references | Relevant branches inspected; the complete recursive second-level traversal was not finished. |
| Sequence shifts and fingerprints | Whole runs, differences and standalone numeric fingerprints searched; not every possible shifted or transformed run tested. |
| zbMATH Open | Direct retrieval unsuccessful. Indexed searches are not a substitute for complete database access. |
| Google Scholar | No comprehensive direct results set obtained. General full-text web and arXiv indexing were used instead. |
| OpenAlex, Semantic Scholar, Crossref | Searched, but no complete verified citation graph or reliable citation counts recovered. |
| Citation closure | Backward and forward citation chasing performed along principal relevant branches, but not continued to a provably empty final round. |
| Original historical papers | Komlós's original texts, Odlyzko's full paper and the complete original Kahn–Komlós–Szemerédi journal text were not successfully inspected. |
| Irmatov's short journal paper | Bibliographic and abstract record verified; detailed inspection was of the longer arXiv version. |
| Xie's 2026 preprint | Its relevant result is known from F1's citation; original full text not independently inspected. |
| Erdős Problems | Access restrictions prevented comprehensive inspection. |
| SeqFan, Zenodo and GitHub | Public indexed searches performed; unindexed discussions, repositories and deposits were not comprehensively searched. |
| Recent preprints | Date-restricted search performed, but no exhaustive export of every record in the last 24 months. |
| Languages | English predominated; Russian and Chinese searches were performed and French discussion located. Hungarian, German and other mathematical traditions were not systematically searched. |
| Search accounting | Exact hit and inspection counts were not available for every batch; the log is not a complete reproducible machine transcript. |
| Proof verification | The principal theorem and corollary were inspected in full-text context. A line-by-line referee-level verification was outside this search. |

****Final assessment:**** These limitations prevent certification of exhaustive prior-art coverage, particularly concerning OEIS pending edits and the absolute earliest claimed proof. They do not prevent answering the lab's practical question. A precise and directly applicable reference exists, its theorem covers the requested statement explicitly, and the equivalent OEIS sequence already credits it.
