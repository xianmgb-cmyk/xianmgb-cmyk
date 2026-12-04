![Blanco Méndez / AEGIS — technical investigation and problem solving](assets/brand-2027-en.svg)

# Xián Blanco Méndez

**Technical investigation & problem solving · Blanco Méndez / AEGIS**

Website: [blancomendez.com](https://www.blancomendez.com/)

[Español](README.es.md) · [Research and contribution index](RESEARCH.md)

I investigate the gap between successful execution and correct outcomes. Blanco Méndez: scoped technical problem solving. AEGIS: experimental research on authority, evidence and recovery. Results include their limits.

### Questions I work on

- **Authority:** was the action still authorized when the effect occurred?
- **Unknown outcomes:** what if a tool succeeds but its response disappears?
- **Currentness:** which state or record remains valid after corrections and conflicts?
- **Evidence:** did a test verify the intended behavior—or merely return PASS?

### Public work and technical contributions

**[AI intake review — executable work sample](work-samples/ai-intake-review/)**  
A local AI prototype with runnable Python, 20 deterministic checks and three recorded local-model responses. Synthetic invoice text becomes a proposal, not permission: a separate checker compares it with a trusted test reference before a simulated effect. Includes raw outputs, timings, reproducibility instructions, AI-assisted authorship and limits. Not a client deployment, production system or measured savings claim.

**[Research Note 001 — When PASS Is Not Promotion](https://github.com/xianmgb-cmyk/research-note-001-input-binding)**  
A short research note and executable synthetic example about binding evaluation receipts to the exact input consumed. The example is bounded; it is not a production certification.

**[Mapache — merged MCP attribution fix (PR #1)](https://github.com/Hackeatutiempo/mapache/pull/1)**  
Fixed comment display-name attribution when two MCP clients use different tokens belonging to the same team user. Merged 21 October 2026. The PR documents 59 passing tests with a limited environment adapter; it does not authenticate agent identity.

**[kiri-gate C01 — a concurrent UNKNOWN-outcome race](https://github.com/aryan597/kiri-gate/issues/1)**  
Reported and reproduced a stale-read/deduplication race using simulated effects. The maintainer [published a fix](https://github.com/aryan597/kiri-gate/commit/30aec88bc22cb42ac853dc8515d608d0a91bf872). A [follow-up observation](https://github.com/aryan597/kiri-gate/issues/1#issuecomment-6234837962) shows how the regression test can return a false PASS under a deliberately induced scheduler timeout. That follow-up is a test-quality finding, not evidence that the original fix fails in the controlled C01 run. The [test-only regression hardening (PR #2)](https://github.com/aryan597/kiri-gate/pull/2) was merged 19 October 2026; its controlled checks do not claim end-to-end MCP validation.

**[agent-eval — reject NaN evaluation scores (PR #51)](https://github.com/RudrenduPaul/agent-eval/pull/51)**  
Proposed a fix and regression tests for NaN scores being clamped to a perfect score in synchronous and asynchronous evaluation. Submitted 14 November 2026; upstream review and acceptance remain pending. The public fork and patch are contribution work, not the private AEGIS implementation.

**[AgentIF — applicability coverage in evaluation](https://github.com/THU-KEG/AgentIF/issues/9)**  
An open question about reporting applicable versus total constraints alongside aggregate success metrics. This is not a confirmed defect report.

**[Currentness v0.2 — research artifact](https://doi.org/10.5281/zenodo.22940604)**  
An authored, bounded exploration of evidence and state validity. Documented self-review identified counterexamples beyond the original cases. It is not presented here as independently validated or production-ready.

**[MCP Python SDK — URI-template contract clarification (issue #3861)](https://github.com/modelcontextprotocol/python-sdk/issues/3861)**  
Authored the proposal and reviewed documentation/test changes. Two review refinements were incorporated by another developer in [commit ceed081f](https://github.com/1152405245hwc-coder/python-sdk/commit/ceed081fad3df8e87d8aed3810a2cac4f233b21b). [PR #3951](https://github.com/modelcontextprotocol/python-sdk/pull/3951) is closed without merge at this review. This is proposal and review work, not an upstream merged contribution or a runtime fix.

### Building AEGIS

AEGIS is ongoing private research into durable, auditable agent systems. Its private code is not published here, and bounded self-review results should not be mistaken for independent, general validation.

### Professional practice

**[Blanco Méndez](https://www.blancomendez.com/)** is my separate professional practice for scoped technical problem solving in data, integrations and automation, including Excel/CSV/Python workflows, reconciliation and reviewable exceptions. Public examples are synthetic; they are not client-delivery claims.

### Working method

**Observe → reproduce → try to falsify → correct → preserve the evidence and its limits.**

I value concrete failure traces, independent counterexamples, and careful comparisons over claims of certainty.

### Public channels

**AEGIS** is the research effort; **CAMPO CIEGO** is where I explain, question and discuss the work publicly.

- [LinkedIn · Xián Blanco Méndez](https://www.linkedin.com/in/xianblancomendez)
- [X · @XBlancoMendez](https://x.com/XBlancoMendez)
- [Threads · @chn_wht](https://www.threads.com/@chn_wht)
- [Instagram · @chn_wht](https://www.instagram.com/chn_wht/)

