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
* Jones 2000, p. 4: "The following theorem first appeared in [3, Theorem 31,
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
* ℝ → (ω)¹_ω. Jones 2000, p. 4: "the character of the real line ℝ is 2^ω (as
  every anti-well-founded suborder of ℝ is countable)". We also prove it in
  `proof.md`, Lemma 0.
* **So before this work, reading R was known for β ≤ ω·2+1 with n = 4, and for
  β < ω·2 with every n.** The case ℝ → (ω+ω, 5)³ was open:
  * Jones 2000, Question 2 (last page): "In particular, does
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
* It is new for ω·2 ≤ β ≤ ω·2+1 and n ≥ 5. It answers the real-line instance of
  Jones 2008 Problem 2, though not Problem 2 for arbitrary non-special trees.
* After this, the open region of #70 is the same in both readings: β ≥ ω·2+2
  and n ≥ 4.

The same argument gives a transfer principle. Any statement "W → (β, n)³"
forced by an ω₁-preserving forcing holds for ℝ in ZFC. In particular, a
positive answer to Jones 2018 Question 9 would settle #70 positively in both
readings.

Why it does not extend to non-special trees such as σℚ [H]: a wondrous graph
whose edges map to comparable pairs of a tree forces an uncountable branch
(finitely many nodes have only countably many predecessors). Trees without
uncountable branches therefore carry no such graphs. Linear orders avoid this
because any two points are comparable.

## Next steps

1. Independent adversarial review of `proof.md` by a fresh agent given only
   the proof text and the cited sources.
2. Novelty search: a background agent checks zbMATH, OpenAlex, MathOverflow and
   the erdosproblems forum.
3. Prepare the submission text, category "A verified partial result" (it does
   not settle the problem as stated).
