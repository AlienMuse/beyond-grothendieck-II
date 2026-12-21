<p align="center">
  <a href="https://doi.org/10.5281/zenodo.25453332"><img src="assets/banner.png" alt="Beyond Grothendieck II, The geometry of mathematical agency: the order of the possible and the price of decision. Seven glass cells: PART II, AGENCY, d(R); THE OBJECT, RESIDUAL, R ⊆ P; UNKNOWN, UP-SET, U ⊆ P; THEOREM, CERTIFICATE, L_U ∪ H_U; THEOREM, SEPARATION, 5^r extensions, 2r vs 3r; THEOREM, PRICE, without maximality, ≥ C(n+1, ⌈n/2⌉); CERTIFICATE, WORD, a_1 ⋯ a_r" width="100%"></a>
</p>

<p align="center">
  <a href="https://doi.org/10.5281/zenodo.25453332"><img src="https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25453332-1E5A88?style=flat" alt="DOI 10.5281/zenodo.25453332"></a>
  <a href="https://hexagonmath.org/abs/2612.05029"><img src="https://img.shields.io/badge/Hexagon-2612.05029-1E5A88?style=flat" alt="Hexagon 2612.05029"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/paper-CC%20BY%204.0-0A131E?style=flat" alt="Paper: CC BY 4.0"></a>
  <a href="LICENSE-CODE"><img src="https://img.shields.io/badge/code-Apache%202.0-0A131E?style=flat" alt="Code: Apache 2.0"></a>
  <img src="https://img.shields.io/badge/version-1.0.0-536372?style=flat" alt="Version 1.0.0">
  <img src="https://img.shields.io/badge/preprint-December%202026-536372?style=flat" alt="Preprint, December 2026">
  <img src="https://img.shields.io/badge/pages-62-536372?style=flat" alt="62 pages">
  <img src="https://img.shields.io/badge/series-Beyond%20Grothendieck%20II%20of%20III-1E5A88?style=flat" alt="Beyond Grothendieck II of III">
  <a href="https://orcid.org/0009-0000-8718-222X"><img src="https://img.shields.io/badge/ORCID-0009--0000--8718--222X-A6CE39?style=flat" alt="ORCID 0009-0000-8718-222X"></a>
  <a href="https://wisemotif.ai"><img src="https://img.shields.io/badge/WiseMotif.ai-AI--native%20research-0A131E?style=flat" alt="WiseMotif.ai"></a>
  <br>
  <b>English</b> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <b><a href="paper/Beyond-Grothendieck-II.pdf">Read the paper</a></b> (0.5 MiB, 62 pages) ·
  <a href="https://doi.org/10.5281/zenodo.25453332">Zenodo</a> ·
  <a href="SHA256SUMS">Checksums</a>
</p>

<p align="center">
  The trilogy: <a href="https://github.com/AlienMuse/beyond-grothendieck-I">Part I — The generation of mathematical language</a> · <a href="paper/Beyond-Grothendieck-II.pdf">Part II — The geometry of mathematical agency</a> · <a href="https://github.com/AlienMuse/beyond-grothendieck-III">Part III — The possibility of a common world</a>
</p>

# Beyond Grothendieck II

***Beyond Grothendieck II. The geometry of mathematical agency: the order of the possible and the price of decision***

