# Stane

**An agent proposes an action. What has to be true before it can happen?**

Imagine an agent recommends closing a repair. A reviewer agrees. The repairs register still shows an outstanding visit. Who checks that record, and how can we prove the repair stayed open?

We're building Stane in the open so the people who design, run and use a service can answer those questions together. Stane is an experimental programming language for defining what agents can propose, which evidence counts and when to allow, hold or reject an action. The compiler and runtime are written in Rust.

You can use the approach with any language. Describe the proposed change, identify who owns the facts, agree on the decision and test what actually happened at the destination. A local rule can only control writes that pass through it. Keep the protected destination and its credentials under independent control.

## Where the work belongs

This is our plan for the `stane-lang` organisation. The names below describe where we intend work to live. Projects marked Next and Later are planned.

| Priority | Repository | Purpose |
| --- | --- | --- |
| Now | [stane](https://github.com/stane-lang/stane) | The language, compiler, runtime, command line and standard library |
| Now | `website` | The project website, visual identity and interactive introductions |
| Now | `.github` | This organisation homepage, shared community guidelines and templates |
| Next | `playground` | Try Stane in a browser and explore how a decision changes |
| Next | `book` | Learn the language and work through practical projects |
| Next | `rfcs` | Discuss proposed changes and record the reasoning behind them |
| Next | `vscode` | Edit Stane in Visual Studio Code |
| Next | `examples` | Run complete examples and adapt their tests |
| Later | `stane-analyzer` | Language analysis and editor diagnostics |
| Later | `packages` | Share and reuse Stane packages |
| Later | `integrations` | Connect Stane to agent frameworks, tools and services |
| Later | `benchmarks` | Measure performance and compare results across versions |
| Later | `infra` | Infrastructure for building, testing and releasing Stane |

## Help us find the case we missed

A useful first contribution can be three sentences. Tell us what an agent wanted to do, what someone could check independently and what you would expect to happen. Use invented details and leave out personal or customer information.

We'd also love help testing a tutorial, drawing a workflow, explaining a decision in plain English or writing a failing test. Start with the contribution guidance in the relevant repository. If the project you have in mind is still planned, raise the idea in the main language repository when its issues are open.
