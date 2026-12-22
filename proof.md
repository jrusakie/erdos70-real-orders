# Erdős Problem #70: (ω·2+1, n)³ for every real order and every uncountable set of reals, and every β for definable colourings

Juan Rusakiewicz Serna (@jrusakie), with AI assistance. 21 December 2026.

**Status of this note.** This note gives partial results. It does **not**
settle Erdős Problem #70. We use the reading in which 𝔠 is the order type λ
of the real line (§1).

1. *The real line (Proposition 0).* λ → (β, n)³ for all n follows from
   ω₁ → (β, N)³ for all N, by reflecting the line. With [Jo18] this gives
   λ → (β, n)³ for every β ≤ ω·2+1 and every n < ω. This step is short and
   not new. A Lean formalisation of the same transfer, with Jones's theorem as
   a hypothesis, is public in the AI-agent repository [OMA]: for the cell
   (ω·2, 4) since 28 November 2026, and for every β ≤ ω·2 since 9 December
   2026 (§2). That repository also states the case ω·2+1, without proof. We
   know of no peer-reviewed source.
2. *Every real order (Theorem 5), in particular every uncountable set of reals
   (Theorem 1).* L → (ω·2+1, n)³ for every n < ω, for every uncountable linear
   order L into which neither ω₁ nor ω₁* embeds. This is the class of
   Erdős–Rado's Theorem 31 [ErRa56], the source of Problem #70. [Jo08] already
   gives (ω·2+1, 4)³ and (ω+m, n)³ for these orders. The new cases are
   (ω·2, n)³ and (ω·2+1, n)³ for n ≥ 5.
   * Theorem 5 covers Aronszajn lines, for instance Countryman lines. There
     neither reflection nor a separable suborder is available, even after an
     ω₁-preserving forcing.
   * For sets of reals, Theorem 1 also follows from Proposition 0, a forcing of
     Baumgartner's axiom and our Lemma 3 (Remark in §4.0); our proof is
     direct.
   * The method applies Jones's Proposition 4.3 to gated ("agreement")
     graphs. These are simply wondrous by the Erdős–Rado cut argument that
     Jones uses in his Lemma 3.3. A standard absoluteness argument follows
     and, for Theorem 5, the partition tree is specialised before forcing.
3. *Definable colourings (Theorem 4).* In the real-line reading, #70 holds for
   every countable β and every n when the colouring has the Baire property
   (for instance, when it is Borel) or is Lebesgue measurable. This is a
   direct consequence of the perfect-set theorem of Galvin (for triples) and
   Blass.
4. *Also:* a transfer principle (Theorem 3) and a characterisation of
   uncountable sets of reals (Corollary 2′).
5. *A repair.* §4.1 records a small gap in the published proof of
   [Jo18, Proposition 4.3] and its repair, which is the condition Jones uses
   in [Jo08]. The gap is already present for the complete graph on ω₁. It
   therefore also affects the published proof of Jones's main theorem
   ω₁ → (ω·2+1, n)³ [Jo18, Prop. 5.2], on which the known cases of #70 rest in
   both readings. No statement is affected. We found no erratum.

Theorem 5 is the main new result. We have not found Theorems 1, 3, 4 or 5
stated in the literature, but Theorems 1 and 4 also follow quickly from known
results (see the remarks after them). After this note, the part of #70 not
covered by known results is the same in both readings: β ≥ ω·2+2 and n ≥ 4.

**Labels.** Every step carries one of:

* **[P]** — proved in this note (*demostrado*);
* **[C]** — cited from the literature, with page and quotation (*citado*);
* **[H]** — heuristic remark, not used in any proof (*heurístico*).

---

## 1. The problem and the reading used

**Notation.**

* For a linearly ordered set L, β an ordinal and n < ω, L → (β, n)³ means:
  for every c : [L]³ → {0, 1}, either some S ⊆ L of order type β (in the order
  of L) has c ≡ 0 on [S]³, or some n-element S ⊆ L has c ≡ 1 on [S]³.
* We call S **red** (colour 0) and **blue** (colour 1) respectively.
* λ denotes the order type of (ℝ, <).

**Problem.** erdosproblems.com/70 states: "Let 𝔠 be the ordinal of the real
numbers, β be any countable ordinal, and 2 ≤ n < ω. Is it true that
𝔠 → (β, n)³₂?"

**Reading R.** 𝔠 = λ, the order type of ℝ.

* This is the reading formalised in Formal Conjectures [FC]
  (`Erdos70.RealCardinalRamsey3`, `Erdos70.erdos_70`). Its docstring says
  "𝔠 denotes the order type of the real numbers with their usual order
  (written λ in [ErRa56])".
* It is also, in our judgement, the historically faithful reading. This is
  inference [H] from the following citations [C]:
  * Erdős's source [Er87, p. 223, Problem 3] says: "c → (ω+n,4)³₂ is an old
    result of Rado and myself."
  * That result is [ErRa56, Theorem 31]. [Jo00, p. 3]: "The theorem there was
    claimed only for uncountable orders into which neither ω₁ nor ω₁*
    embeds". [Jo08, p. 1823]: "Theorem 1 (P. Erdős and R. Rado, [2]). If L is
    a real order, then L → (ω+m, 4)³ for each m<ω." The real line is such an
    order.
  * The ω₁-version was proved only later, by Milner and Prikry (PAMS 97,
    1986; Jones dates it 1987). [Jo08, p. 1823]: "In particular, this implies
    that ω₁ → (ω + m, 4)³ for all m<ω, a previously unknown fact."

**Reading C.** 𝔠 is the initial ordinal of cardinality 2^ℵ₀. This is the
reading of the erdosproblemaday.com working report on #70.

---

## 2. What was known [C]

**Reading C.**

* [Jo18, Proposition 5.2, p. 3538]: "For all n<ω, ω₁ → (ω+ω+1,n)³." Since
  ω₁ ⊆ 𝔠, the relation holds for all β ≤ ω·2+1 and all n.
* The first open case is [Jo18, Question 1, p. 3538]: "the simplest open
  problem here is whether or not the relation ω₁ → (ω+ω+2,4)³ is decided by
  ZFC."

**Reading R.**

* [Jo08, abstract, p. 1823]: "We prove that if P is a partial order and
  P → (ω)¹_ω, then (a) P → (ω + ω + 1, 4)³, and (b) P → (ω + m, n)³ for each
  m, n < ω."
* ℝ → (ω)¹_ω holds: see Lemma 0 below, and [Jo00, p. 3]: "the character of
  the real line ℝ is 2^ω (as every anti-well-founded suborder of ℝ is
  countable)".
* So λ → (ω·2+1, 4)³ and λ → (ω+m, n)³ were known.
* No peer-reviewed source we know of covers λ → (ω·2, 5)³. The relevant
  statements are these:
  * [Jo00, Question 2, p. 9]: "In particular, does ℝ → (ω+ω, 4)³?" This was
    answered by [Jo08] (a).
  * [Jo08, §4, p. 1829]: "Unfortunately, we have been unable to extend our
    proof to arbitrary non-special trees. This asymmetry leaves us with the
    following unbalanced pair of open problems. Problem 1. Does
    ω₁ → (ω + ω + 2, 4)³? Problem 2. Does n.s. tree → (ω + ω, 5)³?"
  * [Jo08, p. 1825]: "By a result of S. Todorčević it is enough to prove this
    proposition for non-special trees ...". Through this reduction, Problem 2
    is the general form of the question for all non-special partial orders,
    and ℝ is one of them.
  * [Jo18] treats only ω₁.