Vincent Liu · [WiseMotif.ai](https://wisemotif.ai) · Version 1.0.0 · December 2026 · doi:[10.5281/zenodo.25453332](https://doi.org/10.5281/zenodo.25453332)

A research paper of the GAI-MUA programme of WiseMotif.ai.

## Abstract

A proof records one route to a conclusion; it does not record what the investigation would have cost had the answer fallen otherwise. We give a finite theory of that missing record. Let $P$ be the ordered set of proper meet-irreducible models of a finite implicational theory. A maximal conservative extension of the theory by one predicate is specified by an unknown up-set $U \subseteq P$, and a point query at $p \in P$ asks whether $p \in U$. After any consistent transcript of answers, the surviving possibilities are in bijection with the up-sets of an induced residual order $R \subseteq P$, and this bijection extends to an isomorphism of the cubical complexes whose cells record simultaneous changes. The optimal worst-case number $d(R)$ of further queries therefore depends only on $R$ and satisfies the exact recursion $d(R) = 1 + \min_{p \in R} \max\{d(R \setminus {\uparrow}p),\ d(R \setminus {\downarrow}p)\}$, with $d(\varnothing) = 0$. On $r$ disjoint four-point chains there are $5^r$ maximal extensions; each admits a certificate of at most $2r$ answers, whereas identification requires $3r$ queries in the worst case. Without maximality, at least $\binom{n+1}{\lceil n/2\rceil}$ interventions may be necessary on a Boolean base with $n \ge 2$ letters, while $\lvert L\rvert - 1$ always suffice for a lattice $L$ of old models, even when every consequence of every old premise is known. For finite deterministic systems we characterize the coarsest state partition preserving all future observations, with a distinguishing word as certificate. These results yield criteria by which an artificial investigator's choice of experiments, its decision to stop and its decision to forget can be challenged by proof.

## What this is

This repository holds one paper of the trilogy *Beyond Grothendieck*, version 1.0.0: Part II, *The geometry of mathematical agency: the order of the possible and the price of decision*. The three papers are the volumes of one work; each part takes from the earlier ones only the results it names, and recalls them where they are first needed. Together they answer three questions that structural unity leaves open: how a language acquires a new primitive; what an investigation costs; and whether several observers, whose vocabularies change, are entitled to a common world.

**Part I — The generation of mathematical language.** Grothendieck's structural method classifies structures once a vocabulary is available; it leaves unasked how the language of a problem is itself acquired. Part I isolates the first half of that question for finite implicational theories. Knowing the consequences of every old premise need not determine the consequences of a newly introduced predicate: the example that opens the paper exhibits this. For an implicational theory with model family $\mathcal{F}$ and a finite set $H$ of new predicates, the proper meet-irreducible models form an order $P = P(c)$. The maximal, that is extremal, conservative extensions by $H$ correspond bijectively to the increasing maps $\lambda\colon P \to \mathcal{P}(H)$; the models of the extension are the intersections of the sets $p \cup \lambda(p)$, and their number is $j(P)^{\lvert H\rvert}$, where $j(P)$ is the number of order ideals of $P$ (Theorem 1.1, proved in §3.5). Every conservative extension admits a canonical maximal strengthening $d^\sharp$, whose hidden answers are read from the envelope $U^\sharp(F) = \bigcap_{p \in P,\ F \subseteq p} U(p)$, the empty intersection being $H$; its answers on all old inputs agree with those of the original extension exactly when $U = U^\sharp$ (§3.7). When the condition holds the strengthening can still delete models; when it fails, a new implication with only old premises and a new conclusion becomes visible. The paper then asks which predicates a language must acquire before every further maximal addition can be defined by conjunction: a minimal solution names precisely the complements of principal ideals in $P$ that no old conjunction defines, at most $\lvert P\rvert$ new predicates suffice, and the supports of a minimal solution are unique up to permutation, even when exponentially many supports are missing (Theorem 7.5). Generative depth $D_r(s) = \log_2 \lvert \mathcal{R}_r(s)\rvert$ counts the observations reachable from a state $s$ in at most $r$ permitted moves; the expressive deficit $\Delta(c) = j(P) - \lvert\mathcal{F}\rvert$ is the number of one-letter extremal extensions in which the new letter is not a conjunction of old letters.

**Part II — The geometry of mathematical agency.** A proof records one route to a conclusion; it does not record what the investigation would have cost had the answer fallen otherwise. Part II gives a finite theory of that record. A maximal conservative extension of a finite implicational theory by one predicate is specified by an unknown up-set $U \subseteq P$ of the order of proper meet-irreducible models; the point query at $p \in P$ asks whether $p \in U$. After any consistent transcript of answers, with positive answers $Y$ and negative answers $N$, the surviving possibilities are the up-sets of the residual order $R = P \setminus ({\uparrow}Y \cup {\downarrow}N)$, and the bijection extends to an isomorphism of the cubical complexes whose cells record simultaneous changes (Theorem 4.5). The optimal worst-case number $d(R)$ of further queries therefore depends only on $R$ and satisfies the exact recursion $d(R) = 1 + \min_{p \in R} \max\{d(R \setminus {\uparrow}p),\ d(R \setminus {\downarrow}p)\}$, with $d(\varnothing) = 0$ (Theorem 6.1). Certifying a proposed answer and identifying it can cost very differently: for a proposed answer $U$ the minimal positive and maximal negative points determine the certificate $L_U \cup H_U$ (Theorem 6.3). On $r$ disjoint four-point chains there are $5^r$ maximal extensions; each admits a certificate of at most $2r$ answers, whereas identification requires $3r$ queries in the worst case (§13). Without maximality, at least $\binom{n+1}{\lceil n/2\rceil}$ interventions may be necessary on a Boolean base with $n \ge 2$ letters, while $\lvert L\rvert - 1$ always suffice for a lattice $L$ of old models, even when every consequence of every old premise is known (§6; Theorem 12.5). For finite deterministic systems the paper characterizes the coarsest state partition preserving all future observations, with a distinguishing word $a_1 \cdots a_r$ as certificate (Theorem 8.2, Corollary 8.3).

**Part III — The possibility of a common world.** Three observers may each verify every comparison they are able to make and still share no assignment; and even when a common assignment exists, a choice made before the next question is known may have no continuation answering it. Part III studies when observers are entitled to speak of a common world as their questions change. A challenge $e\colon s \to t$ carries a relation $R_e$ of admissible continuations and is chosen after the current assignment is fixed; the operator $\Phi(X)_s = \{g \in G_s : \forall e\colon s \to t\ \exists g' \in X_t,\ (g, g') \in R_e\}$.

