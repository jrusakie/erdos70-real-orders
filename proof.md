# Erdős Problem #70 in the real-line reading: λ → (ω·2+1, n)³ for every n

Juan Rusakiewicz (@jrusakie), with AI assistance. 21 December 2026.

**Status of this note.** This note gives a partial result. It does **not**
settle Erdős Problem #70. It proves the case β ≤ ω·2+1, every n < ω, in the
reading where 𝔠 is the order type of the real line. That case was open for
n ≥ 5. After it, the open part of the problem is the same in both readings:
β ≥ ω·2+2 and n ≥ 4.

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

**Reading R.** 𝔠 = λ, the order type of ℝ. This is the reading formalised in
Formal Conjectures (`Erdos70.RealCardinalRamsey3`, `Erdos70.erdos_70`): "𝔠 is
the order type of the real numbers with their usual order (written λ in
[ErRa56])". It is also the historically faithful reading [C]:

* Erdős's source [Er87, p. 223, Problem 3] says "c → (ω+n,4)³ is an old result
  of Rado and myself".
* That result is [ErRa56, Theorem 31], which concerns real orders. [Jo08,
  p. 1823]: "Theorem 1 (P. Erdős and R. Rado, [2]). If L is a real order, then
  L → (ω+m, 4)³ for each m<ω."