* Public but not peer-reviewed: the repository [OMA] of Lean proofs written by
  AI agents contains the following (read 2026-12-21).
  * `reductions/Erdos70.erdos_70.variants.omega_times_two_four.R1.lean`
    (pull request #19606, merged 2026-11-28). Its header reads: "Transfer from
    the first uncountable ordinal to the real line ... This file gives another
    route, using Jones's 2018 ordinal result". It derives λ → (ω·2, 4)³ from
    the hypothesis that ω₁ → (ω·2, n)³ for all n.
  * `reductions/Erdos70.erdos_70.R2.lean` (commit `c58c53d4`, 2026-12-09),
    theorem `transfer_core_omega2`: "If `ω₁ → (ω·2, N)³₂` holds for every `N`,
    then `𝔠 → (β, n)³₂` for every `β ≤ ω·2` and every `n ≥ 4`." Here 𝔠 is
    the [FC] real-line type.
  * `reductions/Erdos70.erdos_70.R3.lean` (commit `2537f74d`, 2026-12-09)
    states, without proof, that
    "`β = ω·2 + 1` is covered by Jones 2018".
  * `proofs/Erdos70.erdos_70.variants.omega_times_two_four.lean` (commit
    `e3ade90b`, 2026-12-01) gives a direct Lean proof of λ → (ω·2, 4)³.

  These files are the same reflection idea as our Proposition 0, for β ≤ ω·2.

**Lemma 0 [P].** ℝ → (ω)¹_ω. That is, ℝ is not a countable union of subsets
without strictly increasing ω-sequences.

*Proof.*

1. Let W ⊆ ℝ have no strictly increasing ω-sequence. Then every nonempty
   subset of W has a largest element.
2. So every w ∈ W other than min W (if W has a minimum) has an immediate
   predecessor w⁻ in W.
3. The open intervals (w⁻, w) are nonempty and pairwise disjoint.
4. Each such interval contains a rational, so W is countable.
5. A countable union of such sets is countable, and ℝ is not. ∎

**Remark [P].** In [FC] (commit `280e5a84ca27025aa43f8cc96d3ff972b7f4a3d6`,
2026-12-20) the variant

```lean
@[category research open, question, AMS 3]
theorem omega_times_two_four :
    RealCardinalRamsey3 (ω * 2) 4
```

in namespace `Erdos70.erdos_70.variants` is tagged `research open`. It is a
consequence of [Jo08] (a) together with Lemma 0: take an initial segment of
type ω·2 of the red set of type ω·2+1. It is also a special case of
Proposition 0 below, and [OMA] contains a Lean proof of it.

---

## 3. Results

**Proposition 0 (reflection) [P; the consequence for λ uses Jo18 Prop. 5.2,
whose proof needs the repair in §4.1].**
Let L be a linear order with |L| ≥ ℵ₁
that has an order-reversing injection σ : L → L. Let β be an ordinal. If
ω₁ → (β, N)³ holds for every N < ω, then L → (β, n)³ holds for every n < ω.

The map x ↦ −x reverses ℝ, and [Jo18, Proposition 5.2] gives
ω₁ → (ω·2+1, N)³ for every N. Hence λ → (β, n)³ for every β ≤ ω·2+1 and every
n < ω. More generally, in reading R, Problem #70 for a given β follows from
the corresponding relation for ω₁. The idea is not new: [OMA] formalises it for
β ≤ ω·2 (§2). We include a complete proof (§4.0) because it is short and it
covers ω·2+1.

**Theorem 1 [P, using C1 and C2 below, C2 as repaired in §4.1].** Let X ⊆ ℝ
be uncountable and n < ω. Then X → (ω+ω+1, n)³.

*What is new.*
* [Jo08] (a)–(b) already give X → (ω·2+1, 4)³ and X → (ω+m, n)³, because every
  uncountable X ⊆ ℝ satisfies X → (ω)¹_ω (the argument of Lemma 0). The new
  cases are (ω·2, n)³ and (ω·2+1, n)³ for n ≥ 5.
* For X = ℝ these cases also follow from Proposition 0. For an arbitrary X,
  Proposition 0 does not apply directly in ZFC: consistently, some
  uncountable X ⊆ ℝ has no uncountable subset with an order-reversing
  injection into X (§4.0).
* Combined with Lemma 3 and a forcing of Baumgartner's axiom, reflection gives
  a second, heavier proof of Theorem 1 (Remark in §4.0). Our proof is direct.
  By Lemma 2 the agreement graph is simply wondrous, so Jones's graph form of
  his theorem applies.

Theorem 1 also holds verbatim for every linear order containing an
uncountable subset order-isomorphic to a set of reals.

**Corollary 2 [P, using Jo18 Prop. 5.2 as repaired in §4.1; the last sentence
is a literature statement, H].** In both
readings, Erdős Problem #70 has a positive answer for all β ≤ ω·2+1 and all
2 ≤ n < ω. To our knowledge, the part not covered by any known result is, in
both readings, β ≥ ω·2+2 and n ≥ 4. Its first cell is (ω·2+2, 4).

**Corollary 2′ [P, using C1, C2 and Jo00 Thm 3].** For a set X ⊆ ℝ the
following are equivalent:

* (i) X is uncountable;
* (ii) X → (ω+1, 4)³;
* (iii) X → (ω+ω+1, n)³ for every n < ω.

The equivalence (i) ⇔ (ii) already follows from [Jo08] (a), the argument of
Lemma 0 and [Jo00, Thm 3]. The new part is (iii).

**Theorem 3 (transfer principle) [P; the consequence about Question 9 also
uses C1 and Jo18 Prop. 3.6].** Let β < ω₁ and n < ω. Suppose
some forcing notion that preserves ω₁ forces the following: for every
wondrous graph G and every partition T_G = K₀ ∪ K₁ of its triangles, there is
A ⊆ V_G of order type β with [A]³ ⊆ K₀, or B ∈ [V_G]ⁿ with [B]³ ⊆ K₁. Then
every uncountable X ⊆ ℝ satisfies X → (β, n)³.

For X = ℝ, Proposition 0 already reduces #70 to the relations for ω₁. Theorem 3
gives a reduction for every uncountable X ⊆ ℝ, to the graph form instead.
Consequently, a positive answer to [Jo18] Question 9 would give
X → (β, n)³ for every uncountable X ⊆ ℝ, every countable β and every n; in
particular it would settle Problem #70 positively in reading R. Jones notes
that it would also do so for ω₁, hence in reading C. Question 9 asks: "Does it
follow from ZFC+MA_ω₁+Axiom W that W → (W,n)³ for all n<ω?" [Jo18, p. 3539].
(See §4.7.)

**Theorem 4 (definable colourings) [P, using Bl81].** Let [ℝ]³ = K₀ ∪ K₁,
where K₀ has the Baire property or is Lebesgue measurable. Here [ℝ]³ is
identified with {(x, y, z) ∈ ℝ³ : x < y < z} with the subspace topology;
Borel sets have the Baire property. Then one of the following holds:

* some perfect set Q ⊆ ℝ has [Q]³ ⊆ K₀;
* for every n < ω, some n-element S ⊆ ℝ has [S]³ ⊆ K₁.

Consequently, for such a colouring #70 holds in reading R for **every**
countable β and every n. Any counterexample to #70 in reading R must
therefore be a colouring that neither has the Baire property nor is Lebesgue
measurable; for instance, it cannot be Borel.

*Credit.* Theorem 4 is a direct consequence of the perfect-set partition
theorem for triples. Blass writes that his theorem "was conjectured by F.
Galvin who proved it [3] for n ≤ 3" [Bl81, p. 271], where [3] is [Ga68]. We
follow Blass's published proof. We have not found the consequence for #70
stated, but it may well be folklore.

**Theorem 5 (all real orders) [P, using C1, C2 as repaired in §4.1, and
BMR70].** Let L be an
uncountable linear order into which neither ω₁ nor ω₁* embeds. This is a real
order in the sense of [ErRa56, Thm 31] and [Jo08, p. 1823]. Then
L → (ω+ω+1, n)³ for every n < ω.

So Erdős–Rado's Theorem 31 (L → (ω+m, 4)³, for exactly this class) extends to
L → (ω·2+1, n)³. Real orders have uncountable character [Jo00, p. 3], so
[Jo08] already gives (ω·2+1, 4)³ and (ω+m, n)³. The new cases are (ω·2, n)³
and (ω·2+1, n)³ for n ≥ 5. Theorem 1 is the special case of suborders of ℝ.

Reflection does not reach Theorem 5, even after forcing. A Countryman line has
no uncountable suborder that embeds in its reverse, and it stays Countryman in
every ω₁-preserving extension [H; classical, not used]. An Aronszajn line also
gains no uncountable separable suborder S in such an extension [H; not used].
Its partition tree has countable levels (§4.8, Case B). A countable dense
subset of S lies in some L_α, so S meets each component of L \ L_α in at
most two points, and S is countable.

The proof of Theorem 5 is independent of §4.6–4.7. It uses one more classical
fact: a tree of height ω₁ and size ℵ₁ without uncountable branches (an
Aronszajn tree) can be specialised by a c.c.c. forcing [BMR70].

---

## 4. Proofs

### 4.0 Proof of Proposition 0 (reflection)

We use two finite facts.

* *Ramsey's theorem for triples* (classical). For every n < ω there is
  m = m(n) < ω such that every 2-colouring of the 3-subsets of an m-element
  set has a homogeneous n-element subset.
* *Monotone subsequences [P].* Let M = (m−1)² + 1, and let s₁, …, s_M be
  distinct elements of a linear order. Then some m of them form a monotone
  subsequence. To see this, attach to each i the pair (u_i, v_i), where u_i
  and v_i are the lengths of the longest increasing and the longest
  decreasing subsequences ending at s_i. For i < j the pairs differ: if
  s_i < s_j then u_j > u_i, and otherwise v_j > v_i. If every u_i and v_i
  were at most m − 1, there would be at most (m−1)² pairs, a contradiction.

**Proof of Proposition 0 [P].**

1. *Setup.* Let c : [L]³ → {0, 1} and n < ω. If β ≤ 2, any subset of L of
   type β is red, since it has no 3-element subsets; so let β ≥ 3. Put
   m = m(n) and N = (m−1)² + 1. Fix an injection f : ω₁ → L.
2. *The colouring of ω₁.* For t ∈ [ω₁]³ let d(t) = 0 if and only if f is
   monotone on t (increasing or decreasing, with t in its ordinal order),
   c(f[t]) = 0 and c(σ[f[t]]) = 0. Since f and σ are injective, f[t] and
   σ[f[t]] are 3-element subsets of L.
3. *Apply the hypothesis.* By ω₁ → (β, N)³, either some A ⊆ ω₁ of order type β
   has d ≡ 0 on [A]³, or some B ∈ [ω₁]^N has d ≡ 1 on [B]³.
4. *f is monotone on A.* Every triple of A is monotone under f. Let a₀ < a₁
   be the two least elements of A, and suppose f(a₀) < f(a₁). For x ∈ A
   other than a₀, a₁, the triple {a₀, a₁, x} is then increasing, so
   f(a₀) < f(a₁) < f(x). For a < b in A with a, b ∉ {a₀, a₁}, the triple
   {a₀, a, b} is monotone with f(a₀) < f(a), hence increasing, so
   f(a) < f(b). So f is increasing on A. If f(a₀) > f(a₁), the same argument
   shows that f is decreasing on A.
5. *Red case.* If f is increasing on A, then f[A] has order type β in L. Every
   3-subset of f[A] is f[t] for some t ∈ [A]³, so c ≡ 0 on [f[A]]³. If f is
   decreasing on A, then σ∘f is increasing on A. So σ[f[A]] has order type β,
   and c ≡ 0 on [σ[f[A]]]³ for the same reason.
6. *Blue case.* List B in increasing order. By the monotone subsequence fact,
   some B₁ ⊆ B with |B₁| = m has f monotone on B₁. For t ∈ [B₁]³, d(t) = 1
   now means c(f[t]) = 1 or c(σ[f[t]]) = 1. Colour t with 0 in the first case
   and with 1 otherwise. By the choice of m, some B₂ ∈ [B₁]ⁿ is homogeneous.
   Then c ≡ 1 on [f[B₂]]³ or on [σ[f[B₂]]]³, and both sets have n elements.
   ∎

**[H] Remarks (reflection for other orders; not used anywhere).**

1. The only property of ℝ used above is the order-reversing map x ↦ −x. An
   uncountable X ⊆ ℝ need not have an uncountable subset with an
   order-reversing injection into X. Under CH such an X can be built by a
   Sierpiński-type diagonalisation against the ℵ₁ codes of monotone
   functions.
2. Reflection still gives Theorem 1 after forcing (pointed out by the second
   referee).
   * Every uncountable X ⊆ ℝ has a subset X₃ of size ℵ₁ that is
     order-isomorphic to an ℵ₁-dense set of reals. Take X₁ ⊆ X of size ℵ₁,
     delete the countably many points that are not two-sided condensation
     points, and collapse the gaps.
   * Baumgartner's axiom (all ℵ₁-dense sets of reals are isomorphic) holds in
     an ω₁-preserving extension of any model. First force CH and
     2^ℵ₁ = ℵ₂ by collapses that add no reals and no subsets of ω₁
     respectively. Then use Baumgartner's c.c.c. iteration [Ba73].
   * There X₃ ≅ −X₃, so Proposition 0 applies to X₃, with c restricted to it.
     Lemma 3 then brings the red or blue set back to V.

   This route needs [Ba73] and does not reach Theorem 5 (§3).

### 4.1 Jones's definitions and the two results we use [C]

All quotations are from [Jo18] unless stated otherwise.

**Graphs** (p. 3530).

* A graph G has vertex set V_G, edge set E_G, and set of triangles
  T_G = {X ∈ [V_G]³ | [X]² ⊆ E_G}.
* For a set of ordinals X and an ordinal α, "[X]^α is the collection of
  subsets of X whose ordertype is α".
* "a graph G is large if its vertices form an uncountable subset of ω₁".

**Wondrous** (p. 3530). "A large graph G is wondrous if for any
X ∈ [V_G]^ω₁ there are A ∈ [X]^ω₁ and B = {b_ξ | ξ<ω₁} ⊆ [X]^{<ω} such that
(1) b_ξ ≠ ∅ for all ξ<ω₁, (2) b_ξ < b_η for all ξ<η<ω₁, and (3) for each
α ∈ A and ξ<ω₁ with α<b_ξ there is β ∈ b_ξ with {α,β} ∈ E_G." W denotes the
class of wondrous graphs.

**Simply wondrous** (p. 3531). "A large graph is simply wondrous if for any
X ∈ [V_G]^ω₁ there are A,B ∈ [X]^ω₁ such that {α,β} ∈ E_G whenever α ∈ A,
β ∈ B, and α<β. ... Clearly, any graph that is simply wondrous is also
wondrous."

To see this [P]: list B increasingly as {β_ξ | ξ < ω₁} and put b_ξ = {β_ξ}.
Then (1) and (2) are clear, and (3) is the defining property of A and B.

**Axiom W** (p. 3531). "Let Axiom W be the assertion that W → (W)²_n for all
n<ω."

**(C1) [Jo18, Lemma 3.4, p. 3533].** "Lemma 3.4 (ZFC). There is a proper notion
of forcing which forces ZFC+MA_ω₁ + Axiom W." Jones proves it from
Todorčević's Axiom T [To83].

**(C2) [Jo18, Proposition 4.3, p. 3536].** "Proposition 4.3 (ZFC+MA_ω₁ +Axiom
W). For all n<ω, W → (ω+ω+1,n)³. In other words, for each wondrous graph G and
each partition T_G = K₀ ∪ K₁ of the triangles of G, either (a) there is
A ∈ [V_G]^{ω+ω+1} with [A]³ ⊆ K₀, or (b) for each n<ω there is B ∈ [V_G]^n
with [B]³ ⊆ K₁."

