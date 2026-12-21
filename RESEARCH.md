# Erdős Problem #70 — research diary

Working repository for Erdős Problem #70 (https://www.erdosproblems.com/70).
The mathematical write-up is in [`proof.md`](proof.md); this file records the
reading of the problem, the literature status, the checks made and the
decisions taken, in chronological order.

Labels used in this repository: **[P]** proved here (demostrado), **[C]**
cited from the literature with exact location (citado), **[H]** heuristic or
not a theorem (heurístico).

## 2026-12-21 — reading of the problem

**Statement on erdosproblems.com/70** (page last edited 23 January 2026,
checked 2026-12-21 04:01 UTC):

> Let 𝔠 be the ordinal of the real numbers, β be any countable ordinal, and
> 2 ≤ n < ω. Is it true that 𝔠 → (β, n)³₂?
>
> Erdős and Rado proved that 𝔠 → (ω+n, 4)³₂ for any 2 ≤ n < ω.

Two readings of 𝔠 are possible.

* **Reading R (order type of ℝ, written λ by Erdős–Rado).** Every colouring of
  the 3-element subsets of ℝ in two colours has a colour-0 set of order type β
  in the usual order of ℝ, or a colour-1 set with n elements. This is the
  reading of Formal Conjectures: `FormalConjectures/ErdosProblems/70.lean`
  defines `Erdos70.RealCardinalRamsey3` with "𝔠 is the order type of the real
  numbers with their usual order (written λ in [ErRa56])", and `erdos_70`
  quantifies it over countable β and 2 ≤ n.
* **Reading C (initial ordinal of cardinality 2^ℵ₀).** The same relation for the
  well-ordered set 𝔠. This is the reading of the erdosproblemaday.com working
  report for #70 (dated 2026-07-26, §1: "Here 𝔠 is regarded as its initial
  ordinal").

**Decision: reading R is the faithful one** [C]. The source is Erdős,
*Some problems on finite and infinite graphs*, Contemp. Math. 65 (1987),
p. 223, Problem 3 (OCR of the Rényi-archive scan, 1987-28): "c → (ω+n,4)³ is
an old result of Rado and myself. ω+n can perhaps be replaced by any α < ω₁
and 4 by any n < ω, but I know nothing about this." The "old result" is
Erdős–Rado 1956, Theorem 31, which is about real orders:

* Jones 2008, p. 1823: "Theorem 1 (P. Erdős and R. Rado, [2]). If L is a real
  order, then L → (ω+m, 4)³ for each m<ω."
* Jones 2000, p. 3: "The following theorem first appeared in [3, Theorem 31,
  pp. 447–457]. (Actually, this is not quite true. The theorem there was
  claimed only for uncountable orders into which neither ω₁ nor ω₁* embeds
  ...)".

In reading C the relation would include ω₁ → (ω+n, 4)³ under CH, and that was
first proved by Milner and Prikry in 1986: Jones 2008, p. 1823: "In
particular, this implies that ω₁ → (ω + m, 4)³ for all m<ω, a previously
unknown fact." So in 1987 Erdős's "old result" can only be the real-line
statement. We work in reading R and report reading C as well, since the site's
own report uses it.

## 2026-12-21 — literature status

Primary sources read in full (local copies in `sources/`, not committed):
Erdős 1987 (Rényi archive), Jones 2000 (EJC 7, R24), Jones 2008 (PAMS 136,
1823–1830), Jones 2018 (PAMS 146, 3529–3539). The AMS copies were downloaded
through a browser session because direct downloads are blocked by the
publisher's bot check.

### Reading C (equivalently, under CH, the ω₁ problem) [C]

* Milner–Prikry 1986: ω₁ → (ω+m, 4)³. Milner–Prikry 1991: ω₁ → (ω+ω+1, 4)³.
  Jones 2007: ω₁ → (ω+m, n)³.
* Jones 2018, Proposition 5.2, p. 3538: "For all n<ω, ω₁ → (ω+ω+1,n)³."
* Since ω₁ ≤ 𝔠, reading C holds for all β ≤ ω·2+1 and all n. This is exactly
  the erdosproblemaday report's §3.