* The ω₁-version was first proved in 1986. [Jo08, p. 1823]: "In particular,
  this implies that ω₁ → (ω + m, 4)³ for all m<ω, a previously unknown fact."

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
* ℝ → (ω)¹_ω holds (Lemma 0 below; also [Jo00, p. 4]: "the character of the
  real line ℝ is 2^ω (as every anti-well-founded suborder of ℝ is countable)").
* So λ → (ω·2+1, 4)³ and λ → (ω+m, n)³ were known.
* λ → (ω·2, 5)³ was open:
  * [Jo00, Question 2, last page]: "In particular, does ℝ → (ω+ω, 4)³?" This
    was answered by [Jo08] (a).
  * [Jo08, §4, p. 1829]: "Unfortunately, we have been unable to extend our
    proof to arbitrary non-special trees. This asymmetry leaves us with the
    following unbalanced pair of open problems. Problem 1. Does
    ω₁ → (ω + ω + 2, 4)³? Problem 2. Does n.s. tree → (ω + ω, 5)³?"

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

**Remark [P].** The Formal Conjectures variant
`Erdos70.erdos_70.variants.omega_times_two_four`, i.e.
`RealCardinalRamsey3 (ω * 2) 4`, is tagged `research open`. It is a
consequence of [Jo08] (a) together with Lemma 0: take an initial segment of
type ω·2 of the red set of type ω·2+1. It is also a special case of
Theorem 1 below.

---

## 3. Results

**Theorem 1 [P, using C1 and C2 below].** Let X ⊆ ℝ be uncountable and n < ω.
Then X → (ω+ω+1, n)³. In particular λ → (β, n)³ for every β ≤ ω·2+1 and every
n < ω.

*New content.* The cases ω·2 ≤ β ≤ ω·2+1 with n ≥ 5 were open. They form the
real-line case of [Jo08] Problem 2 (in fact a strengthening, with ω·2+1 and
every n). Theorem 1 also holds verbatim for every linear order containing an
uncountable subset order-isomorphic to a set of reals.

**Corollary 2 [P].** In both readings, Erdős Problem #70 has a positive answer
for all β ≤ ω·2+1 and all 2 ≤ n < ω. The unresolved region is, in both
readings, exactly β ≥ ω·2+2 and n ≥ 4.

**Theorem 3 (transfer principle) [P, using C2].** Let β < ω₁ and n < ω. Suppose
some forcing notion that preserves ω₁ forces the following: for every
wondrous graph G and every partition T_G = K₀ ∪ K₁ of its triangles, there is
A ⊆ V_G of order type β with [A]³ ⊆ K₀, or B ∈ [V_G]ⁿ with [B]³ ⊆ K₁. Then
every uncountable X ⊆ ℝ satisfies X → (β, n)³.

Consequently, a positive answer to [Jo18] Question 9 would settle Problem #70
positively in reading R. Jones notes that it would also do so for ω₁, hence in
reading C. Question 9 asks: "Does it follow from ZFC+MA_ω₁+Axiom W that
W → (W,n)³ for all n<ω?" (See §4.6.)

---

## 4. Proofs

### 4.1 Jones's definitions and the two results we use [C]

All quotations are from [Jo18].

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

*Proof.* Work in V[G] for a V-generic filter G ⊆ P.

1. *Blue sets.* Every finite subset of X lying in V[G] already lies in V (by
   induction on its size). The predicate "c ≡ 1 on [S]³" for a finite S is
   evaluated in the same way in V and V[G]. So V[G] has no blue n-subset of X.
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
6. *𝒯 is the same tree in V[G].* It consists of finite sequences from X, which
   all lie in V, and its defining conditions are evaluated in the same way in
   V and V[G].
7. *No branch in V[G].* An infinite branch of 𝒯 in V[G] would give, through
   ρ ∈ V ⊆ V[G], an infinite strictly decreasing sequence of ordinals, which
   is impossible. So V[G] has no red subset of X of type β. ∎

### 4.5 Proof of Theorem 1

1. *Setup.* Let X ⊆ ℝ be uncountable, n < ω and c : [X]³ → {0,1}. If n ≤ 2,
   any n-element subset of X is blue, since it has no 3-element subsets. Let
   n ≥ 3, and suppose towards a contradiction that c has neither a red set of
   order type ω·2+1 nor a blue n-set.
2. *The forcing.* Let P be the proper forcing notion of (C1), and G ⊆ P a
   V-generic filter. Then V[G] ⊨ ZFC + MA_ω₁ + Axiom W. Since P is proper,
   ω₁^{V[G]} = ω₁^V.
3. *X stays uncountable.* An injection ω₁^V → X lying in V remains an
   injection in V[G], so X is uncountable in V[G]. Also X ⊆ ℝ^{V[G]}, and the
   order between two elements of X is the same in V and V[G].
4. *In V[G]: the graph.* Choose X′ ⊆ X with |X′| = ℵ₁ and a bijection
   e : ω₁ → X′. By Lemma 2, applied in V[G], the agreement graph G_e is
   wondrous.
5. *In V[G]: the colouring.* For i ∈ {0, 1} put
   K_i = { t ∈ T_{G_e} : c(e[t]) = i }. Each e[t] is a 3-element subset of
   X′ ⊆ X, so this is a partition of T_{G_e}.
6. *In V[G]: apply (C2).* Since V[G] ⊨ MA_ω₁ + Axiom W, one of the following
   holds.
   * **(a)** Some A ⊆ ω₁ of order type ω·2+1 has [A]³ ⊆ K₀. Then
     [A]² ⊆ E_{G_e}: every pair of A lies in a triple of A, which is a
     triangle. So e is strictly increasing on A. Hence e[A] ⊆ X has order type
     ω·2+1 in the order of ℝ. Every 3-element subset of e[A] is e[t] for some
     t ∈ [A]³ ⊆ K₀, so c ≡ 0 on [e[A]]³. Thus e[A] is a red set of type ω·2+1.
   * **(b)** Some B ∈ [ω₁]ⁿ has [B]³ ⊆ K₁. Then e[B] is an n-element subset of
     X with c ≡ 1 on [e[B]]³, a blue n-set.
7. *Contradiction.* Either way, V[G] contains a red subset of X of type ω·2+1
   or a blue n-subset of X. This contradicts Lemma 3.
8. *Consequences.* Hence X → (ω+ω+1, n)³. For β ≤ ω·2+1, the unique initial
   segment of type β of a red set of type ω·2+1 is red. Applied to X = ℝ this
   gives λ → (β, n)³. ∎

*Remark on rigour.* "Let G be V-generic" is the usual shorthand. Formally, the
argument shows that the statement "c has a red set of type ω·2+1 or a blue
n-set" is forced by every condition of P. Lemma 3 shows that its negation
would also be forced. This is the same metamathematical form as [Jo18,
Lemma 5.1] and [BH73].

**Corollary 2, proof [P].**

* Reading R is Theorem 1 with X = ℝ.
* Reading C is (C2) via [Jo18, Prop. 5.2], as in §2.
* The region β ≥ ω·2+2, n ≥ 4 is not covered by any result known to us. Its
  first cell (ω·2+2, 4) is [Jo18] Question 1 in reading C. In reading R it
  is the real-line analogue of the same question. ∎

### 4.6 Proof of Theorem 3 and the remark on Question 9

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

---

## 5. Scope and limits

* **[P] Not a solution of #70.** The problem asks for all countable β; we
  reach β ≤ ω·2+1. The first open cell is (β, n) = (ω·2+2, 4) in both
  readings.
* **[P] Generality.** Theorem 1 applies to every uncountable set of reals.
  Hence it applies to every linear order that contains one. Orders containing
  ω₁ are covered by [Jo18] directly.
* **[H] General real orders.** We do not claim Theorem 1 for arbitrary real
  orders or non-special linear orders, for instance Aronszajn lines. The
  argument needs the order to keep, in the forcing extension, the splitting
  property of Lemma 1 for uncountable subsets. For subsets of ℝ that is
  automatic; in general we have not checked it.
* **[H] Non-special trees.** [Jo08] Problem 2 for arbitrary non-special trees
  remains open as far as we know. The agreement-graph idea fails there.
  Suppose f maps a wondrous graph into a tree T so that edges go to increasing
  comparable pairs. In the wondrousness condition (3), for uncountably many ξ
  the finite set b_ξ must have the same size k. Then all earlier vertices of A
  map below k nodes, that is into k branches. So f[A] is covered by k chains
  and T has an uncountable branch. Trees such as σℚ have none.

---

## 6. References

* **[BH73]** J. Baumgartner, A. Hajnal, *A proof (involving Martin's axiom) of
  a partition relation*, Fund. Math. 78 (1973), 193–203.
* **[Er87]** P. Erdős, *Some problems on finite and infinite graphs*, Logic and
  Combinatorics (Arcata 1985), Contemp. Math. 65 (1987), 223–228. Rényi
  archive scan 1987-28: https://www.renyi.hu/~p_erdos/1987-28.pdf (Problem 3
  on p. 223).
* **[ErRa56]** P. Erdős, R. Rado, *A partition calculus in set theory*, Bull.
  Amer. Math. Soc. 62 (1956), 427–489. Theorem 31.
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
* **[FC]** Formal Conjectures, `FormalConjectures/ErdosProblems/70.lean`
  (google-deepmind/formal-conjectures, main branch, read 2026-12-21).