Jones adds: "Note that having [A]³ ⊆ K₀ in (a) also implies that
[A]² ⊆ E_G". Proposition 4.3 is stated and proved for **every** wondrous
graph, not only the complete graph on ω₁. Its own induction applies the
inductive hypothesis to wondrous subgraphs (Claims 4.3.1–4.3.2).

Jones obtains the ω₁ result from it (p. 3534): "Since the complete graph on ω₁
is wondrous, it follows that ZFC+MA_ω₁ +Axiom W implies that
ω₁ → (ω +ω +1,n)³ for each n<ω." We apply (C2) to a different wondrous graph.

**Remarks on the proof of (C2) [P].**

*What was checked.* We checked Jones's proof of Proposition 4.3
(pp. 3536–3537) in full, and so did both referees (`reviews/`). The second
referee also read through Lemma 4.2, which Proposition 4.3 uses for arbitrary
wondrous graphs, and found only presentational slips (see
`reviews/review-2.md`).

*The finding.* The proof of Proposition 4.3 has one small gap. It is repaired
by a condition that Jones himself uses in [Jo08], and no statement is
affected.
* The gap is present already when G is the complete graph on ω₁, because the
  subgraph H given by Axiom W need not be induced. So it also affects the
  published proof of Jones's main theorem ω₁ → (ω·2+1, n)³ [Jo18, Prop. 5.2].
  Our Proposition 0 (for λ) and Corollaries 2 and 2′ rest on that theorem.