The reconstruction operator $C$ replaces the separate ranges of the observations at $s$ by the assignments realizing them, $C_s X_s = \bigcap_i p_{si}^{-1}(p_{si}(X_s))$. The exact iteration and its reconstructed version agree at every step from every saturated input if and only if $\Phi$ preserves saturated families, equivalently $C\Phi C = \Phi C$ (Theorem 1.1); the first discrepancy can occur at any prescribed step (Theorem 6.4). The paper characterizes the existence of a least exact refinement of the observations, and four points already suffice for its failure (Theorem 6.5). For prescribed assertions, those shared by every admissible design are exactly the intersections of the prescribed sets together with the singletons $\{a\}$ for which $a$ is separated from every other point by the prescribed assertions — the compulsory assertions $\mathcal{H}(\mathcal{B})$ (Theorem 6.7). For the even-weight class $E_n^0 = \{x \in \mathbb{F}_2^n : \sum_i x_i = 0\}$, the least number $r_3(E_n^0)$ of auxiliary bits in a width-three representation satisfies $r_3(E_n^0) \ge \lceil n/2 \rceil$ for $n \ge 6$, with $r_3(E_6^0) = 3$ and $r_3(E_7^0) = 4$, whereas for ternary affine equations the minimum equals $n - 3$ for every $n \ge 3$ (§15, Theorem 15.6; §10, Theorem 10.3). Finally, for presheaves on a small category, a new probe adds no distinguishing power beyond a given family of probes if and only if it is a retract of one of them (Theorem 14.5).

## What the trilogy does and does not claim

The mathematical results of the three parts are proved in full. A subset is also checked by a proof assistant or by finite enumeration, and the appendices record what was checked and the limits of the check. The trilogy is explicit about the extent of its claims.

- **The objects are finite.** The three parts study finite implicational theories and their closure systems, finite orders and up-set lattices, finite safety games, and finite categories with their presheaves. Appendix B of Part I states exactly what survives when the alphabet is infinite and what fails.
- **No arithmetic conjecture is proved, and no foundational status is claimed.** Nothing in the trilogy bears on the truth of an arithmetic conjecture; the formal targets discussed in §5 of Part I and §1 of Part II are material for a mathematical comparison of statements. The work is “not a rival to schemes or to toposes, and nothing below is a foundation for either” (Part I, §1).
- **A philosophical sentence is asserted no more strongly than the theorem cited for it permits.** The trilogy keeps a three-tier discipline: a theorem with all hypotheses stated, a conditional statement whose hypothesis is named, or an explicit conjecture. Two mathematical conjectures close Part III (Conjectures 15.1 and 15.7); a philosophical conjecture about further intelligibility is stated in §16 of Part III, used in no proof and in no formal declaration. The philosophical claims are conditional on the theorems cited for them.
- **The computational checks are domain-limited.** The enumerations accompany the papers and are stated with their domains; the text says of its tests that they “do not establish any statement beyond their stated domains”, and it does not present a result as formalised unless the correspondence with the text is complete.
- **No physical claim is drawn.** The hidden-coordinate construction of Part III supplies no measurement of an extra dimension, and no claim is made that a stronger oracle is physically realisable.

