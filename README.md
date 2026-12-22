# Erdős Problem #70: partial results in the real-line reading

Erdős Problem #70 (https://www.erdosproblems.com/70) asks whether 𝔠 → (β, n)³₂
for every countable ordinal β and every 2 ≤ n < ω. Following Erdős–Rado's
Theorem 31 and the Formal Conjectures formalisation, 𝔠 is the order type of
the real line.

This repository contains **partial results**. It does not solve the problem.

| Result | Statement | Status |
|--------|-----------|--------|
| Proposition 0 | If ω₁ → (β, N)³ for all N, then ℝ → (β, n)³ for all n, by reflecting the line. With Jones 2018: ℝ → (β, n)³ for all β ≤ ω·2+1 and all n. | Short. The same transfer for β ≤ ω·2 is already formalised in Lean in the AI-agent repository [open-math-agents](https://github.com/lefttosolve2/open-math-agents), not peer-reviewed. Included with full proof and credit. |
| Theorem 1 | Every uncountable X ⊆ ℝ satisfies X → (ω·2+1, n)³ for every n < ω. | New for (ω·2, n) and (ω·2+1, n) with n ≥ 5; Jones 2008 gives the rest. Not found in the literature. Also follows, more heavily, from Proposition 0 with a forcing of Baumgartner's axiom; our proof is direct. |
| Corollary 2′ | For X ⊆ ℝ: X uncountable ⇔ X → (ω+1, 4)³ ⇔ X → (ω·2+1, n)³ for all n. | Uses Jones 2000, Thm 3. |
| Theorem 3 | Transfer principle: whatever Jones's wondrous-graph method gives for every wondrous graph also holds for every uncountable set of reals. | Not found in the literature. |
| Theorem 4 | #70 holds for every countable β and every n when the colouring has the Baire property (for instance, when it is Borel) or is Lebesgue measurable. | Direct consequence of the Galvin–Blass perfect-set theorem. Not found stated, but possibly folklore. |
| Theorem 5 | Every real order (uncountable, with neither ω₁ nor ω₁* embedded) satisfies L → (ω·2+1, n)³. | **Main new result.** Extends Erdős–Rado's Theorem 31 from (ω+m, 4) to (ω·2+1, n). Covers Aronszajn lines, where reflection and separable suborders are unavailable even after forcing. Not found in the literature. |

The part of #70 not covered by known results is the same whether 𝔠 is read as
the real line or as the initial ordinal 2^ℵ₀: β ≥ ω·2+2 and n ≥ 4. The first
open case is (ω·2+2, 4); Jones 2018 calls the ω₁ version the simplest open
problem.

The note also records a small gap in the published proof of Jones 2018,
Proposition 4.3, and its repair (§4.1). The repair is the condition Jones
himself uses in his 2008 paper. The gap is present already for the complete
graph on ω₁, so it also concerns the published proof of Jones's main theorem
ω₁ → (ω·2+1, n)³, on which the known cases of #70 rest. No statement is
affected.

## Key ideas

* **Reflection (Proposition 0).** Colour a triple of countable ordinals red
  only when a fixed injection into ℝ is monotone on it and both the triple of
  reals and its mirror image are red. A red set for ω₁ then gives a red set of
  reals, possibly after reflecting x ↦ −x.
* **Agreement graphs (Theorems 1, 3, 5).** Let X be a set of reals of size ℵ₁
  and e : ω₁ → X a bijection. Join two countable ordinals when e is increasing
  on them. This graph is "wondrous" in the sense of A. L. Jones (PAMS 146,
  2018), in ZFC, because every uncountable set of reals can be cut into two
  uncountable halves. This is the Erdős–Rado cut argument that Jones uses in
  his Lemma 3.3. Jones's Proposition 4.3 holds for every wondrous graph
  under MA_ω₁ + Axiom W. His proper forcing and a short absoluteness argument
  then give a ZFC theorem about X. For real orders without a separable
  uncountable part, an Aronszajn partition tree is first specialised by a
  c.c.c. forcing.
* **Definable colourings (Theorem 4).** Blass's perfect-set partition theorem
  gives a perfect set on which the colour of a triple depends only on its
  splitting pattern, and there are only two patterns for triples.

## Files

- [`proof.md`](proof.md): statements and complete proofs. Each step is labelled
  **[P]** proved here, **[C]** cited (with page and quotation), or **[H]**
  heuristic.
- [`RESEARCH.md`](RESEARCH.md): research diary. It records the reading of the
  problem, the literature status with quotations, and the status checks.
- [`reviews/`](reviews/): independent adversarial reviews of `proof.md`, with
  the resolution of each point.

## How to check

1. Proposition 0 (§4.0) is elementary: one page, using only Jones 2018,
   Proposition 5.2, Ramsey's theorem and monotone subsequences.
2. For Theorem 1, read §4.1, which quotes the external inputs: Jones 2018
   Lemma 3.4 (p. 3533) and Proposition 4.3 (p. 3536), with our remarks on its
   proof. Lemmas 1–3 (§4.2–4.4) are short, and the proof itself (§4.5) is half
   a page.
3. Theorem 4 (§4.6) quotes each item it uses from Blass 1981.
4. Theorem 5 (§4.8) adds the partition tree and the Baumgartner–Malitz–Reinhardt
   specialisation.

There is no Lean formalisation: the main arguments go through Jones's forcing
proof, which has not been formalised.

## Credits

Juan Rusakiewicz Serna (@jrusakie), with AI assistance (Claude, Anthropic). All of
the wondrous-graph machinery is due to Albin L. Jones. The forcing behind
Axiom T is due to Stevo Todorčević. The reflection transfer for β ≤ ω·2 was
formalised earlier by contributors to open-math-agents.