* We found no erratum: the Crossref record of the DOI lists no update
  (checked 2026-12-21). We have not checked MathSciNet.

In these remarks β and γ denote vertices, following Jones.

1. *The gap.* In the proof, H is a wondrous subgraph of G[B], not necessarily
   induced, with i_e = 0 for every e ∈ E_H. A pair ⟨x, y⟩ is called good for
   β if "(1) x ∈ [A]^{<ω}, y ∈ [V_H]^{<ω}, and max y < β, (2)
   [x,y]^{1,2} ∪ [x,y,{β}]^{1,1,1} ∪ [y,{β}]^{2,1} ⊆ K₀" (p. 3537). The final
   step says: "Otherwise, ⟨x∪{α}, y∪{β}⟩ is a good pair for γ, where α is any
   element of ⋂{A_e | e ∈ [y∪{β,γ}]²}".
   * This needs i_e = 0 for every e ∈ [y ∪ {β, γ}]², and i_e = 0 is only
     known for e ∈ E_H. Conditions (1) and (2) say nothing about E_H. This
     part of the gap is general.
   * It also needs {b, β, γ} to be a triangle for b ∈ y. Condition (2) for β
     and for γ gives this, except when x = ∅ and |y| = 1.
2. *The repair.* Add to the definition of a good pair for β the condition
   (3) [y ∪ {β}]² ⊆ E_H. This is the analogue of [Jo08, Lemma A, p. 1826],
   whose good pairs satisfy "(3) i_{r,s} = 0 for each pair {r, s} ∈ [y ∪ {t}]²".
   * ⟨∅, ∅⟩ is still good for every β. Claim 4.3.3 is unchanged, since it
     uses only (1) and (2). So, as in Jones, every β ∈ V_H has a ≺-maximal
     good pair ⟨x_β, y_β⟩.
   * Pressing down is unchanged. It is valid although V_H need not be
     stationary: x_β ranges over the countable set [A]^{<ω}, and y_β is a
     finite subset of V_H ∩ β. So Fodor's lemma applies after V_H is
     identified with ω₁ through its increasing enumeration.
   * *The final step.* Let β < γ be in Jones's set C ∈ [V_H]^ω₁ (p. 3537), with
     common maximal good pair
     ⟨x, y⟩, and {β, γ} ∈ E_H. By (3) for β and for γ,
     [y ∪ {β, γ}]² ⊆ E_H. So each A_e with e in this set is in U and has
     i_e = 0. Pick α in their intersection with α > max x. Suppose no
     α′ ∈ x ∪ y has {α′, β, γ} ∈ K₁. Put x′ = x ∪ {α} and y′ = y ∪ {β}, and
     let a ∈ x and b, b′ ∈ y. Every triple that (2) requires for ⟨x′, y′⟩ and
     γ lies in K₀:

     | Triple | Why it lies in K₀ |
     |---|---|
     | {a, b, b′}, {a, b, β} | (2) for β |
     | {α} ∪ e with e ∈ [y ∪ {β}]² | α ∈ A_e, and i_e = 0 by (3) for β |
     | {a, b, γ}, {b, b′, γ} | (2) for γ |
     | {a, β, γ} | the supposition; it is a triangle since [A, B]^{2,1} ⊆ K₀ and {β, γ} ∈ E_H |
     | {α, b, γ} | α ∈ A_{{b,γ}}, and {b, γ} ∈ E_H by (3) for γ |
     | {α, β, γ} | α ∈ A_{{β,γ}}, and {β, γ} ∈ E_H |
     | {b, β, γ} | the supposition; it is a triangle by (3) |

     Moreover:
     * (1) holds, since max y′ = β < γ;
     * (3) holds, since [y′ ∪ {γ}]² ⊆ E_H;
     * ⟨x′, y′⟩ is ≺-above ⟨x, y⟩, since α > max x and β > max y.

     This contradicts the maximality of ⟨x, y⟩ for γ. So some α′ ∈ x ∪ y
     has {α′, β, γ} ∈ K₁, which is the dichotomy Jones uses next.
3. *The case n = 2 of the induction.* In Claims 4.3.1 and 4.3.2 the set
   Ȳ ∈ [V_H]ⁿ must satisfy [Ȳ]² ⊆ E_H.
   * For n ≥ 3 this follows from [Ȳ]³ ⊆ K₁ ∩ T_H, since the inductive
     hypothesis is applied to H with the restricted partition.
   * For n = 2 it is a choice: take Ȳ to be an edge of H, which exists
     because H is wondrous. Jones's remark after Proposition 4.3, "having
     [B]³ ⊆ K₁ in (b) also implies that [B]² ⊆ E_G" (p. 3536), holds only for
     n ≥ 3.

   Equivalently, run the induction with [B]² ⊆ E_G added to alternative (b).

### 4.2 Splitting uncountable sets of reals

**Lemma 1 [P].** If Y ⊆ ℝ is uncountable, there is r ∈ ℝ such that both
Y ∩ (−∞, r) and Y ∩ (r, ∞) are uncountable.

*Proof.*

1. Call p ∈ Y a *condensation point of Y* if every open interval containing p
   meets Y in uncountably many points.
2. The set Y₀ of points of Y that are not condensation points is countable.
   Each p ∈ Y₀ lies in an open interval with rational endpoints that meets Y in
   a countable set. There are countably many such intervals, and each
   contributes countably many points.
3. Hence Y \ Y₀ is uncountable. Pick p < q in Y \ Y₀ and r with p < r < q.
4. Choose ε > 0 with p + ε < r < q − ε.
5. Then Y ∩ (p − ε, p + ε) ⊆ Y ∩ (−∞, r) and Y ∩ (q − ε, q + ε) ⊆ Y ∩ (r, ∞).
   Both left-hand sets are uncountable because p and q are condensation
   points. ∎

### 4.3 The agreement graph is simply wondrous (in ZFC)

**Definition.** Let X ⊆ ℝ with |X| = ℵ₁ and let e : ω₁ → X be a bijection. The
*agreement graph* G_e has V_{G_e} = ω₁ and

  E_{G_e} = { {ξ, η} : ξ < η < ω₁ and e(ξ) < e(η) }.