## The architecture of the three parts

<p align="center">
  <img src="assets/flow.png" alt="Three columns, one per part. Part I, Language: L ⊔ H, P → 𝒫(H), d♯ and D_r(s). Part II, Agency: R ⊆ P, U ⊆ P, d(R). Part III, Common world: three reports, Φ and C, CΦC = ΦC. Arrows: generates inside a column, prices from I to II, compares from II to III. The column of Part II is highlighted" width="100%">
</p>

The figure reads from left to right. Three columns, one per part. In each column the question produces the object that answers it (the vertical arrow, *generates*). Part II prices the experiments of Part I (*prices*), and Part III compares observers whose vocabularies change (*compares*). The column of this paper is highlighted.

- **Part I — Language.** An old theory $L$ is extended by new predicates $H$; the object is the order $P$ of proper meet-irreducible models and the increasing maps $\lambda\colon P \to \mathcal{P}(H)$; the result is the extremal extensions, the canonical maximal strengthening $d^\sharp$ and generative depth.
- **Part II — Agency.** An investigator queries the residual order $R$; the unknown up-set $U \subseteq P$ is certified by $L_U \cup H_U$; the result is the exact minimax recursion $d(R)$, $5^r$ extensions with a $2r$ certificate against $3r$ queries, and the distinguishing word $a_1 \cdots a_r$.
- **Part III — Common world.** Observers verify every comparison they are able to make and still share no assignment; a challenge is chosen after the assignment is fixed and reconstruction $C$ acts from componentwise ranges; the result is the criterion $C\Phi C = \Phi C$, the compulsory assertions $\mathcal{H}(\mathcal{B})$, and the auxiliary bits $r_3(E_n^0) \ge \lceil n/2 \rceil$ for $n \ge 6$.

## The architecture of this part

Part II is fourteen sections and five appendices. The sections are taken in order.

**The question (§1).** A proof records one route to a conclusion; it does not record what the investigation would have cost had the answer fallen otherwise. The introduction places the investigator inside the theory: the possible extensions classified in Part I become the states of a decision problem, an experiment is priced, and the record of past answers is tested for whether it can support the next decision. §1.2 gives the overview: the residual order after a consistent record, the recursion for $d(R)$, the gap between certifying and identifying, and the cost of losing maximality.

**From mathematical being to mathematical becoming (§2).** The point of intervention; a reconstruction of the finite base; a hierarchy with specified witnesses; the impossibility of free information.

**Foundations as objects of comparison (§3).** Three equivalent tests (Theorem 3.1); separation of distinct trees (Proposition 3.2); elimination with sharing (Proposition 3.3).

**The geometry of mathematical possibilities (§4).** Local and global dimensions (Theorem 4.2); shortest paths and the median (Theorem 4.4); the residual order (Theorem 4.5): after any consistent transcript the surviving possibilities are in bijection with the up-sets of $R$, and the bijection extends to an isomorphism of the cubical complexes whose cells record simultaneous changes.

**Logic as a system of generation (§5).** Exactness of propagation (Theorem 5.1); positive and negative tests (Theorem 5.3); exactly when order propagation suffices (Proposition 5.4).

**Autonomous discovery and the choice of a question (§6).** The minimax recursion (Theorem 6.1): for the empty order $d(\varnothing) = 0$, and for nonempty $R$, $d(R) = 1 + \min_{p \in R} \max\{d(R \setminus {\uparrow}p),\ d(R \setminus {\downarrow}p)\}$; chains and independent questions (Proposition 6.2); a forced certificate (Theorem 6.3): for a proposed answer $U$ the minimal positive and maximal negative points determine the certificate $L_U \cup H_U$; two layers (Corollary 6.4); interventions without maximality — on a Boolean base with $n \ge 2$ letters at least $\binom{n+1}{\lceil n/2\rceil}$ interventions may be necessary, while $\lvert L\rvert - 1$ always suffice for a lattice $L$ of old models; a limit on stronger questions (Theorem 6.8).

**A common principle of generation (§7).** Universal observation (Theorem 7.1); essential tests (Proposition 7.2); no adaptive saving for coset tests (Proposition 7.5); independent composition (Theorem 7.6).

**Recursive evolution and the memory of an investigator (§8).** The least sufficient state (Theorem 8.2); shortest objections (Corollary 8.3): the coarsest state partition preserving all future observations, with a distinguishing word as certificate; memory for arbitrary fact interventions (Theorem 8.4); fair revision (Theorem 8.6); sufficient memory for individual withdrawal (Proposition 8.7).