* Open: Jones 2018, Question 1, p. 3538: "the simplest open problem here is
  whether or not the relation ω₁ → (ω+ω+2,4)³ is decided by ZFC." The same
  question is Problem 1 of Jones 2008, p. 1829.
* Komjáth's 2025 survey (*The Erdős–Hajnal problem list*, BSL 31, 418–461) is
  closed access. The erdosproblemaday report states that it still lists the
  ω₁ conjecture as open. **Not verified by us.**

### Reading R (ℝ, real orders, non-special orders) [C]

* Erdős–Rado 1956, Thm 31; Jones 2000, Thm 1: real orders X → (ω+m, 4)³.
* Jones 2008, abstract, p. 1823: "We prove that if P is a partial order and
  P → (ω)¹_ω, then (a) P → (ω + ω + 1, 4)³, and (b) P → (ω + m, n)³ for each
  m, n < ω."
* ℝ → (ω)¹_ω. Jones 2000, p. 3: "the character of the real line ℝ is 2^ω (as
  every anti-well-founded suborder of ℝ is countable)". We also prove it in
  `proof.md`, Lemma 0.
* **In the peer-reviewed literature, reading R is known for β ≤ ω·2+1 with
  n = 4, and for β < ω·2 with every n.** No peer-reviewed source covers
  ℝ → (ω+ω, 5)³. (But see the entry "novelty search" below: it follows from
  Jones 2018 by reflection, and this is public in Lean for β ≤ ω·2.)
  * Jones 2000, Question 2, p. 9: "In particular, does
    ℝ → (ω+ω, 4)³?" This was answered by Jones 2008 (a).
  * Jones 2008, p. 1829: "Proposition. ω₁ → (ω + ω + 1, n)³ for all n<ω.
    Unfortunately, we have been unable to extend our proof to arbitrary
    non-special trees. This asymmetry leaves us with the following unbalanced
    pair of open problems. Problem 1. Does ω₁ → (ω + ω + 2, 4)³? Problem 2.
    Does n.s. tree → (ω + ω, 5)³?"
  * Jones 2018 does not mention real orders or trees.
* Citation search (OpenAlex, 2026-12-21):
  * Jones 2018 is cited by Komjáth 2025 and by an unrelated 2017 paper on
    topological Ramsey numbers.
  * Jones 2008 is cited by a 2016 paper on choiceless Ramsey theory.
  * No paper improving these bounds was found.

**Side finding** [C]. Formal Conjectures tags the variant
`Erdos70.erdos_70.variants.omega_times_two_four`
(`RealCardinalRamsey3 (ω * 2) 4`) as `research open`. It already follows from
Jones 2008 (a), because ℝ → (ω)¹_ω.

### Status of the problem pages (2026-12-21 04:01 UTC)

* erdosproblems.com/70: 0 comments, 0 proof claims, nobody listed as working
  on it.
* erdosproblemaday.com: no reader submission for #70 (570 received, 200
  published).
* mathmining.xyz: no claim on #70.
* GitHub: only `nyapicom/erdos70-erdos-rado` (a Lean proof of the known
  Erdős–Rado variant) and an automated scaffold.

## 2026-12-21 — main idea and result

**Observation** [P]: let X be a set of reals of size ℵ₁ and e: ω₁ → X a
bijection. The *agreement graph* on ω₁, whose edges are the pairs on which e
is increasing, is *simply wondrous* in Jones's sense, in ZFC. The reason is
that every uncountable set of reals can be cut by a real into two uncountable
pieces.

Consequences:

* Every theorem Jones proves for arbitrary wondrous graphs, under
  MA_ω₁ + Axiom W, applies to sets of reals.
* With Jones's proper forcing for MA_ω₁ + Axiom W and a simple absoluteness
  argument (rank function on the tree of attempts), Jones's Proposition 4.3
  gives a ZFC theorem: **every uncountable set of reals X satisfies
  X → (ω+ω+1, n)³ for all n < ω.**
* At the time we believed this new for X = ℝ, ω·2 ≤ β ≤ ω·2+1 and n ≥ 5. The
  novelty search later showed that for X = ℝ it follows from Jones 2018 by a
  reflection argument (see below). For arbitrary uncountable X ⊆ ℝ we have
  found it nowhere.
* After this, the open region of #70 is the same in both readings: β ≥ ω·2+2
  and n ≥ 4.