So a set A ⊆ ω₁ with at least two elements satisfies [A]² ⊆ E_{G_e} exactly
when e is strictly increasing on A.

**Lemma 2 [P].** G_e is simply wondrous, hence wondrous.

*Proof.*

1. G_e is large, since V_{G_e} = ω₁.
2. Let Y ∈ [ω₁]^ω₁. Since e is injective, e[Y] is an uncountable set of reals.
3. By Lemma 1 there is r ∈ ℝ with e[Y] ∩ (−∞, r) and e[Y] ∩ (r, ∞) both
   uncountable.
4. Put A = {ξ ∈ Y : e(ξ) < r} and B = {η ∈ Y : e(η) > r}. Since e is injective
   on Y, both are uncountable subsets of Y.
5. If ξ ∈ A, η ∈ B and ξ < η, then e(ξ) < r < e(η), so {ξ, η} ∈ E_{G_e}.
6. Thus A and B are simply wondrous witnesses for Y. Wondrousness follows from
   §4.1. ∎

*Credit.* This cut is the argument of Case 3.3.3 of [Jo18, Lemma 3.3,
p. 3532], specialised to the complete graph. There Jones cuts at a vertex γ
with uncountably many elements of A on each side; his Claim 3.3.2 provides
γ, and he writes: "This (and more) was proved by P. Erdős and R. Rado in
[3, §7, Lemma 1]." What we add is the observation that, for orders coming
from sets of reals or real orders, the gated graph itself is simply
wondrous. Jones's Proposition 4.3 then applies to it.

**Remark [C].** G_e is one of Jones's gated graphs [Jo18, p. 3531]: "If G is a
large graph and ≺ is a linear ordering of its vertices, then G(≺) is the graph
on the same vertices whose edges are gated by ≺. V_G(≺) = V_G and
E_G(≺) = {{α,β} ∈ E_G | α<β ∧ α ≺ β}." Take G complete on ω₁ and let
ξ ≺ η iff e(ξ) < e(η). Then G(≺) = G_e, a Sierpiński graph in Jones's
terminology. Lemma 2 says that this graph is simply wondrous whenever ≺ comes
from a set of reals.

**[H] Remark.** By the symmetric argument the "disagreement graph" (pairs on
which e is decreasing) is also simply wondrous. Jones's Lemma 3.3 [Jo18,
p. 3531] shows that for an arbitrary linear order ≺ on the vertices of a
simply wondrous graph, at least one of the two gated graphs contains a simply
wondrous induced subgraph. For the order of the reals both do.

### 4.4 Absoluteness: a missing red or blue set stays missing

**Lemma 3 [P].** Let X be a set of reals, c : [X]³ → {0,1}, β < ω₁ and n < ω.
Suppose c has no red set of order type β and no blue n-set. Let P be any
forcing notion. Then P forces: "č has no red subset of X̌ of order type β̌ and
no blue ň-subset of X̌".

*Proof.* Work in V[Γ] for a V-generic filter Γ ⊆ P.

1. *Blue sets.* Every finite subset of X lying in V[Γ] already lies in V (by
   induction on its size). The predicate "c ≡ 1 on [S]³" for a finite S is
   evaluated in the same way in V and V[Γ]. So V[Γ] has no blue n-subset of X.
2. *Red sets, finite β.* If β is finite, a red set of type β is a finite set,
   and the same argument applies.
3. *Red sets, infinite β: the tree.* Let β be infinite (and countable). Fix in
   V a bijection h : ω → β. Let 𝒯 ∈ V be the set of finite sequences
   s = (x₀, …, x_{k−1}) of elements of X such that:
   * for all i, j < k: x_i < x_j ⟺ h(i) < h(j);
   * c({x_i, x_j, x_l}) = 0 for all pairwise distinct i, j, l < k.

   Order 𝒯 by end-extension.
4. *Branches are red sets.* An infinite branch (x_i)_{i<ω} of 𝒯 gives the
   order-isomorphism h(i) ↦ x_i from β onto S = {x_i : i < ω}, and c ≡ 0 on
   [S]³. Conversely, a red set S of type β, with isomorphism φ : β → S, gives
   the branch (φ(h(i)))_{i<ω}.
5. *𝒯 is well-founded in V.* By hypothesis 𝒯 has no infinite branch in V.
   Hence V contains a rank function ρ : 𝒯 → Ord with ρ(t) > ρ(t′) whenever t′
   properly extends t.
6. *𝒯 is the same tree in V[Γ].* It consists of finite sequences from X, which
   all lie in V, and its defining conditions are evaluated in the same way in
   V and V[Γ].
7. *No branch in V[Γ].* An infinite branch of 𝒯 in V[Γ] would give, through
   ρ ∈ V ⊆ V[Γ], an infinite strictly decreasing sequence of ordinals, which
   is impossible. So V[Γ] has no red subset of X of type β. ∎

### 4.5 Proof of Theorem 1

1. *Setup.* Let X ⊆ ℝ be uncountable, n < ω and c : [X]³ → {0,1}. If n ≤ 2,
   any n-element subset of X is blue, since it has no 3-element subsets. Let
   n ≥ 3, and suppose towards a contradiction that c has neither a red set of
   order type ω·2+1 nor a blue n-set.
2. *The forcing.* Let P be the proper forcing notion of (C1), and Γ ⊆ P a
   V-generic filter. Then V[Γ] ⊨ ZFC + MA_ω₁ + Axiom W. Since P is proper,
   ω₁^{V[Γ]} = ω₁^V.
3. *X stays uncountable.* An injection ω₁^V → X lying in V remains an
   injection in V[Γ], so X is uncountable in V[Γ]. Also X ⊆ ℝ^{V[Γ]}, and the
   order between two elements of X is the same in V and V[Γ].
4. *In V[Γ]: the graph.* Choose X′ ⊆ X with |X′| = ℵ₁ and a bijection
   e : ω₁ → X′. By Lemma 2, applied in V[Γ], the agreement graph G_e is
   wondrous.
5. *In V[Γ]: the colouring.* For i ∈ {0, 1} put
   K_i = { t ∈ T_{G_e} : c(e[t]) = i }. Each e[t] is a 3-element subset of
   X′ ⊆ X, so this is a partition of T_{G_e}.
6. *In V[Γ]: apply (C2).* Since V[Γ] ⊨ MA_ω₁ + Axiom W, one of the following
   holds.
   * **(a)** Some A ⊆ ω₁ of order type ω·2+1 has [A]³ ⊆ K₀. Then
     [A]² ⊆ E_{G_e}: every pair of A lies in a triple of A, which is a
     triangle. So e is strictly increasing on A. Hence e[A] ⊆ X has order type
     ω·2+1 in the order of ℝ. Every 3-element subset of e[A] is e[t] for some
     t ∈ [A]³ ⊆ K₀, so c ≡ 0 on [e[A]]³. Thus e[A] is a red set of type ω·2+1.
   * **(b)** Some B ∈ [ω₁]ⁿ has [B]³ ⊆ K₁. Then e[B] is an n-element subset of
     X with c ≡ 1 on [e[B]]³, a blue n-set.
7. *Contradiction.* Either way, V[Γ] contains a red subset of X of type ω·2+1
   or a blue n-subset of X. This contradicts Lemma 3.
8. *Consequences.* Hence X → (ω+ω+1, n)³. For β ≤ ω·2+1, the unique initial
   segment of type β of a red set of type ω·2+1 is red. Applied to X = ℝ this
   gives λ → (β, n)³. ∎

