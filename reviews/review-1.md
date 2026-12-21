# Review 1: independent referee report and how each point was handled

* **Reviewer:** a fresh AI agent (Claude Opus 5.5). It was given only `proof.md`
  and the primary sources, not the author's notes.
* **Version reviewed:** the first version of the note, with Theorems 1 and 3
  and Corollary 2. Proposition 0, Theorems 4 and 5 and Corollary 2′ were
  added later and are covered by Review 2.
* **Language:** the report was written in Spanish. Below is a faithful
  English translation, followed by the resolution of each point.

## Report (translated)

**Verdict: ACCEPT WITH MINOR FIXES.** The note's own arguments are correct.
The result depends on [Jo18, Prop. 4.3], whose published proof has a small,
repairable gap (point 1). There is also a wrong page citation, and the
novelty is overstated.

**What holds** (checked against the PDFs and the Erdős scan):

* **(a) Prop. 4.3 holds for every wondrous graph.** This is more than the
  wording of the statement: the induction applies the hypothesis to
  non-complete subgraphs, namely H in Claim 4.3.2 and J at the end.
  * MA_ω₁ enters only through Lemma 4.1 (BH73), inside Lemma 4.2.
  * Axiom W is used twice: for H ≤ G[B] and for J ≤ H[C].
  * Whenever a triple must be a triangle, Jones guarantees it through
    [A]² ∪ [A,B]^{1,1} ⊆ E_G or [A,B]^{2,1} ⊆ K₀. He never uses
    completeness of the graph.
* **(b) G_e is wondrous in Jones's exact sense.** It is large, [X]^ω₁ is the
  set of uncountable subsets of X, and b_ξ = {β_ξ} satisfies (1)–(3).
* **(c) Lemma 3 and the forcing argument are correct.**
  * The finite subsets of X in V[G] are already in V, and 𝒯 is Δ₀ in X, c
    and h, which are in V. So 𝒯 is the same tree in V[G], and the rank
    function ρ ∈ V rules out new branches.
  * Of properness only the preservation of ω₁ is used, and with it X stays
    uncountable.
  * K_i is defined from the ground-model c, and the sets obtained lie in
    X′ ⊆ X.
  * Jones's Lemma 5.1 is not needed.
* **(d) The type is the real one.** [A]³ ⊆ K₀ ⊆ T_{G_e} makes e increasing on
  A, so e[A] has real order type ω·2+1.
* **Theorem 3 and Question 9.** Correct with the note's reading of
  W → (W, n)³, which is non-trivial thanks to Prop. 3.6.
* **Quotations.** Those from [Jo18] (pp. 3530–3538) and [Jo08] (pp. 1823,
  1829) are literal.

**Problems**

1. **§4.1 (C2), where it says "stated and proved for every wondrous graph".**
   Moderate; the fault is in the source.
   * *What fails.* On p. 3537 a good pair only requires y ⊆ V_H. But the
     "Otherwise" step needs i_e = 0 for every e ∈ [y∪{β,γ}]², and that is
     only known on E_H. H need not be induced, as Jones himself warns on
     p. 3531. The gap affects Jones's ω₁ case equally.
   * *Fix.* Add condition (3) [y∪{β}]² ⊆ E_H, as in [Jo08, Lemma A(3),
     p. 1826]. Checked triple type by triple type: with it, ⟨∅,∅⟩ is still
     good, Claim 4.3.3 is unchanged, and ⟨x∪{α}, y∪{β}⟩ is good for γ.
   * *Minor slips.* For n = 2, Claims 4.3.1–4.3.2 need Ȳ to be an edge of H.
     The statement of Subclaim 4.2.2.1 omits [A,B]^{1,1} ⊆ E_G, although its
     proof gives it.
   * *Proposal.* Add a paragraph "Remarks on [Jo18, Prop. 4.3]" with these
     repairs.
2. **§2, "[Jo00, p. 4]".** Minor. "#R24 k" is the header of page k, not a
   footer. The quoted sentence is on p. 3, like the parenthesis on
   Theorem 31 cited in the research diary. Question 2 is indeed on p. 9.
