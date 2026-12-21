# Erdős Problem #70 — the real-line reading up to ω·2+1

Erdős Problem #70 (https://www.erdosproblems.com/70) asks whether 𝔠 → (β, n)³₂
for every countable ordinal β and every 2 ≤ n < ω. Following Erdős–Rado's
Theorem 31 and the Formal Conjectures formalisation, 𝔠 is the order type of
the real line.

This repository contains a **partial result**. It does not solve the problem.

| Result | Statement | Status |
|--------|-----------|--------|
| Theorem 1 | Every uncountable X ⊆ ℝ satisfies X → (ω·2+1, n)³ for every n < ω. In particular λ → (β, n)³ for all β ≤ ω·2+1. | New for ω·2 ≤ β ≤ ω·2+1, n ≥ 5. Before, only n = 4 (Jones 2008) and β < ω·2 were known for ℝ. |
| Corollary 2′ | For X ⊆ ℝ: X uncountable ⇔ X → (ω+1, 4)³ ⇔ X → (ω·2+1, n)³ for all n. | Uses Jones 2000, Thm 3. |
| Theorem 3 | Transfer principle: anything Jones's wondrous-graph method proves for ω₁ also holds for ℝ. A positive answer to Jones 2018 Question 9 would settle #70 in both readings. | |
| Theorem 4 | #70 holds for every β and n when the colouring has the Baire property (e.g. is Borel). | Easy consequence of Blass 1981. |
| Theorem 5 | Every real order (uncountable, with neither ω₁ nor ω₁* embedded) satisfies L → (ω·2+1, n)³. | Extends Erdős–Rado's Theorem 31 from (ω+m, 4) to (ω·2+1, n). |

After Theorem 1, the open part of #70 is the same whether 𝔠 is read as the real
line or as the initial ordinal 2^ℵ₀: β ≥ ω·2+2 and n ≥ 4. The first open case
is (ω·2+2, 4); Jones 2018 calls it the simplest open problem.

## Key idea

Let X be a set of reals of size ℵ₁ and e : ω₁ → X a bijection. Join two
countable ordinals when e is increasing on them. This *agreement graph* is
"wondrous" in the sense of A. L. Jones (PAMS 146, 2018), in ZFC, because every
uncountable set of reals can be cut into two uncountable halves.

Jones's Proposition 4.3 holds for every wondrous graph, under MA_ω₁ + Axiom W.
Jones's proper forcing and a short absoluteness argument then turn it into a
ZFC theorem about ℝ. Jones applied it only to the complete graph on ω₁.

## Files

- [`proof.md`](proof.md): statements and complete proofs. Each step is labelled
  **[P]** proved here, **[C]** cited (with page and quotation), or **[H]**
  heuristic.
- [`RESEARCH.md`](RESEARCH.md): research diary. It records the reading of the
  problem, the literature status with quotations, and the status checks.
- [`reviews/`](reviews/): independent adversarial reviews of `proof.md`.

## How to check

1. Read `proof.md` §4.1. It quotes the only external inputs: Jones 2018
   Lemma 3.4 (p. 3533) and Proposition 4.3 (p. 3536).
2. Lemmas 1–3 (§4.2–4.4) are short and elementary.
3. The proof of Theorem 1 (§4.5) is half a page.

There is no Lean formalisation: the argument goes through Jones's forcing
proof, which has not been formalised.

## Credits

Juan Rusakiewicz (@jrusakie), with AI assistance (Claude, Anthropic). All of
the wondrous-graph machinery is due to Albin L. Jones. The forcing behind
Axiom T is due to Stevo Todorčević.