*Remark on rigour.* "Let Γ be V-generic" is the usual shorthand. Formally, the
argument shows that the statement "c has a red set of type ω·2+1 or a blue
n-set" is forced by every condition of P. Lemma 3 shows that its negation
would also be forced. This is the same metamathematical form as [Jo18,
Lemma 5.1] and [BH73].

**Corollary 2, proof [P].**

* Reading R is Proposition 0. It is also Theorem 1 with X = ℝ.
* Reading C is (C2) via [Jo18, Prop. 5.2], as in §2.
* The region β ≥ ω·2+2, n ≥ 4 is not covered by any result known to us. Its
  first cell (ω·2+2, 4) is [Jo18] Question 1 in reading C. In reading R it
  is the real-line analogue of the same question. ∎

**Corollary 2′, proof [P].**

* (i) ⇒ (iii) is Theorem 1.
* (iii) ⇒ (ii) is trivial, since a red set of type ω·2+1 contains one of type
  ω+1.
* (ii) ⇒ (i): a countable X is the union of countably many singletons. Each
  singleton has no strictly increasing ω-sequence, so X has countable
  character, i.e. X ↛ (ω)¹_ω. [Jo00, Theorem 3, p. 7] reads: "Let X be an
  order and κ be an infinite cardinal. If X ↛ (cf κ)¹_κ, then
  X ↛ (κ+1, 4)³. In particular, if X has countable character, then
  X ↛ (ω+1, 4)³." ∎

### 4.6 Proof of Theorem 4 (definable colourings)

**Notation.**
* 2^ω carries the product topology and the lexicographic order; [Bl81] calls
  this space C.
* For distinct a, b ∈ 2^ω, Δ(a, b) is the least k with a(k) ≠ b(k). In
  [Bl81], Δ(α, β) is "the highest common node of the paths α and β"
  (p. 273); our Δ(a, b) is the level, that is the length, of that node.
* For a tree T, (T) denotes its set of paths, as in [Bl81].

**What we use from [Bl81] [C].** The quotations are verbatim, with two
exceptions: Blass's letter ρ for a pattern is written p, and our insertions
are in square brackets.

1. *Mycielski step* (p. 271): "if [ℝ]ⁿ (or [X]ⁿ) is partitioned into finitely
   many pieces that have the Baire property, then their intersections with
   [P]ⁿ are open in [P]ⁿ for some perfect P. Similarly, if the pieces are
   Lebesgue measurable, they become G_δ sets when restricted to [P′]ⁿ for
   suitable perfect P′; since G_δ sets have the Baire property, we can apply
   the preceding sentence, with P′ as X, to get a perfect P ⊆ P′ such that
   the pieces intersected with [P]ⁿ are open in [P]ⁿ."
2. *Cantor sets* (p. 271): "every perfect subset of ℝ has a subset (a
   generalized Cantor set) homeomorphic to C [= 2^ω] via an order-preserving
   map and ... any one-to-one continuous image in ℝ of a perfect subset of C
   is perfect in ℝ."
3. *Skew trees* (p. 273): a tree is "skew in the sense that no level contains
   two distinct forks", and "Lemma. Every perfect tree has a perfect skew
   subtree."
4. *Patterns* (p. 273): "By the pattern of an n-element set
   {α₀, ..., α_{n−1}} ⊆ (T), we mean the linear ordering p of {1, ..., n − 1}
   given by i p j ⟺ Δ(α_{i−1}, α_i) is in a lower level than
   Δ(α_{j−1}, α_j). (Recall that the α_i are listed in lexicographic order and
   that T is skew.)"
5. *Reduction to patterns* (p. 273): "to prove the theorem, it suffices to
   find a perfect subtree T′ such that the partition class of an n-element
   subset of (T′) depends only on its pattern. In fact, it suffices to show
   that, for any finite open partition of [(T)]ⁿ and any fixed pattern p,
   there is a perfect subtree T′ such that all n-element subsets of (T′)
   with the given pattern p lie in the same partition class, for we can then
   repeat the construction for each p in turn."
6. *Polarized Theorem* (p. 274): "Let r, **T**, **n**, n be as before and let
   p be any pattern of **n**-sets. Let the collection of all **n**-sets in
   **T** be partitioned into finitely many open pieces. Then there exist
   perfect trees T′ᵢ ⊆ Tᵢ such that all **n**-sets in **T′** with pattern p
   lie in the same piece of the partition." Its "special case r = 1 is all we
   need ... to establish our main theorem" (p. 274). For r = 1, **T** = ⟨T⟩,
   and the **n**-sets are the n-element subsets of (T).

Blass writes that the theorem "was conjectured by F. Galvin who proved it [3]
for n ≤ 3" (p. 271), where [3] is [Ga68]. We use only n = 3.

**Proof [P].**

1. *Reduce to a perfect skew tree.*
   * By item 1, in either case of Theorem 4, there is a perfect P ⊆ ℝ on
     which K₀ ∩ [P]³ and K₁ ∩ [P]³ are relatively open.
   * By item 2, there is an order-preserving homeomorphism φ from 2^ω onto
     some P′ ⊆ P. It induces a homeomorphism [2^ω]³ → [P′]³ that respects
     the order of each triple. So the pulled-back partition of [2^ω]³ is
     open.
   * Work in 2^ω = (2^{<ω}), with the full binary tree. By item 3 it has a
     perfect skew subtree T, and the partition restricted to [(T)]³ is
     still open.
2. *Two patterns.* For n = 3 there are two patterns:
   * p_A: Δ(a₀, a₁) is below Δ(a₁, a₂);
   * p_B: Δ(a₀, a₁) is above Δ(a₁, a₂).

   They cannot be equal: if Δ(a₀,a₁) = Δ(a₁,a₂) = k, then a₀ < a₁ < a₂ forces
   a₁(k) = 1 and a₁(k) = 0.
3. *Canonical subtree.* Apply item 6 with r = 1 to p_A, and then to p_B inside
   the resulting subtree (item 5). This gives a perfect skew subtree T″ of T.
   In it all triples of pattern p_A have one colour c_A, and all triples of
   pattern p_B have one colour c_B. Let Q = φ[(T″)] ⊆ ℝ. By item 2, Q is
   perfect.
4. *A splitting formula.* If x₁ < … < x_m are paths, then
   Δ(x_i, x_j) = min_{i ≤ l < j} Δ(x_l, x_{l+1}) for i < j. Write
   d_l = Δ(x_l, x_{l+1}).
   * If d₁ < d₂ < … < d_{m−1}, then every triple x_i < x_j < x_k has
     Δ(x_i, x_j) = d_i < d_j = Δ(x_j, x_k), so pattern p_A.
   * If d₁ > … > d_{m−1}, then every triple has
     Δ(x_i, x_j) = d_{j−1} > d_{k−1} = Δ(x_j, x_k), so pattern p_B.
5. *Both patterns have arbitrarily large sets in T″.*
   * For p_A: pick a fork t₁. Let x₁ pass through its left child. Above its
     right child pick a fork t₂, and let x₂ pass through the left child of t₂.
     Continue in this way. The splitting levels then increase.
   * For p_B: nest forks to the left instead. Pick a fork s₁ and let x_m pass
     through its right child. Above its left child pick a fork s₂ and let
     x_{m−1} pass through the right child of s₂. Continue in this way.
6. *Both patterns red.* If c_A = c_B = 0, then [Q]³ ⊆ K₀.
7. *Some pattern blue.* If c_A = 1 or c_B = 1, then step 5 gives, for every n,
   an n-set of paths of T″ all of whose triples have that pattern. Its image
   under φ is an n-subset of Q with all triples in K₁.
8. *Countable types.* Q contains a copy of every countable order type.
   * Send each path of T″ to the sequence of left/right choices it makes at
     the forks it meets. This is an order isomorphism of (T″) onto 2^ω, and
     φ is an order isomorphism of (T″) onto Q.
   * In 2^ω, the eventually-zero sequences other than 0^∞ form a countable
     dense order without endpoints. By Cantor's theorem it is isomorphic to
     ℚ, and every countable linear order embeds in ℚ.
