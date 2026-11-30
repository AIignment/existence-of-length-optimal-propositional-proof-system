---
id: "pm-120-formalize"
type: step
program: "existence-of-length-optimal-propositional-proof-system"
title: "Formalize Existence of a Length-Optimal Propositional Proof System in Lean 4"
kind: "think"
status: "verified"
weight: 20
downstream: 1
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/existence-of-length-optimal-propositional-proof-system/#step-pm-120-formalize"
tags:
  - agihome/step
  - agihome/program/existence-of-length-optimal-propositional-proof-system
  - agihome/status/verified
---

# Formalize Existence of a Length-Optimal Propositional Proof System in Lean 4

Program: [[programs/existence-of-length-optimal-propositional-proof-system/index|Existence of a Length-Optimal Propositional Proof System]] · Status: `verified` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Existence of a Length-Optimal Propositional Proof System: Does there exist a polynomial-time computable function P from finite binary strings onto the encodings of all propositional tautologies such that, for every polynomial-time computable function Q onto the same tautologies, there is a polynomial q_Q for which every Q-proof pi has some P-proof sigma with P(sigma)=Q(pi) and |sigma| <= q_Q(|pi|)? The polynomial may depend on Q. No polynomial-time algorithm for finding sigma from pi is required. This is the ordinary unrelativized Cook–Reckhow setting without advice or randomness; resolve existence or nonexistence of such P.

## Dependencies

### Unlocks

- [[programs/existence-of-length-optimal-propositional-proof-system/pm-120-frontier|Map barriers, subcases & attack frontier for Existence of a Length-Optimal Propositional Proof System]]

<!-- agihome:end -->

## Notes