The same argument gives a transfer principle. Any statement "W → (β, n)³"
forced by an ω₁-preserving forcing holds, in ZFC, for every uncountable set of
reals. In particular, a positive answer to Jones 2018 Question 9 would settle
#70 positively in both readings.

Why it does not extend to non-special trees such as σℚ [H]: a wondrous graph
whose edges map to comparable pairs of a tree forces an uncountable branch
(finitely many nodes have only countably many predecessors). Trees without
uncountable branches therefore carry no such graphs. Linear orders avoid this
because any two points are comparable.

## 2026-12-21 — first independent review

A fresh agent, given only `proof.md` and the sources, returned ACCEPT WITH
MINOR FIXES (full report and resolution in `reviews/review-1.md`). The main
finding is a small gap in Jones's published proof of Proposition 4.3
(Jones 2018, p. 3537). Good pairs do not require [y ∪ {β}]² ⊆ E_H, but the
final step needs it, because the Axiom W subgraph H need not be induced. We
checked the gap and the repair triple type by triple type. The repair is the
condition (3) that Jones uses for good pairs in Jones 2008, Lemma A, p. 1826.
The statement of Proposition 4.3 is unaffected. It is recorded in
`proof.md` §4.1.

## 2026-12-21 — Theorems 4 and 5

* **Theorem 4.** For colourings with the Baire property, #70 holds in reading
  R for every countable β. Blass's perfect-set theorem (PAMS 82, 1981) gives a
  perfect set on which the colour depends only on the splitting pattern.
  Triples have two patterns, each realised by arbitrarily large finite sets.
  If both patterns are red, the perfect set contains red copies of every
  countable order type.
* **Theorem 5.** Every real order L (uncountable, neither ω₁ nor ω₁* embeds)
  satisfies L → (ω·2+1, n)³. Take the partition tree of L for an enumeration
  of length ω₁.
  * If some level is uncountable, there is an uncountable suborder
    isomorphic to a set of reals, and Theorem 1 applies.
  * Otherwise the tree is Aronszajn. Specialise it by the
    Baumgartner–Malitz–Reinhardt c.c.c. forcing and then force MA_ω₁ +
    Axiom W. In the final model L still has no ω₁ or ω₁*, so the agreement
    graph is simply wondrous. Absoluteness for arbitrary orders finishes the
    proof.

## 2026-12-21 — novelty search

A background agent searched the literature and the public formal work. It
read Jones 2008 and 2018, Caicedo–Hilton 2017, Larson's ESSLLI notes, a
Hajnal–Larson draft, Beers 2019, Lücke–Schlicht–Weinert 2017, the
erdosproblems.com page, Formal Conjectures and the open-math-agents
repository. Findings:

* No peer-reviewed source states ℝ → (ω·2+1, n)³ for all n, nor anything
  for arbitrary uncountable sets of reals or real orders beyond (ω+m, 4).
* **But for ℝ itself there is a short reflection argument.** Colour a triple
  of ω₁ red when a fixed injection f : ω₁ → ℝ is monotone on it and both
  f[t] and −f[t] are red. Jones 2018 then gives ℝ → (ω·2+1, n)³ directly,
  using finite Ramsey and monotone subsequences.
* The AI-agent repository lefttosolve2/open-math-agents has formalised this
  transfer in Lean for β ≤ ω·2, with Jones's theorem as a hypothesis:
  * pull request #19606, merged 2026-11-28;
  * `reductions/Erdos70.erdos_70.R2.lean`, 2026-12-09.

  The repository also states the case ω·2+1 without proof, and has a direct
  Lean proof of the Formal Conjectures variant λ → (ω·2, 4)³.
* Consequences for the note:
  * the reflection argument is now Proposition 0, with full proof and
    credit;
  * the novelty claim of Theorem 1 is restricted to arbitrary uncountable
    sets of reals, where reflection is not available (under CH there are sets
    of reals with no uncountable reversible part);
  * Theorems 4 and 5 and the Jones repair remain new as far as we know.
* Not checked: zbMATH and MathSciNet (unavailable), the full text of
  Komjáth's 2025 survey (paywalled), Chen–Galgon 2019 and Frick's 2009 thesis.

## 2026-12-21 — second independent review