**An architecture for mathematical inquiry (§9).** UMIA, the research architecture proposed for an artificial investigator: its layers and records; composition of certificates (Theorem 9.2); supported declarations (Proposition 9.3). Appendix D fixes its scope: it is a proposed research architecture, and the mathematical content is confined to the definitions, proofs and examples it indicates.

**Five research centres and a common experiment (§10).** Residual graph (Theorem 10.2); contraction and separation (Proposition 10.3); an individual certificate for a partition (Theorem 10.4); exact one-failure redundancy (Proposition 10.5).

**How to evaluate a change of mathematical practice (§11).** Weighted inquiry (Theorem 11.1); the levels L1–L6 are declarations of ambition, not a sequence of logical implications.

**Three directions for the mathematics of mathematics (§12).** A finite theory space (Theorem 12.1); nonempty partial assignments (Theorem 12.2); a first moment formula (Proposition 12.3); the cost of losing maximality (Theorem 12.5); a complete recursive state (Theorem 12.7).

**An executable investigation (§13).** The pilot: the census on three-letter bases is run before the decision computation; the intervention computation generates its own families. On $r$ disjoint four-point chains there are $5^r$ maximal extensions, each with a certificate of at most $2r$ answers, whereas identification requires $3r$ queries. The Lean fragment (Lean 4.35.0, only explicit import Std, namespace Research) has nine declarations — extremes, bounds, conflict_iff, two_completions, sound, term_model, substitute, same_next, necessary — and #print axioms reports no axiom dependencies for any of them (Appendix C).

**Conclusion and appendices.** §14: the change of question. Appendix A: the Boolean cube without a search program. Appendix B: reproducibility and boundary tests — the supplied programs use integer masks only for the small universes documented in the tables, and the Lean declarations are independent of the data files. Appendix C: the formal fragment in Lean. Appendix D: terminology and scope. Appendix E: terms and abbreviations.

| At&nbsp;a&nbsp;glance | Beyond Grothendieck II |
|---|---|
| Length | 62 pages, fourteen sections and five appendices |
| Subject | the optimal worst-case cost of an investigation on a finite order of possibilities |
| Central&nbsp;objects | the residual order $R$, the unknown up-set $U \subseteq P$, the minimax depth $d(R)$, the certificate $L_U \cup H_U$ |
| Main&nbsp;results | the residual order (Theorem 4.5), the minimax recursion (Theorem 6.1), the forced certificate (Theorem 6.3), the separation $5^r$, $3r$, $2r$ (§13), the cost of losing maximality (Theorem 12.5) |
| MSC&nbsp;2020 | 06A15, 68Q32 (primary), 03B35, 68V15 (secondary) |
| Record | doi:[10.5281/zenodo.25453332](https://doi.org/10.5281/zenodo.25453332) |

## The figure of the banner

The banner is a design of the release, not a figure of the paper: seven glass cells on the aurora of the programme, each stating one object or theorem of the part and nothing else. Centre: PART II · AGENCY, $d(R)$. Around it, clockwise from the top: THE OBJECT · RESIDUAL, $R \subseteq P$; UNKNOWN · UP-SET, $U \subseteq P$; THEOREM · CERTIFICATE, $L_U \cup H_U$; THEOREM · SEPARATION, $5^r$ extensions, $2r$ vs $3r$; THEOREM · PRICE, without maximality, $\ge \binom{n+1}{\lceil n/2\rceil}$; CERTIFICATE · WORD, $a_1 \cdots a_r$. The left block carries the series, the title, the subtitle, the author, the version and the DOI. The banner carries no claim that the paper does not make.

## Contents of the repository

Every file of the repository. The directories generated by Git, the caches of Python and the seal file itself are not listed.

| Path | Contents |
|---|---|
| [`paper/Beyond-Grothendieck-II.pdf`](paper/Beyond-Grothendieck-II.pdf) | the paper, as deposited at Zenodo, byte for byte; 62 pages, 0.5 MiB |
| `README.md, README.zh-CN.md` | the English and the Chinese README, with the same sections and the same links |
| [`assets/banner.png`](assets/banner.png) | the banner, 7200 × 2700: seven glass cells on the aurora of the programme |
| [`assets/flow.png`](assets/flow.png) | the flow figure of the trilogy, 3200 × 1800, the column of this paper highlighted |
| [`assets/social-preview.png`](assets/social-preview.png) | the social preview, 1280 × 640 |
| [`CITATION.cff`](CITATION.cff) | the citation record of the paper |
| [`LICENSE`](LICENSE) | the licence of the text, CC BY 4.0 |
| [`LICENSE-CODE`](LICENSE-CODE) | the licence of the code of this repository, tools/verify_seal.py, Apache License 2.0 |
| [`NOTICE`](NOTICE) | the licences, the attribution and the use of AI |
| [`SHA256SUMS`](SHA256SUMS) | the SHA-256 of the PDF |
| [`SEAL-v1.0.0.sha256`](SEAL-v1.0.0.sha256) | the seal: the SHA-256 of every file of the repository |
| [`tools/verify_seal.py`](tools/verify_seal.py) | the verifier of the seal, Python 3 |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) | the templates for an erratum and for a question (English) |

