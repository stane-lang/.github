# Stane

**An agent proposes an action. What has to be true before it can happen?**

Imagine an agent recommends closing a repair. A reviewer agrees. The repairs register still shows an outstanding visit. Who checks that record, and how can we prove the repair stayed open?

We're building Stane in the open so the people who design, run and use a service can answer those questions together. Stane is an experimental programming language for defining what agents can propose, which evidence counts and when to allow, hold or reject an action. The compiler and runtime are written in Rust.

You can use the approach with any language. Describe the proposed change, identify who owns the facts, agree on the decision and test what actually happened at the destination. A local rule can only control writes that pass through it. Keep the protected destination and its credentials under independent control.

## Try the one-penny test

A reviewer approves an invoice for **£184.51**. The ledger says **£184.50**. Choose **Extra penny** in the [playground](https://stane-lang.github.io/website/#playground) to see why the rule returns `Reject(InvalidAmount)` even with approval. Then [run the same case locally](https://github.com/stane-lang/stane/blob/main/docs/guides/controls.md) and see what changes when the amounts match.

The invoice is fictional. The [two-agent repairs example](https://github.com/stane-lang/stane/blob/main/docs/guides/applications.md) replays recorded replies and simulates the inspection queue. To prove that a rejected request left a real record untouched, you also need to check the destination.

## Where to start

| Repository | What you'll find |
| --- | --- |
| [stane](https://github.com/stane-lang/stane) | The Rust compiler and runtime, command line, standard library, language server, [guides](https://github.com/stane-lang/stane/tree/main/docs/guides) and [examples](https://github.com/stane-lang/stane/tree/main/examples) |
| [website](https://github.com/stane-lang/website) | The [project website](https://stane-lang.github.io/website/), visual identity and browser playground |
| [.github](https://github.com/stane-lang/.github) | This profile, community guidance and shared templates |

## What we're working on

**Stane is an experimental preview.** The work through M42 is on `main`. We haven't released `v0.1.0` yet.

In M35–M42 we added date and time checks, generated tests and local package verification. Two agents can review an invoice note in parallel. Only the host can add the invoice to the queue. A repair task can now pass a recommendation to a guard while keeping a private note out of the handoff. We've also added a language server, native CLI builds for testing and compatibility checks against earlier examples.

The [roadmap](https://github.com/stane-lang/stane/blob/main/docs/ROADMAP.md) proposes M43–M50. First we'd like an [independent review of a release candidate](https://github.com/stane-lang/stane/issues/28). Could someone install Stane, write a rule and show us a rejected action without help from a maintainer?

We'd also like to build a VS Code extension, try the same rules with different local models through Ollama and check the results against a test database. Later proposals include a Copilot Studio integration on Power Platform, a visual explorer for decision records and reproducible benchmarks for an independently reviewed preview.

## Help us find the case we missed

A useful first contribution can be three sentences. Tell us what an agent wanted to do, what someone could check independently and what you would expect to happen. Use invented details and leave out personal or customer information.

We'd also love help testing a tutorial, drawing a workflow, explaining a decision in plain English or writing a failing test. Read [how to contribute](https://github.com/stane-lang/.github/blob/main/CONTRIBUTING.md) or [suggest a case](https://github.com/stane-lang/stane/issues). Please [report security concerns privately](https://github.com/stane-lang/.github/blob/main/SECURITY.md).