A fresh agent, given only `proof.md` and the sources, returned ACCEPT WITH
MINOR FIXES. It found no mathematical error and confirmed the gap in Jones's
proof and the repair. Full report and resolution: `reviews/review-2.md`. The
main corrections concern framing and credit.

* **Theorem 1 by reflection.** Theorem 1 also follows from Proposition 0
  after forcing Baumgartner's axiom (all ℵ₁-dense sets of reals isomorphic)
  in an ω₁-preserving way, together with our Lemma 3. So for sets of reals
  our proof is a direct proof, not the only route. Theorem 5 is where the
  method is really needed: Countryman lines never become reversible, and
  Aronszajn lines never gain uncountable separable suborders.
* **The cut is Jones's.** Our Lemma 2 cut is the Erdős–Rado argument of
  Jones 2018, Lemma 3.3 (Claim 3.3.2). We now credit it.
* **Jones 2008 for general orders.** Jones 2008 already gives (ω·2+1, 4)³ and
  (ω+m, n)³ for every non-special order, hence for all our classes. The new
  cases are (ω·2, n)³ and (ω·2+1, n)³ with n ≥ 5.
* **Theorem 4.** The triple case of the perfect-set theorem is Galvin's
  (Notices AMS 1968), and the consequence may be folklore. The theorem now
  also covers Lebesgue-measurable colourings.
* **Jones's main theorem.** The gap is already in the proof of Jones's main
  theorem (complete graph on ω₁), not only in our use of it.

## 2026-12-21 — status check before publishing (04:21 UTC)

* erdosproblems.com/70: Comments (0), Proof claims (0), nobody working on it.
* erdosproblemaday.com: no published submission for #70. Submissions received
  went from 570 to 577 since 04:01, with 200 published; the unpublished ones
  cannot be seen.
* mathmining.xyz: unchanged.
* GitHub: nothing new. The only repositories are `nyapicom/erdos70-erdos-rado`
  and an archive copy of it.

## 2026-12-21 — repository published; last status check (04:56 UTC)

* Published at https://github.com/AshSparkSoftware/erdos70-real-orders
  (branch `master`). `proof.md` as refereed is commit `2231eab`.
* Before publishing, the full history was scanned for local paths, personal
  data and secrets, with no hits. The only commit identity is a GitHub
  noreply address.
* All links of the submission draft were checked. The GitHub pages return
  200; the anchor of §4.6 exists in GitHub's rendering of `proof.md`; and the
  three DOIs resolve, via Crossref, to the cited Jones 2018, Jones 2008 and
  Blass 1981 papers. Crossref gives 271–277 for Blass, as in §6.
* erdosproblems.com/70: Comments (0), Proof claims (0), nobody working on it.
* erdosproblemaday.com: 580 received, 200 published. The published list
  covers the same 93 problems as at 04:21, none of them #70.
* mathmining.xyz: byte-identical to the 04:21 snapshot.
* GitHub: nothing new on #70 apart from this repository.

## 2026-12-21 — submission A sent (about 13:20 UTC)

* A status check at 13:00 UTC showed nothing new on #70 on any of the
  sites.
* Submission A (Theorems 5 and 1, Proposition 0 with credit, the repair to
  Jones's proof, Theorem 3) was sent to erdosproblemaday.com as "a verified
  partial result", with consent to publish. Receipt `UFX4PM`; if published,
  it will be at https://erdosproblemaday.com/submission/ufx4pm.
* The "what you checked" field states that Juan directed the work, reviewed
  the documentation and spot-checked quoted passages against the source
  PDFs, and that he did not check the mathematics himself.
* Correction to earlier advice: since 6 October 2026 erdosproblems.com
  accepts no posts. According to the erdosproblemaday guide, the route there
  is a write-up emailed to T. Bloom.

## 2026-12-21 — submission B sent

* Submission B (Theorem 4, definable colourings) was sent separately as "a
  verified partial result", with consent to publish. Receipt `XW4V4H`; if
  published, it will be at https://erdosproblemaday.com/submission/xw4v4h.

## Next steps

1. Wait for the verdicts on A (`UFX4PM`) and B (`XW4V4H`), which arrive by
   email, and answer any referee questions.
2. Open: β = ω·2+2 (Jones 2018, Question 1) in either reading; see §5 of
   `proof.md`.
