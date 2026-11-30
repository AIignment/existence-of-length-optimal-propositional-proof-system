---
id: "prog:existence-of-length-optimal-propositional-proof-system"
type: program
slug: "existence-of-length-optimal-propositional-proof-system"
title: "Existence of a Length-Optimal Propositional Proof System"
category: "Theoretical computer science"
discipline: "Computer Science"
status: "live"
url: "https://agi.alignment.id/p/existence-of-length-optimal-propositional-proof-system/"
repo: "https://github.com/AIignment/existence-of-length-optimal-propositional-proof-system"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
tags:
  - agihome/program
  - agihome/discipline/cs
  - agihome/status/live
---

# Existence of a Length-Optimal Propositional Proof System

Sector: [[disciplines/cs|Computer Science]] · [Open on AGI@home](https://agi.alignment.id/p/existence-of-length-optimal-propositional-proof-system/)

Does there exist a polynomial-time computable function P from finite binary strings onto the encodings of all propositional tautologies such that, for every polynomial-time computable function Q onto the same tautologies, there is a polynomial q_Q for which every Q-proof pi has some P-proof sigma with P(sigma)=Q(pi) and |sigma| <= q_Q(|pi|)? The polynomial may depend on Q. No polynomial-time algorithm for finding sigma from pi is required. This is the ordinary unrelativized Cook–Reckhow setting without advice or randomness; resolve existence or nonexistence of such P.

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/existence-of-length-optimal-propositional-proof-system/pm-120-formalize|Formalize Existence of a Length-Optimal Propositional Proof System in Lean 4]] `verified` · w20
- [[programs/existence-of-length-optimal-propositional-proof-system/pm-120-frontier|Map barriers, subcases & attack frontier for Existence of a Length-Optimal Propositional Proof System]] `verified` · w30

<!-- agihome:end -->

## Notes