3. **Novelty (Status; §2, "was open"; §3, "New content").** Moderate.
   * None of the sources says that the case of ℝ is open. Jo00's Q2 concerns
     n = 4 and is already solved. Jo08's Problem 2 is about n.s. trees and
     reaches ℝ only through Todorčević's reduction (Jo08 p. 1825), which
     should be mentioned.
   * G_e is exactly the "Sierpiński graph" K_{ω₁}(≺) of Jo18 (p. 3531).
     Jones writes that Axiom W "hopes to avoid the obstructions discovered
     by Sierpiński".
   * So Theorem 1 is a short corollary of Jo18, plus Lemma 1 and standard
     absoluteness. It could be folklore.
   * *Fix.* Acknowledge G(≺) in §4.3 itself and write "we have not found it
     published".
   * Unchecked sources that could contradict novelty: Jones's thesis (1999),
     Milner–Prikry (1991), Todorčević (1985), Hajnal–Larson (Handbook) and
     Komjáth (2025).
4. **Labels.** Minor.
   * Theorem 3 carries "[P, using C2]" but does not use C2. Its
     "Consequently" does need C1 and Prop. 3.6.
   * Corollary 2 ("exactly"), the Status paragraph and "historically
     faithful" are statements about the literature or inferences. They
     should carry [C] or [H] and "to our knowledge".
   * The Formal Conjectures remark depends on a file that is not among the
     sources. Give the commit and the Lean statement.
5. **Status.** Minor. "Open for n ≥ 5" only applies to β ∈ {ω·2, ω·2+1};
   β < ω·2 is already covered by Jo08(b).
6. **Quotations in §1.** Minor.
   * The scan of p. 223 reads "c → (ω+n,4)³₂"; the note drops the subscript.
   * Where the note says "first proved in 1986", Jo08 p. 1823 says "until
     1987". Better to cite Milner–Prikry (PAMS 97, 1986) directly.
   * According to Jo00 p. 3, Erdős and Rado stated Thm 31 only for orders
     containing neither ω₁ nor ω₁*. λ satisfies this, but it should be said
     precisely.
7. **Notation in §4.5.** Minor. G names both graphs and the generic filter,
   and β both the ordinal and vertices. Rename the filter.
8. **§5 [H], trees.** Minor. f need not be injective. Add that the fibres are
   G-independent, hence countable, and obtain the "k chains" claim through
   Dilworth.

## Resolution

| # | Status | What was done |
|---|--------|---------------|
| 1 | Fixed | §4.1 now has "Remarks on the proof of (C2)". It describes the gap, adds condition (3) [y ∪ {β}]² ⊆ E_H with the comparison to [Jo08, Lemma A, p. 1826], checks ⟨∅,∅⟩, Claim 4.3.3, pressing down and the final step, and treats n = 2 (Ȳ an edge of H). We re-checked the repair ourselves, triple type by triple type. The Subclaim 4.2.2.1 point concerns the internal bookkeeping of Lemma 4.2, does not affect any statement we use, and the reviewer notes that the proof provides it; no change. |
| 2 | Fixed | [Jo00] pages corrected: p. 3 (character of ℝ, Theorem 31 class, Baumgartner remark), p. 7 (Theorem 3), p. 9 (Question 2). |
| 3 | Fixed, then strengthened | Novelty softened to "we have not found it stated"; Todorčević's reduction is quoted in §2; §4.3 identifies G_e with Jones's gated graph K_{ω₁}(≺). A later literature search found that for ℝ itself the result also follows from [Jo18] by reflecting the line. The note now proves this as Proposition 0 and credits the public Lean files of [OMA]. The novelty claim for Theorem 1 is restricted to arbitrary uncountable sets of reals. |
| 4 | Fixed | Labels revised: Theorem 3 "[P; the consequence about Question 9 also uses C1 and Jo18 Prop. 3.6]"; Corollary 2 "[P; the last sentence is a literature statement, H]"; reading R marked as inference [H]; "to our knowledge" added. The FC remark gives commit `280e5a84ca27025aa43f8cc96d3ff972b7f4a3d6` and the Lean statement. |
| 5 | Fixed | The Status paragraph was rewritten and now distinguishes the cases. |
| 6 | Fixed | Subscript ₂ restored; Milner–Prikry (PAMS 97, 1986) cited, with the remark that Jones dates it 1987; the class of Theorem 31 stated precisely, with the [Jo00, p. 3] quotation. |
| 7 | Fixed | The generic filters are now Γ (§4.4–4.5) and Γ₁, Γ₂ (§4.8). |
| 8 | Fixed | The §5 remark on trees now proves that fibres are independent, hence countable, and uses Dilworth's theorem for posets of finite width. |
