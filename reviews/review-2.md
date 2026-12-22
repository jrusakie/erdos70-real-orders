# Review 2: independent referee report and how each point was handled

* **Reviewer:** a fresh AI agent (Claude Opus 5.5). It was given only
  `proof.md` and the primary sources. It was told not to read the README, the
  research diary, review 1 or the git history.
* **Version reviewed:** commit `a1727bd` (Proposition 0, Theorems 1–5,
  Corollaries 2 and 2′, and the remarks on Jones's proof).
* **Verdict:** ACCEPT WITH MINOR FIXES. It found no mathematical error, and
  it confirmed the gap in [Jo18, Prop. 4.3] and the repair.

## Resolution

| # | Status | What was done (commit `d9651e9`) |
|---|--------|---------------|
| 1 | Fixed | "Reflection is not available" is removed. The Status, the "What is new" paragraph of Theorem 1 and the remarks in §4.0 now say that reflection does not apply directly in ZFC, but that it gives a second, heavier proof of Theorem 1 with a forcing of Baumgartner's axiom and Lemma 3. Theorem 5 is presented as the part that needs the new method, with the Countryman and Aronszajn-line remarks. |
| 2 | Fixed | Lemma 1′ is credited to [ErRa56, §7, Lemma 1], as quoted in [Jo18, Claim 3.3.2]. Lemma 2 now says that its cut is the argument of Case 3.3.3 of [Jo18, Lemma 3.3]. The absoluteness argument is described as standard. The new idea is stated as applying Proposition 4.3 to gated graphs, plus the specialisation for Theorem 5. |
| 3 | Fixed | After Theorems 1 and 5 and in Corollary 2′, the note says what [Jo08] already gives. The new cases are (ω·2, n)³ and (ω·2+1, n)³ for n ≥ 5, and (iii) in Corollary 2′. |
| 4 | Fixed | Theorem 4 credits Galvin [Ga68] (quoted via [Bl81, p. 271]) and says it may be folklore. The optional strengthening was added: the theorem now also covers Lebesgue-measurable K₀, with the corresponding Blass sentence quoted. |
| 5 | Fixed | The Status and §4.1 say that the gap is already present for the complete graph on ω₁, so it also affects the proof of [Jo18, Prop. 5.2]. The labels of Proposition 0, Corollary 2 and Theorems 1 and 5 refer to the repair. A Crossref check found no erratum; MathSciNet was not checked. |
| 6 | Fixed | §4.1 now writes out the full case table of the final step. Remark 1 separates the general i_e problem from the degenerate triangle case. Remark 3 uses [Ȳ]³ ⊆ K₁ ∩ T_H and quotes Jones's sentence, which holds only for n ≥ 3. The validity of pressing down is explained. Optional item (e) was not adopted. |
| 7 | Fixed | The [OMA] dates are aligned: the cell (ω·2, 4) since 2026-11-28, and every β ≤ ω·2 since 2026-12-09. The commit hash of R3 (`2537f74d`) is given. |
| 8 | Fixed | The Blass quotations are verbatim, with p for ρ and insertions in brackets. The note explains that its Δ is the level of Blass's Δ. |
| 9 | Fixed | §4.1 now reads "unless stated otherwise". |
| 10 | Fixed | The specialisation fact states its hypotheses (height ω₁, size ℵ₁). The [BMR70] entry gives the DOI and the poset. We could not obtain the paper or Jech's book to give a theorem number, so CHECKS.md keeps the textbook check. |
| 11 | Fixed | The partition tree is labelled [P] and credited as classical, with [To84] as a general reference. |
| 12 | Fixed | §4.6, step 1 is rewritten through the order-preserving homeomorphism φ and the pulled-back open partition of [2^ω]³. |
| 13 | Fixed | The limit ordinal in §4.8 is now δ. Cantor space is 2^ω in §4.6. In §4.1, β and γ are declared to be vertices, following Jones, and C is called "Jones's set C". |
| 14 | Fixed | "Lemma 3 for arbitrary orders" and "The partition tree" now carry [P]. Theorem 1's label refers to C2 as repaired. The Question 9 quotation gives p. 3539. |
| 15 | Fixed | §4.1 states exactly what was checked: Proposition 4.3 in full, by us and by both referees, and Lemma 4.2 read through by this referee. |

## Report (verbatim)

## Referee report: `Erdos70/proof.md` (version dated 21 December 2026)

**Scope.** I read `proof.md` and the five supplied text extractions in full. Where an extraction is garbled at a quoted formula, I checked the PDF page image: Er87 p. 223; Bl81 pp. 271, 273, 274; Jo18 pp. 3536–3537; Jo08 p. 1826; Jo00 pp. 3, 7. Per the brief, I did not read README.md, RESEARCH.md, SUBMISSION.md, CHECKS.md, reviews/ or the git history. I consulted no online source and modified nothing in `Erdos70`.

## Verdict: ACCEPT WITH MINOR FIXES

I found no mathematical error in any proof of the note. Proposition 0, Lemmas 0–3, 1′ and 2′, Theorems 1, 3, 4 and 5, and Corollaries 2 and 2′ are correct as written. The gap claimed in the published proof of [Jo18, Proposition 4.3] is real, and the added condition (3) repairs it completely; I redid the whole case check (issue 6). Every quotation and page number I could check against the sources is right; two Blass quotations are adapted without saying so.

The fixes needed concern framing and credit, not correctness:

- **Reflection.** "Reflection is not available" is too strong for Theorem 1. Theorem 1 also follows from Proposition 0 and Lemma 3 by passing to a model of Baumgartner's axiom. Theorem 5 is where the new method is really needed.
- **Missing credit.** Three things are not credited:
  - the Erdős–Rado cut lemma behind Lemmas 1′ and 2′ (Jones already uses it in his Lemma 3.3);
  - Galvin's n ≤ 3 perfect-set theorem behind Theorem 4;
  - what [Jo08] already gives for the classes of Theorems 1 and 5 and Corollary 2′.
- **Jones's main theorem.** The note should say that the repaired gap sits in the proof of Jones's main theorem itself.

No issue is fatal or major.

---

## Issues

### 1. "Reflection is not available" is overstated for Theorem 1

- **Location:** Status item 2; §3, "New content" after Theorem 1; heading of the [H] remark in §4.0.
- **Severity:** minor. It is about novelty framing, not correctness, but it is the highest-priority fix.
- **What is wrong.** The note already combines forcing with Lemma 3, which holds for every forcing. The same combination gives a second proof of Theorem 1 by reflection:
  1. **ZFC step.** Every uncountable X ⊆ ℝ has a subset X₃ of size ℵ₁ that is order-isomorphic to an ℵ₁-dense set of reals.
     - Take X₁ ⊆ X of size ℵ₁ and delete the countably many points that are not two-sided condensation points of X₁.
     - Take a countable D ⊆ X₃ that meets every rational interval meeting X₃. Then D ≅ ℚ.
     - With ψ : D ≅ ℚ, the map x ↦ sup ψ[{d ∈ D : d < x}] embeds X₃ onto an ℵ₁-dense set.
  2. **Forcing step.** Baumgartner's axiom BA ("all ℵ₁-dense sets of reals are isomorphic") holds in an ω₁-preserving extension of any model.
     - First force CH with a countably closed collapse.
     - Then force 2^ℵ₁ = ℵ₂ with a collapse whose conditions have size ℵ₁; it adds no new subsets of ω₁.
     - Then run Baumgartner's ccc iteration (J. Baumgartner, *All ℵ₁-dense sets of reals can be isomorphic*, Fund. Math. 79 (1973) 101–106). Each intermediate stage is a forcing of size ℵ₁ over a CH model, so CH holds there and Baumgartner's single-step ccc lemma applies.
     - Under BA, A ≅ −A for every ℵ₁-dense A, so X₃ has an order-reversing bijection onto itself.
     - This is standard; check the details if the note mentions it.
  3. **Conclusion.** In that extension X is still uncountable. Proposition 0 with L = X₃, using [Jo18, Prop. 5.2] (a ZFC theorem), gives a red set of type ω·2+1 or a blue n-set inside X₃ ⊆ X. Lemma 3 then brings it back to V.

  So reflection does reach every uncountable set of reals once an ω₁-preserving forcing is allowed. It does **not** reach Theorem 5, for two reasons:
  - A Countryman line stays Countryman and uncountable in every ω₁-preserving extension, so none of its uncountable suborders ever embeds in its reverse.
  - Case B of §4.8 covers all Aronszajn lines, and no ω₁-preserving extension adds an uncountable separable suborder there. A countable dense D would lie in some L_α, and then each component in 𝒞_α would contain at most two points of the suborder.
- **Fix.**
  - Reword along these lines: "In ZFC, reflection does not apply directly: consistently, some uncountable X ⊆ ℝ has no uncountable subset that reverses into X. Combined with Lemma 3 and a forcing of Baumgartner's axiom it gives a second, heavier proof of Theorem 1, but it cannot reach Theorem 5."
  - Present Lemma 2 as the direct route to Theorem 1 that avoids BA.
  - Present Theorem 5 (Case B, Aronszajn-type orders) as the part that genuinely needs the agreement-graph and specialisation method.
  - The [H] remark in §4.0 is correct as stated (under CH).

### 2. Credit for Lemma 1′ and for the cut argument of Lemmas 2 and 2′; "new ingredients"

- **Location:** Status item 2 ("The new ingredients are Lemma 2 …, an absoluteness argument …"); §4.3; §4.8, Lemmas 1′ and 2′.
- **Severity:** minor (credit).
- **What is wrong.** The same argument appears in [Jo18, Lemma 3.3, Case 3.3.3, p. 3532]:
  - Claim 3.3.2 ("For any A ∈ [Y]^ω₁ there is γ ∈ Y with |A[γ]| = |A^[γ]| = ω₁") is essentially Lemma 1′ for the order ≺. In Case 3.3.3, ≺ restricted to X embeds neither ω₁ nor ω₁*, by ω₁ → (ω₁, ω)².
  - Jones attributes Claim 3.3.2 to Erdős–Rado: "This (and more) was proved by P. Erdős and R. Rado in [3, §7, Lemma 1]".
  - Jones's conclusion, "A[γ] and B^[γ] are simply wondrous witnesses for Y in the subgraph of G(≺) induced on X", is the same cut as in Lemmas 2 and 2′.
  - Lemma 3 is the standard well-founded-tree absoluteness, as the note's own "Remark on rigour" acknowledges.
- **Fix.**
  - Cite [ErRa56, §7, Lemma 1], via [Jo18, Claim 3.3.2], for Lemma 1′.
  - Say that Lemmas 2 and 2′ use the cut argument of [Jo18, Lemma 3.3].
  - Describe the new idea as applying Jones's Proposition 4.3 to an agreement (gated) graph rather than only to the complete graph. For Theorem 5, add the specialisation of the partition tree before forcing.
  - Do not call the absoluteness argument new.

### 3. Say what [Jo08] already gives for these classes

- **Location:** Status items 2 and 4; §3 after Theorem 5 ("it raises their (ω+m, 4)³ to (ω·2+1, n)³"); Corollary 2′.
- **Severity:** minor (overclaim by omission).
- **What is wrong.**
  - Uncountable sets of reals and real orders are non-special. For sets of reals this is Lemma 0's argument; for real orders, [Jo00, p. 3] says they have uncountable character.
  - So [Jo08] (a) and (b) already give (ω·2+1, 4)³ and (ω+m, n)³ for all of them.
  - The new content of Theorems 1 and 5 is exactly the relations (ω·2, n)³ and (ω·2+1, n)³ for n ≥ 5.
  - In Corollary 2′, (i) ⇔ (ii) already follows from [Jo08] (a) together with Lemma 0 and [Jo00, Thm 3]. Only (iii) is new.
  - §2 says this for λ, but not for the general classes.
- **Fix.** Add one sentence after Theorem 1, one after Theorem 5, and one in Corollary 2′.

### 4. Theorem 4: the triple case is Galvin's

- **Location:** §3 after Theorem 4 ("an easy consequence of Blass's perfect-set theorem; we have not found it stated"); §4.6.
- **Severity:** minor (credit), with an optional strengthening.
- **What is wrong.**
  - [Bl81, p. 271] says the theorem "was conjectured by F. Galvin who proved it [3] for n ⩽ 3". The text extraction reads "n < 3", but the page image reads "n ⩽ 3".
  - Theorem 4 uses only n = 3. The perfect-set theorem it needs, including the pattern-canonical form, is therefore Galvin's (Notices AMS 15 (1968) 660; erratum 16 (1969) 1095). Blass's paper is the published proof that the note follows.
  - The consequence may be folklore. Check, for example, Kechris, *Classical Descriptive Set Theory*, §19, and Todorčević, *Introduction to Ramsey Spaces*, before saying it is unstated.
- **Fix.**
  - Credit Galvin and soften the novelty sentence.
  - Optional: Theorem 4 holds verbatim when K₀ is Lebesgue measurable. This follows from the next sentence of [Bl81, p. 271]: "if the pieces are Lebesgue measurable, they become G_δ sets when restricted to [P′]ⁿ … to get a perfect P ⊆ P′ such that the pieces intersected with [P]ⁿ are open in [P]ⁿ".

### 5. The repaired gap is in the proof of Jones's main theorem

- **Location:** Status item 5; §4.1, "Remarks"; label of Proposition 0; Corollary 2.
- **Severity:** minor.
- **What is wrong.**
  - The gap is present even when G is the complete graph on ω₁. Axiom W returns a non-induced H ≤ G[B], so y can contain edges of G[B] outside E_H with i_e = 1.
  - Hence [Jo18, Prop. 5.2], ω₁ → (ω·2+1, n)³, also depends on the repair.
  - So do Proposition 0's consequence for λ, Corollary 2 in both readings, and Corollary 2′.
  - The note only says "which we use".
- **Fix.**
  - Say this explicitly.
  - Before publicising the gap, check for an erratum or a MathSciNet review of [Jo18].
  - Consider contacting the author.

### 6. §4.1 Remarks: include the check and tighten four statements

- **Location:** §4.1, Remarks 1–3.
- **Severity:** cosmetic. The mathematics is right.

**(a) Write out the check.** Remark 2 ends with "One then checks directly". Since this is the note's correction of a published proof, the check should be written out. Put x′ = x ∪ {α} and y′ = y ∪ {β}, with target γ, a ∈ x and b, b′ ∈ y. The ten triple types are covered as follows:

| Triple | Why it lies in K₀ |
|---|---|
| {a, b, b′} and {a, b, β} | (2) for β |
| {α} ∪ e with e ∈ [y ∪ {β}]² | α ∈ A_e, and i_e = 0 by (3) for β |
| {a, b, γ} and {b, b′, γ} | (2) for γ |
| {a, β, γ} | the "otherwise" hypothesis; it is a triangle via [A, B]^{2,1} ⊆ K₀ and {β, γ} ∈ E_H |
| {α, b, γ} | α ∈ A_{{b,γ}}, with {b, γ} ∈ E_H by (3) for γ |
| {α, β, γ} | α ∈ A_{{β,γ}}, with {β, γ} ∈ E_H |
| {b, β, γ} | the "otherwise" hypothesis; it is a triangle by (3) |

The remaining conditions also hold:
- (1) holds, since max y′ = β < γ.
- (3) holds, since [y ∪ {β, γ}]² ⊆ E_H.
- ⟨x′, y′⟩ is ≺-above ⟨x, y⟩, because α > max x and β > max y.

All cases go through.

**(b) Remark 1 ("Conditions (1) and (2) give neither").** This is right for i_e = 0. For the triangle condition, however, (2) for β and for γ already puts [y ∪ {β}]² and [y ∪ {γ}]² inside E_G, unless x = ∅ and |y| = 1. Say that the triangle problem arises only in that degenerate case, while the i_e problem is general.

**(c) Remark 3.**
- Write "[Ȳ]³ ⊆ K₁ ∩ T_H". The inductive hypothesis is applied to H with the restricted partition; [Ȳ]³ ⊆ K₁ alone only gives [Ȳ]² ⊆ E_G.
- The remark would be sharper if it quoted Jones's sentence after Prop. 4.3 (p. 3536): "having [B]³ ⊆ K₁ in (b) also implies that [B]² ⊆ E_G". That sentence is false for n = 2.

**(d) Pressing down.** "The pressing-down step is unchanged" is correct, but add one line saying why it is valid.
- V_H need not be stationary in ω₁.
- It works because y_β ⊆ V_H ∩ β, so Fodor applies on V_H ≅ ω₁.
- x_β ranges over the countable set [A]^{<ω}.

**(e) Optional.** The literal analogue of [Jo08, Lemma A, (3)] would be "[y ∪ {β}]² ⊆ E_{G[B]}, with i_e = 0 there". That is weaker than "⊆ E_H" and also suffices.

### 7. The [OMA] dates are inconsistent

- **Location:** Status item 1 vs §2.
- **Severity:** cosmetic.
- **What is wrong.**
  - Item 1 says the transfer "for β ≤ ω·2 … has been public since November 2026".
  - By §2, the November file (R1, PR #19606, merged 2026-11-28) covers only the cell (ω·2, 4). The statement for all β ≤ ω·2 (R2, `transfer_core_omega2`) is dated 2026-12-09.
  - R3.lean is cited without a commit hash.
- **Fix.** Align the dates and give a commit hash for R3. I could not verify any [OMA] or [FC] content.

### 8. Blass quotations are adapted inside quotation marks

- **Location:** §4.6, items 4–6.
- **Severity:** cosmetic.
- **What is wrong.**
  - Item 6 quotes the Polarized Theorem as "there exist perfect trees T′ ⊆ T". The original (p. 274) reads "perfect trees T′ᵢ ⊆ Tᵢ" and uses bold **n**-sets and **T**.
  - Items 4–6 replace Blass's ρ by p, and item 4 also replaces α by a.
  - In item 4, Blass's Δ(α, β) is "the highest common node" (p. 273). The note's Δ, defined at the start of §4.6, is an integer: the level of that node.
- **Fix.**
  - Quote verbatim and then specialise ("for r = 1, writing T for T₀"), or put the changes in brackets.
  - State that the note's Δ is the length of Blass's Δ.

### 9. "All quotations are from [Jo18]"

- **Location:** §4.1, first line.
- **Severity:** cosmetic.
- **What is wrong.** Remark 2 quotes [Jo08].
- **Fix.** Add "unless stated otherwise".

### 10. The specialisation fact needs its hypotheses

- **Location:** §3 after Theorem 5 ("trees without uncountable branches can be specialised by a c.c.c. forcing"); the [BMR70] reference entry.
- **Severity:** cosmetic.
- **Fix.**
  - Add "of height ω₁ and size ℵ₁ (e.g. Aronszajn trees)", as the reference entry already does.
  - Give a precise theorem number in [BMR70] or in Jech (3rd ed.) rather than "Ch. 16".

### 11. The partition tree is classical

- **Location:** §4.8; Status item 2.
- **Severity:** cosmetic.
- **Fix.** Cite a standard source for the partition tree of a linear order or an Aronszajn line, e.g. Todorčević's 1984 survey "Trees and linearly ordered sets". The new point is to specialise the tree before forcing MA_ω₁ + Axiom W.

### 12. Wording of §4.6, step 1

- **Location:** §4.6, step 1 ("a perfect tree T ⊆ 2^{<ω} whose set of paths is P′").
- **Severity:** cosmetic.
- **What is wrong.** P′ ⊆ ℝ is not a set of paths.
- **Fix.** Say that the order-preserving homeomorphism φ : C → P′ induces a homeomorphism [C]³ → [P′]³, so the pulled-back partition of [C]³ is open. Then work with T = 2^{<ω}.

### 13. Notation clashes

- **Severity:** cosmetic.
- **What is wrong.**
  - λ is both the order type of ℝ and a limit ordinal (§4.8, Case B, step 1).
  - C is Cantor space (§4.6), a component (§4.8), and Jones's C ∈ [V_H]^{ω₁} (§4.1).
  - β is both an order type and a vertex (§4.1, Remarks).
  - Blass's ρ is written p.
- **Fix.** Rename.

### 14. Labels and page references

- **Severity:** cosmetic.
- **Fix.**
  - "Lemma 3 for arbitrary orders" and "The partition tree" (§4.8) have no label. Mark them [P].
  - Theorem 1's label should read "C2 as repaired in §4.1".
  - The Question 9 quotation in §3 has no page. It is p. 3539.

### 15. Scope of "We checked Jones's proof"

- **Location:** §4.1, Remarks, first sentence.
- **Severity:** cosmetic. None of the points below affects the note.
- **Background.** Proposition 4.3 uses Lemma 4.2 for arbitrary wondrous graphs. I read through the proof of Lemma 4.2 and found nothing that fails for non-complete graphs. It has two presentational slips:
  - Subclaim 4.2.2.1 does not state [A, B]^{1,1} ⊆ E_G. This is needed for "[A]² ⊆ E_G" in the step n = 0, and only the construction supplies it (D is chosen adjacent to C).
  - Claims 4.2.2 and 4.2.3 write [ω₁] where [V_G] is meant.

  Separately, in Prop. 3.6 (used only in §4.7), Z must be chosen above Y.
- **Fix.** State exactly what was checked: Proposition 4.3 in full, and Lemma 4.2 read through.

---

## Parts verified as correct

**1. Proposition 0 (§4.0).**
- Ramsey's theorem for triples.
- The monotone-subsequence lemma with M = (m−1)²+1; the (u_i, v_i) argument is right.
- The colouring d.
- Step 4: if f is monotone on every triple of A, it is monotone on A; the argument via the two least elements works.
- The red case, including σ∘f when f is decreasing.
- The blue case: monotone B₁, the auxiliary colouring, and a homogeneous B₂ make f[B₂] or σ[f[B₂]] blue.
- The trivial cases β ≤ 2 and n ≤ 2.
- Only σ restricted to f[ω₁] is used.

**2. Lemma 0**, and the remark that (ω·2, 4)³ follows from [Jo08] (a). The [FC] tag itself is unverified.

**3. §4.1.**
- The [P] check that simply wondrous implies wondrous.
- All quotations and their pages: 3530, 3531, 3533, 3534, 3536, 3537.
- The Remarks. The gap is real; I confirmed it on the page image of p. 3537. Condition (3) repairs it completely:
  - ⟨∅, ∅⟩ is good.
  - Claim 4.3.3 uses only (1)–(2).
  - Maximal good pairs exist (by dependent choice).
  - Pressing down is valid.
  - The final step works: all ten triple types (issue 6a), then Axiom W on H[C] with |x|+|y| colours, then Claim 4.3.1.
- The comparison with [Jo08, Lemma A, p. 1826] is verbatim; I checked the page image.
- The n = 2 remark is correct.

**4. Lemmas 1 and 2, and the Remark [C] on gated graphs.**
- The gated-graph quotation (p. 3531) is accurate.
- G(≺) = G_e, and the term "Sierpiński graph" is used correctly.
- The [H] remark on the disagreement graph and [Jo18, Lemma 3.3] is correct.

**5. Lemma 3.**
- Finite subsets of a ground-model set lie in V.
- The tree 𝒯 is built from h : ω → β, and its branches correspond to red sets of type β.
- The rank function lies in V, and 𝒯 is the same tree in V[Γ], so no branch is added.
- No preservation of ω₁ is needed.
- The extension to arbitrary linear orders is correct.

**6. §4.5 (Theorem 1).**
- A proper forcing preserves ω₁.
- X stays an uncountable set of reals with the same order.
- Lemma 2 holds in V[Γ], and the partition is well defined.
- (C2) applies in V[Γ] ⊨ MA_ω₁ + Axiom W.
- Alternative (a) gives [A]² ⊆ E_{G_e}, so e is increasing on A.
- The contradiction with Lemma 3 follows.
- The "Remark on rigour" is correct.

**7. Corollary 2.** n ≤ 3 is trivial, so the uncovered region "β ≥ ω·2+2, n ≥ 4" is right, given the cited literature.

**8. Corollary 2′.** The proof is correct. I checked the [Jo00, Thm 3, p. 7] quotation on the page image.

**9. Theorem 3 and the Question 9 remark.**
- Reading "W → (W, n)³" as "there is a non-induced H with T_H ⊆ K₀" is the weakest natural reading, so the remark is robust.
- The quotations of Prop. 3.6 (p. 3533) and of Question 9 are accurate.

**10. Theorem 4.**
- Blass items 1–2 (p. 271), 3–5 (p. 273) and 6 (p. 274) are on the stated pages and accurate in substance; issue 8 covers the adaptations.
- The reduction (Mycielski step, Cantor set, skew subtree) works:
  - subtrees of skew trees are skew;
  - patterns depend only on the paths, so p_A-homogeneity survives the second pruning.
- Triples have exactly two patterns, and the two cannot coincide.
- The splitting formula Δ(x_i, x_j) = min_{i ≤ l < j} d_l holds.
- Both constructions in step 5 work.
- Step 8 works:
  - in a perfect tree, every path meets infinitely many forks, so (Q, <) ≅ (C, <_lex);
  - the eventually-zero sequences other than 0^∞ form a copy of ℚ.

**11. Theorem 5.**
- Lemma 1′ (the ω₁-recursion) and Lemma 2′ are correct.
- The partition tree: components are convex, the levels are as stated, and everything is absolute.
- Case A works: map each point to its cut of L_α, send the cut to Σ 2^{−k(d)}, then apply Theorem 1.
- Case B, step 1:
  - Successor step: l_α ∉ C_α implies C_{α+1} = C_α.
  - Limit step: C_γ ∩ L_λ = ∅ implies C_λ = C_γ.
  - This forces C_γ = ∅, a contradiction.
  - Each C_{α+1} lies on one side of l_α, so ω₁ or ω₁* embeds into L.
- Step 2: T is Aronszajn, the BMR poset is ccc, f is total by density, and its fibres are antichains.
- Step 3: a ccc forcing followed by a proper one preserves ω₁.
- Step 4 is correct.
- Step 5:
  - The map is eventually constant, by the regularity of ω₁.
  - D_β ⊆ D_α.
  - This gives an uncountable branch.
- Steps 6–7 are correct.

**12. Quotations in §§1–2, 4.3 and 5.**
- Er87, p. 223 (checked on the page image).
- Jo00, three quotations on p. 3 (page image), and Question 2 on p. 9.
- Jo08, p. 1823: Theorem 1, "a previously unknown fact", and the abstract.
- Jo08, p. 1825, and §4, p. 1829.
- Jo18, Proposition 5.2 and Question 1, p. 3538.
- Milner–Prikry, PAMS 97 (1986), and "Jones dates it 1987".
- I found no wrong page anywhere.

**13. [H] remarks.** None is false.
- The CH construction in §4.0 works: diagonalise against the ℵ₁ monotone functions; only countably many level sets are non-degenerate intervals.
- The disagreement-graph remark is correct.
- The Countryman remark is correct.
- The §5 argument on non-special trees is correct:
  - each fibre is independent, hence countable;
  - f[A] has width at most k;
  - Dilworth's theorem for finite width applies;
  - the σℚ example is right.

---

## Not verified (outside the supplied sources)

- The wording on erdosproblems.com.
- The [FC] docstring, commit and tag.
- The [OMA] files, pull request, commits and dates.
- The erdosproblemaday.com report.
- The DOIs and the Rényi URL.
- The contents of [ErRa56], [BMR70], [To83] and [BH73]. As far as I know, the note uses their standard statements correctly.
- [Jo18] Lemmas 3.4, 3.5 and 4.1: I did not re-prove them.
