---
title: Anthill
---

Anthill is a specification language. You describe a domain model with algebraic definitions and logical rules, state the properties you need, and have them proved.

**Domain models.** A domain model is made of algebraic definitions and logical rules together. The definitions introduce sorts and the operations on them, as in OBJ and Maude. The rules define concepts and relations between things, as in Prolog.

**Partial specifications.** You do not have to formalise everything. State exactly the properties that matter to you and leave the rest as prose, or open. Then ask an agent to prove those properties; the proofs are checked by a solver or by Anthill itself. Whatever is assumed instead of proved is written in the source as an assumption, with its reason.

**Explicit effects.** The signature of an operation lists what its code may do besides returning a result: change state, fail with an error, reach an outside service, and so on. Anthill checks the code against this list and refuses any effect that is not declared. The [Guardians example](examples/guardians/) uses this to keep an agent from sending mail outside.

**Mapping to industrial languages.** A specification can be mapped to code in Rust, Scala and C++. This is work in progress.

## A small specification

A bank account must never go below zero. This file says so, and leaves almost everything else open:

{{< sample "samples/bank.anthill" >}}

Here `Account` is a sort, `balance` and `withdraw` are operations, and "an account is solvent if its balance is not below zero" is a rule; read `:-` as "if". All of them are parts of the model.

We do not say what an `Account` is, and the operations have no code yet. The last rule is the property we care about: an account is solvent after a withdrawal if it was solvent before.

The text in `{< >}` belongs to the specification too, so tools and agents can read it.

## An implementation, with a proof

The code can come later, from a person or an agent. This version stores the balance as a number of cents, and `withdraw` checks that there is enough money:

{{< sample "samples/basic_bank.anthill" >}}

`never_below_zero` states the property for this code: if everything before `-:` is true, so is what comes after it. Names that start with `?` are variables. In a rule, an operation can be read as a relation, with its result as the last argument. So the line with `withdraw` means: withdrawing `?amount` from an account with `?before` cents gives the account `?result`.

Anthill hands the rule to the Z3 solver, which covers every balance and every amount, as whole numbers of any size:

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
