# Languages

*Layer 3 of the [DevOps Operating Model](../README.md): what.*

Rules for choosing the language of what the team builds: backends, system tools, controllers, exporters and CLIs. Frontend is out of scope.

## Accepted

| Language | Why it is in |
| --- | --- |
| C | Closest to the machine, no runtime, the widest community of all. |
| Rust | C-class CPU, memory and latency, with memory safety and a strong community. |
| Go | A small, known runtime cost (garbage collector, scheduler) paid for much faster delivery, and a strong community. |

Assembly would be the most efficient, but time doesn't wait for it. Every language above it trades some machine efficiency for delivery time; the accepted ones trade the least for the most. Go's runtime is a translation the team chooses on purpose, not one it ends up with ([principle 7](../1-values/principles.md#7-every-translation-has-a-daily-cost)).

## How a language earns its place

A language is judged on four measures, together:

1. **CPU.** Work done per core.
2. **Memory.** Footprint at rest and under load.
3. **Latency.** Time per unit of work, tail included.
4. **Community.** Libraries, answers that already exist, maintainers and people to hire. At 4 a.m., a missing answer is paid for in recovery time ([principle 1](../1-values/principles.md#1-incidents-are-inevitable-slow-recovery-is-not)).

- Performance alone is not enough. A language that measures between Go and Rust on CPU, memory and latency is not accepted until its community is in the same class.
- A runtime or interpreter that sits idle beside the work is waste ([principle 12](../1-values/principles.md#12-idle-is-waste)). This is why Java and Python are out: they pay a large runtime cost without enough delivery speed to make up for it.
- Any other language is allowed when it shows C- or Rust-class results on all four measures. The bar is the result, not the language.

## The host decides

When code runs inside a host that already brings its own runtime, the host's language is used. Lua inside nginx or OpenResty runs in the worker with nothing extra to deploy; adding a process in another language beside it would be a new layer that solves nothing the host can't ([principle 7](../1-values/principles.md#7-every-translation-has-a-daily-cost)). Code written this way is kept clean and modular, so people unfamiliar with the language can still work with it ([principle 14](../1-values/principles.md#14-requirements-choose-tools-not-the-other-way-around)).

## People

The language is chosen for the system, not for the people who happen to be on the team today. People come, go and change; the code stays. The team hires and grows people who can deliver in the accepted languages, rather than lowering the bar to the languages they already know.

## Review

This list is what the four measures give today. A language that wins on all four replaces one that doesn't ([principle 17](../1-values/principles.md#17-nothing-is-frozen-this-repo-included)).
