# Research and contribution index

**Xián Blanco Méndez · AEGIS / Blanco Méndez**

[Profile and working method](README.md) · [Resumen en español](README.es.md)

This index separates authored research, upstream technical contributions and executable demonstrations. Each entry links to evidence and keeps the limits of the work visible.

## Authored research

| Work | Problem and contribution | Public evidence | Scope and limits |
|---|---|---|---|
| Research Note 001 — When PASS Is Not Promotion | How to bind an evaluation receipt to the exact input consumed; authored note and synthetic example. | [Repository, note, example and revision history](https://github.com/xianmgb-cmyk/research-note-001-input-binding). README identifies version 1.0.1. | The synthetic example assumes an honest local recorder; it does not validate the private system or authorize promotion. |
| Currentness v0.2 | Bounded exploration of evidence and state validity; authored research artifact. | [Published reference](https://doi.org/10.5281/zenodo.22940604). | Read with the documented self-review counterexamples. This is not a production certification or independent general validation. |

## Upstream technical contributions

GitHub issue and PR states below were checked on **4 December 2026**. Follow the sources for subsequent changes.

| Work | Own contribution | Evidence and state | Important limit |
|---|---|---|---|
| Mapache MCP attribution | Implemented the fix and regression for display-name attribution across different tokens owned by the same team user. | [PR #1](https://github.com/Hackeatutiempo/mapache/pull/1), merged 21 October 2026. | Display metadata does not authenticate the agent. The published test result used the documented environment adapter; tests were not rerun for this index. |
| kiri-gate C01 | Reported a concurrent UNKNOWN-outcome race and contributed regression-test hardening against a false PASS caused by evaluator timeout. | [Issue #1](https://github.com/aryan597/kiri-gate/issues/1), [maintainer fix](https://github.com/aryan597/kiri-gate/commit/30aec88bc22cb42ac853dc8515d608d0a91bf872), [PR #2](https://github.com/aryan597/kiri-gate/pull/2), merged 19 October 2026. | Simulated effects and controlled regression checks do not establish end-to-end MCP validation. |
| MCP Python SDK URI-template contract | Authored the proposal and source/diff review; two documentation/test refinements were incorporated by another developer. | [Issue #3861](https://github.com/modelcontextprotocol/python-sdk/issues/3861), [review](https://github.com/modelcontextprotocol/python-sdk/issues/3861#issuecomment-7276376487), [developer confirmation](https://github.com/modelcontextprotocol/python-sdk/issues/3861#issuecomment-7307383313), [commit ceed081f](https://github.com/1152405245hwc-coder/python-sdk/commit/ceed081fad3df8e87d8aed3810a2cac4f233b21b). [PR #3951](https://github.com/modelcontextprotocol/python-sdk/pull/3951) is closed without merge. | Proposal and review work; implementation belongs to the other developer. No runtime fix or upstream merge is claimed. |
| agent-eval NaN scores | Proposed a fix and regression tests for NaN scores becoming a perfect score in synchronous/asynchronous evaluation. | [PR #51](https://github.com/RudrenduPaul/agent-eval/pull/51), open and unmerged. [Public contribution fork](https://github.com/xianmgb-cmyk/agent-eval). | Upstream review and acceptance are pending; the fork is contribution work, separate from private research. |
| AgentIF applicability coverage | Asked how applicable and total constraints should accompany aggregate success metrics. | [Issue #9](https://github.com/THU-KEG/AgentIF/issues/9), open. | A methodological question, not a confirmed defect or accepted implementation. |

## Executable demonstration

| Work | What can be inspected | Recorded evidence | Scope and limits |
|---|---|---|---|
| AI intake review | [Runnable work sample](work-samples/ai-intake-review/): local AI proposes structured records; separate rules compare them with trusted synthetic references before a simulated effect. | The existing sample records 20 deterministic checks and three local-model responses, with inputs, outputs, timings, source identifiers and authorship. | Self-authored tests and synthetic references; single-process, in-memory simulation. No client deployment, measured savings, general accuracy benchmark or production guarantee. |

## How to read the work

- **Research** presents a claim, evidence, assumptions and counterexamples.
- **Merged contribution** means the linked upstream change was accepted; its stated scope still applies.
- **Open proposal or question** is not counted as an accepted fix.
- **Demonstration** shows a bounded method with inspectable evidence; it does not establish client results.
- AI-assisted implementation and review are described in the linked artifacts where applicable.

The existing repositories, commits, code and earlier versions remain intact. Private implementations and unpublished collaboration material are outside this index.
