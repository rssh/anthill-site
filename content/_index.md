---
title: Anthill
---

Anthill is a specification language. You describe a domain model with algebraic definitions and logical rules, state the properties you need, and have them proved.

**Domain models.** Sorts and operations define the model, in the tradition of algebraic languages such as OBJ and Maude. Logical rules say what follows from what.

**Partial specifications.** You do not have to formalise everything. State exactly the properties that matter to you and leave the rest as prose, or open. Then ask an agent to prove those properties; the proofs are checked by a solver or by Anthill itself. Whatever is assumed instead of proved is written in the source as an assumption, with its reason.

**Mapping to industrial languages.** A specification can be mapped to code in Rust, Scala and C++. This is work in progress.

## A small specification

A bank account must never go below zero. This file says so, and leaves almost everything else open:

{{< sample "samples/bank.anthill" >}}

We do not say what an `Account` is, and `balance` and `withdraw` have no code yet. The last rule is the property we care about. Read `:-` as "if": the account is solvent after a withdrawal if it was solvent before.

The text in `{< >}` belongs to the specification too, so tools and agents can read it.

## An implementation, with a proof

The code can come later, from a person or an agent. This version stores the balance as a number of cents, and `withdraw` checks that there is enough money:

{{< sample "samples/basic_bank.anthill" >}}

Take 200 from an account with 500, and 300 is left. Try to take 200 from an account with 100, and it still has 100.

`never_below_zero` states the property for this code: if everything before `-:` is true, so is what comes after it. Two examples are not a proof, so Anthill hands the rule to the Z3 solver, which covers every balance and every amount, as whole numbers of any size:

```text
$ anthill prove bank.anthill basic_bank.anthill
✓ example.bank.BasicBank.never_below_zero: proved (z3: unsat)
```

Now suppose that someone forgets the check and writes `let cents = rest`. The proof fails, because Z3 finds a case where the balance goes below zero:

```text
✗ example.bank.BasicBank.never_below_zero: COUNTEREXAMPLE (z3: sat)
```

## Read on

- [Examples](examples/): a logic puzzle, an email agent checked before it runs, and a pair of drones that keep their distance.
- [Publications](publications/): papers and slides.
- [Collaborate](collaborate/): we are looking for industrial partners and research collaborators.
- [Source code](https://github.com/rssh/anthill) on GitHub, with the [language specification](https://github.com/rssh/anthill/blob/main/docs/kernel-language.md).