The LaTeX source is not kept in this repository; this repository distributes the text as the PDF deposited at Zenodo. The other two papers are in [`beyond-grothendieck-I`](https://github.com/AlienMuse/beyond-grothendieck-I) and [`beyond-grothendieck-III`](https://github.com/AlienMuse/beyond-grothendieck-III), each with its own README, banner and figure.

## How to verify

The paper: open [`paper/Beyond-Grothendieck-II.pdf`](paper/Beyond-Grothendieck-II.pdf). It is the file deposited at Zenodo, byte for byte, and its SHA-256 is in [`SHA256SUMS`](SHA256SUMS):

```sh
sha256sum -c SHA256SUMS                                   # Linux and macOS
certutil -hashfile paper/Beyond-Grothendieck-II.pdf SHA256  # Windows
```

The paper proves its statements in full. Appendix C records the formal fragment in Lean (Lean 4.35.0, only explicit import Std, namespace Research): nine declarations, for which #print axioms reports no axiom dependencies. Appendix B records the reproducibility and boundary tests, including the integer masks, which are limited to the small universes documented in the tables. The tests are domain-limited: they do not establish any statement beyond their stated domains.

The release: every file of the repository, with its SHA-256, is listed in [`SEAL-v1.0.0.sha256`](SEAL-v1.0.0.sha256). From the repository root, with Python 3:

```sh
python tools/verify_seal.py
```

It prints `seal check: PASS (15 files)` when the tree is the sealed one; any missing, changed or new file is reported and the exit code is 1. The seal was written when the repository was built and is rechecked before the repositories are exchanged; the PDF has SHA-256 `a45527ec845a56eef9728c25b4520fc9b03a76fb793872ef0dae65170d01db7d`.

## Citation

```bibtex
@misc{Liu2026BeyondGrothendieckII,
  author    = {Liu, Vincent},
  title     = {Beyond Grothendieck II. The geometry of mathematical agency: the order of the possible and the price of decision},
  year      = {2026},
  version   = {1.0.0},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25453332},
  url       = {https://doi.org/10.5281/zenodo.25453332}
}
```

The other parts carry their own DOIs: Part I doi:[10.5281/zenodo.25453319](https://doi.org/10.5281/zenodo.25453319) · Part III doi:[10.5281/zenodo.25453334](https://doi.org/10.5281/zenodo.25453334). The machine-readable record is [`CITATION.cff`](CITATION.cff).

## Authorship and the use of AI

WiseMotif.ai is an AI-native company, and the research reported here was carried out throughout with AI assistance, including the GAI-MUA engine for reasoning and the discovery of mathematical structure, for search and for formal verification. The ideas, the framework and the theory originate with the author, who is responsible for the work; it is protected by copyright. This is the statement printed in the Declarations of the paper.

## Licence

The text of the paper is released under the Creative Commons Attribution 4.0 International licence ([`LICENSE`](LICENSE)), as printed on its copyright page and as deposited at Zenodo. The code of this repository, `tools/verify_seal.py`, is released under the Apache License 2.0 ([`LICENSE-CODE`](LICENSE-CODE)). The appendices describe the computational files and what they check.

<p align="center">© 2026 Vincent Liu · <a href="https://wisemotif.ai">WiseMotif.ai</a> · Beyond Grothendieck II of III · Version 1.0.0 · doi:10.5281/zenodo.25453332</p>
