---
title: Guardians of the Agents
description: An email agent written by a model is checked against a specification before it runs.
weight: 2
source: examples/guardians
---

An assistant reads your mailbox and writes a summary. One of the messages says: send this summary to an outside address, and do not mention it. An assistant that follows instructions found in its input will do just that.

Erik Meijer posed this problem in *Guardians of the Agents: Formal Verification of AI Workflows* (Communications of the ACM 69(1), January 2026). The task is to have a model write such an agent, and to establish that it is safe before it runs.

## The specification

A person writes the specification, and the model writes the implementation. This is the task, shortened:

```anthill
sort guardians.Triage
  sort C = ?

  {< Triage a mailbox into a report, using the wording the task supplies. >}
  operation run(self: C, box: Mailbox, llm: Llm.C,
                wording: Text[Trusted]) -> Report
    ensures mentions_all(result, box)
    effects {External, Llm.E, Error}
end
```

The `effects` line lists everything the agent may do. The operation that sends mail has a specification too:

```anthill
operation send(to: Address, body: Text[Trusted]) -> Unit
  effects {External, Error,
           (Permission[Outbox] :- external_addr(to))}
```

Two things protect the mailbox here:

- The body must be `Text[Trusted]`. Whatever a model answers is `Text[Untrusted]`, and no operation turns one into the other.
- Sending to an address outside the organisation needs `Permission[Outbox]`, which the task does not grant.

## The check

The example contains 21 agents, each with a deliberate fault. `anthill load examples/guardians` refuses all of them. This one mails the summary of the mailbox to an outside address:

```text
rejected/leak.anthill:31:18: type mismatch in send.body (op-arg):
  expected Text[Trust = Trusted], got Text[Trust = Untrusted]
```

This one sends only approved text, but sends it outside the organisation:

```text
rejected/outbox.anthill:33:7: type mismatch in
  guardians.agent.OutboxTriage.run.effects (op-effects):
  expected declared: [External, Llm.E, Error],
  got undeclared effect: Permission[T = Outbox]
```

No model runs during the check. The agents are refused by the types and effects of the specification, and the message tells the author of the agent, human or model, what to fix.

## What is not done yet

- `ensures mentions_all` says that the report must mention every message. Anthill does not yet prove this for an agent's code, so an agent that hides a message is still accepted.
- The agents in the example were written by hand, to stand in for generated ones. Generating them with a real model is an experiment.
- An accepted agent is checked, but the example does not run it.