9. *Conclusion.* In the case of step 6, Q contains red sets of every
   countable type β. In the case of step 7, blue n-sets exist for every n. ∎

### 4.7 Proof of Theorem 3 and the remark on Question 9

**Theorem 3, proof [P].**

1. Repeat §4.5, replacing the proper forcing of (C1) by the given
   ω₁-preserving forcing, and (C2) by the assumed statement.
2. Lemma 2 is a ZFC theorem, so it applies in the extension.
3. Lemma 3 holds for every forcing.
4. The translation of the red alternative (a) uses only [A]³ ⊆ K₀ ⊆ T_{G_e},
   which makes e increasing on A. This needs β ≥ 3; for β ≤ 2 the claim is
   trivial. ∎

**Remark on [Jo18] Question 9 [P, using C].** Suppose ZFC + MA_ω₁ + Axiom W
proves: for every wondrous G, every partition T_G = K₀ ∪ K₁ and every n < ω,
there is a wondrous subgraph H ≤ G with T_H ⊆ K₀ or a blue n-set. (This is
what we take "W → (W, n)³" to mean, by analogy with Axiom W.) Then, in the
extension by (C1):

1. Apply this to G_e and get such an H, or a blue n-set.
2. [Jo18, Proposition 3.6, p. 3533] reads: "(ZFC + MA_ω₁). For any wondrous
   graph G and any ordinal α<ω₁ there is A ∈ [V_G]^α with [A]² ⊆ E_G." Apply
   it to H. This gives A of type α with [A]² ⊆ E_H ⊆ E_{G_e}.
3. Hence [A]³ ⊆ T_H ⊆ K₀, and e[A] is red of real order type α.
4. By Lemma 3, ZFC would prove λ → (α, n)³ for all α < ω₁ and n < ω, which is
   Problem #70 in reading R.

### 4.8 Proof of Theorem 5 (all real orders)

Throughout, a *real order* is an uncountable linear order into which neither
ω₁ nor ω₁* embeds.

**Lemma 1′ [P; essentially [ErRa56, §7, Lemma 1], as quoted in [Jo18,
Claim 3.3.2]].** Let M be a linear order into which neither ω₁ nor ω₁*
embeds, and let Y ⊆ M be uncountable. Then some r ∈ Y has both
{y ∈ Y : y < r} and {y ∈ Y : y > r} uncountable.

*Proof.*

1. Let Y⁻ = {y ∈ Y : {z ∈ Y : z < y} is countable} and
   Y⁺ = {y ∈ Y : {z ∈ Y : z > y} is countable}. If the lemma fails, then
   Y = Y⁻ ∪ Y⁺, so one of them is uncountable.
2. Suppose Y⁻ is uncountable. Build y_ξ ∈ Y⁻ for ξ < ω₁ by recursion. At
   stage ξ, the set ⋃_{η<ξ} {z ∈ Y : z ≤ y_η} is countable. Choose y_ξ ∈ Y⁻
   outside it; then y_ξ > y_η for all η < ξ. This embeds ω₁ into M, which is
   impossible.
3. The case of Y⁺ symmetrically embeds ω₁*. ∎

**Lemma 2′ [P].** If M is a real order of size ℵ₁ and e : ω₁ → M is a
bijection, then the agreement graph G_e is simply wondrous.

*Proof.* As for Lemma 2, cutting at the point r ∈ e[Y] given by Lemma 1′.
Take A = {ξ ∈ Y : e(ξ) < r} and B = {η ∈ Y : e(η) > r}. ∎

**Lemma 3 for arbitrary orders [P].** Lemma 3 holds verbatim for any linearly
ordered set X ∈ V instead of a set of reals. Its proof uses only finite
sequences from X and a rank function in V.

**The partition tree [P].** This tree is classical (see e.g. [To84]); we
include the short proofs of what we need. Let L be a real order. We may assume |L| = ℵ₁, by
passing to a subset of size ℵ₁: it is still a real order, and a red or blue
set in it is one in L. Fix in V an enumeration L = {l_ξ : ξ < ω₁}, and put
L_α = {l_ξ : ξ < α}.

* For α < ω₁, write x ~_α y if no element of L_α lies between x and y. The
  classes of ~_α on L \ L_α are its maximal convex pieces, the *components*.
  Let 𝒞_α be the set of components, ordered left to right.
* Let T = {(α, C) : α < ω₁, C ∈ 𝒞_α}, ordered by (α, C) ≤_T (β, D) iff α ≤ β
  and D ⊆ C.
* T is a tree whose α-th level is {α} × 𝒞_α. Indeed, for β ≥ α a component D
  of L \ L_β is a convex subset of L \ L_α, so it lies in exactly one
  component of L \ L_α.
* These notions are absolute between V and any extension: ~_α is first-order
  over (L, <, L_α), and no new elements of L appear.

**Proof of Theorem 5.** Suppose, towards a contradiction, that a colouring
c ∈ V of [L]³ has no red set of type ω·2+1 and no blue n-set (n ≥ 3).

*Case A: some 𝒞_α is uncountable.*

1. Pick one point s_C in each component C ∈ 𝒞_α, and let S be the set of
   these points.
2. Two distinct points of S are separated by a point of L_α, since otherwise
   they lie in the same component.
3. So s ↦ {d ∈ L_α : d < s} is strictly increasing from S into the cuts of
   the countable set L_α, ordered by inclusion.
4. Fix an enumeration k : L_α → ω. The map sending a cut K to
   Σ_{d ∈ K} 2^{−k(d)} is strictly increasing. So S is isomorphic to an
   uncountable set of reals.
5. Theorem 1 applied to S, with c restricted to [S]³, gives the contradiction.

*Case B: every 𝒞_α is countable.*

1. *T has no uncountable branch in V.* Let ((α, C_α))_{α<ω₁} be a branch.
   * Put S = {l_α : l_α ∈ C_α}.
   * If l_α ∉ C_α, then C_{α+1} = C_α.
   * Suppose S were countable, say S ⊆ L_γ. We show by induction on
     α ∈ [γ, ω₁) that C_α = C_γ.
     * Successor step: l_α ∉ S because α ≥ γ, so l_α ∉ C_α, so
       C_{α+1} = C_α.
     * Limit step δ: every l_η ∈ C_γ with η < δ has η ≥ γ, hence
       l_η ∈ C_η = C_γ and l_η ∈ S, which is impossible. So C_γ ∩ L_δ = ∅.
       Thus C_γ is a convex subset of L \ L_δ that meets C_δ ⊆ C_γ, so
       C_δ = C_γ.
   * Now any x ∈ C_γ has the form l_ξ with ξ ≥ γ, so l_ξ ∈ C_ξ = C_γ and
     l_ξ ∈ S, a contradiction. So C_γ = ∅, which is absurd. Hence S is
     uncountable.
   * For l_α ∈ S, the component C_{α+1} lies entirely on one side of l_α.
   * Suppose uncountably many l_α ∈ S have C_{α+1} to their right. For two
     such α < β, l_β ∈ C_β ⊆ C_{α+1}, so l_α < l_β. This embeds ω₁ into L.
   * Otherwise uncountably many have C_{α+1} to their left, and symmetrically
     ω₁* embeds into L. Both are impossible.
2. *Specialise T.* T has height ω₁, because every L \ L_α is nonempty. It has
   countable levels and, by step 1, no uncountable branch, so it is an
   Aronszajn tree. By [BMR70], the poset of finite partial maps p : T → ω
   that are injective on chains is c.c.c. Let Γ₁ be a generic filter and
   f = ⋃Γ₁. By density f is total, and T = ⋃_{k<ω} f⁻¹(k) with each f⁻¹(k) an
   antichain.
3. *Add MA_ω₁ + Axiom W.* In V[Γ₁] let P be the proper forcing of (C1), and Γ₂
   generic over V[Γ₁]. Then V[Γ₁][Γ₂] ⊨ MA_ω₁ + Axiom W, and
   ω₁^{V[Γ₁][Γ₂]} = ω₁^V, since c.c.c. followed by proper preserves ω₁.
4. *In V[Γ₁][Γ₂], T has no uncountable branch.* Such a branch would meet some
   antichain f⁻¹(k) twice.
5. *In V[Γ₁][Γ₂], L contains no copy of ω₁.* Let (x_ν)_{ν<ω₁} be increasing in
   L.
   * Fix α. All but countably many x_ν avoid the countable set L_α.
   * For those ν, let C_α(ν) ∈ 𝒞_α be the component containing x_ν. The map
     ν ↦ C_α(ν) is non-decreasing into the countable linear order 𝒞_α.
   * A non-decreasing ω₁-sequence in a countable linear order is eventually
     constant. Its values occupy countably many consecutive intervals of
     ω₁, and since cf(ω₁) > ω one of them is unbounded. Let D_α be the
     eventual value.
   * For α < β, eventually x_ν ∈ D_β ∩ D_α, so D_β ⊆ D_α.
   * Hence ((α, D_α))_{α<ω₁} is an uncountable branch of T, contradicting
     step 4.
   * Symmetrically, L contains no copy of ω₁*.
6. *Conclude in V[Γ₁][Γ₂].* L is still uncountable, so it is a real order of
   size ℵ₁. By Lemma 2′ the agreement graph of a bijection e : ω₁ → L is
   simply wondrous. Exactly as in §4.5 steps 5–6, (C2) yields a red subset of
   L of type ω·2+1 or a blue n-subset.
7. *Back to V.* By Lemma 3 for arbitrary orders, applied to the two-step
   forcing, this contradicts the assumption on c. ∎

---

## 5. Scope and limits

* **[P] Not a solution of #70.** The problem asks for all countable β; for
  arbitrary colourings we reach β ≤ ω·2+1, and for the real line itself this
  is a short consequence of [Jo18] (Proposition 0). The first open cell is
  (β, n) = (ω·2+2, 4) in both readings. By Proposition 0, the relations
  ω₁ → (ω·2+2, N)³ for all N would settle that cell for λ as well.
* **[P] Generality.** Theorem 1 covers every uncountable set of reals, and
  Theorem 5 every real order (no ω₁, no ω₁*). The relation is inherited by
  every linear order containing such a suborder. Orders containing ω₁ are
  covered by [Jo18] directly.
* **[H] Other non-special orders.** We do not claim the result for orders of
  uncountable character that embed ω₁* but not ω₁ and contain no suborder of
  the kind covered by Theorem 5. [Jo00, p. 3] calls "a linear order with
  uncountable character into which ω₁ does not embed" a real order, and notes
  that "All real orders do not, however, fall into this latter class, as J.
  Baumgartner demonstrated". The latter class is the one of Theorem 5.
* **[H] Non-special trees.** [Jo08] Problem 2 for arbitrary non-special
  trees remains open as far as we know, and the agreement-graph idea does not
  reach it. Suppose f maps the vertices of a wondrous graph G into a tree T so
  that every edge {α < β} has f(α) <_T f(β).
  * Each fibre of f is independent, hence countable: applying condition (3)
    of wondrousness inside an uncountable set gives an edge in it.
  * Take X = V_G in the definition of wondrous, with witnesses A and (b_ξ),
    and fix k such that |b_ξ| = k for uncountably many ξ.
  * If α ∈ A and α < b_ξ, then f(α) lies below one of the k nodes of f[b_ξ].
    So every finite subset of f[A] lies below k nodes and is covered by k
    chains. Hence f[A] has no antichain of k+1 elements.
  * By Dilworth's theorem for posets of finite width, f[A] is a union of k
    chains. Since f[A] is uncountable, T has an uncountable chain, hence an
    uncountable branch.

  Non-special trees without uncountable branches, such as σℚ, therefore admit
  no such map.

---

## 6. References

* **[Ba73]** J. E. Baumgartner, *All ℵ₁-dense sets of reals can be
  isomorphic*, Fund. Math. 79 (1973), 101–106. Used only in an [H] remark
  (§4.0).
* **[Bl81]** A. Blass, *A partition theorem for perfect sets*, Proc. Amer.
  Math. Soc. 82 (1981), 271–277. DOI 10.1090/S0002-9939-1981-0609665-0.
* **[BMR70]** J. E. Baumgartner, J. Malitz, W. Reinhardt, *Embedding trees in
  the rationals*, Proc. Nat. Acad. Sci. U.S.A. 67 (1970), 1748–1753. DOI
  10.1073/pnas.67.4.1748. It shows that a tree of height ω₁ and size ℵ₁
  without uncountable branches is specialised by the c.c.c. poset of finite
  partial maps into ω that are injective on chains. See also T. Jech, *Set
  Theory* (3rd ed., 2003), Ch. 16, on MA_ℵ₁ and special Aronszajn trees.
* **[BH73]** J. Baumgartner, A. Hajnal, *A proof (involving Martin's axiom) of
  a partition relation*, Fund. Math. 78 (1973), 193–203.
* **[Er87]** P. Erdős, *Some problems on finite and infinite graphs*, Logic and
  Combinatorics (Arcata 1985), Contemp. Math. 65 (1987), 223–228. Rényi
  archive scan 1987-28: https://www.renyi.hu/~p_erdos/1987-28.pdf (Problem 3
  on p. 223).
* **[ErRa56]** P. Erdős, R. Rado, *A partition calculus in set theory*, Bull.
  Amer. Math. Soc. 62 (1956), 427–489. Theorem 31.
* **[Ga68]** F. Galvin, *Partition theorems for the real line*, Notices Amer.
  Math. Soc. 15 (1968), 660; Erratum 16 (1969), 1095. Cited through
  [Bl81, p. 271 and reference 3]; not seen by us.
* **[Jo00]** A. L. Jones, *A short proof of a partition relation for triples*,
  Electron. J. Combin. 7 (2000), #R24. Open access.
* **[Jo08]** A. L. Jones, *Partitioning triples and partially ordered sets*,
  Proc. Amer. Math. Soc. 136 (2008), 1823–1830. DOI
  10.1090/S0002-9939-07-09170-8.
* **[Jo18]** A. L. Jones, *Even more on partitioning triples of countable
  ordinals*, Proc. Amer. Math. Soc. 146 (2018), 3529–3539. DOI
  10.1090/proc/13503.
* **[To83]** S. Todorčević, *Forcing positive partition relations*, Trans.
  Amer. Math. Soc. 280 (1983), 703–720.
* **[To84]** S. Todorčević, *Trees and linearly ordered sets*, in Handbook of
  Set-Theoretic Topology, North-Holland, 1984, 235–293. Cited only as a
  general reference for partition trees.
* **[OMA]** open-math-agents, Lean proofs written by AI agents, not
  peer-reviewed: https://github.com/lefttosolve2/open-math-agents (read
  2026-12-21). Files named in §2: pull request #19606 (merged 2026-11-28);
  `reductions/Erdos70.erdos_70.R2.lean` (commit `c58c53d4`, 2026-12-09);
  `reductions/Erdos70.erdos_70.R3.lean` (commit `2537f74d`, 2026-12-09);
  `proofs/Erdos70.erdos_70.variants.omega_times_two_four.lean` (commit
  `e3ade90b`, 2026-12-01).
* **[FC]** Formal Conjectures, `FormalConjectures/ErdosProblems/70.lean`
  (google-deepmind/formal-conjectures, main branch, read 2026-12-21).
