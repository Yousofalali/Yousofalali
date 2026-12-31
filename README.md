<p align="center">
  <a href="https://github.com/Yousofalali/qat"><img src="https://raw.githubusercontent.com/Yousofalali/qat/main/docs/assets/ati-v3-card.png" width="860" alt="QAT v3.0.0 — the ATI evidence upgrade" /></a>
</p>

<div align="center">
  <h1>Yousof Almalkawi</h1>
  <p><strong>Co-founder &amp; Chief Agentic Systems Architect at <a href="https://steadywrk.app/">STEADYWRK</a></strong> · Aqaba, Jordan</p>
  <p><em>Intent is a claim. Effect is evidence.</em></p>
  <p>I build the accountability layer for autonomous systems: <strong>authority, measured containment, observed effects, settlement and offline proof.</strong></p>
</div>

<p align="center">
  <a href="https://github.com/Yousofalali/qat/releases/tag/v3.0.0"><img alt="QAT v3.0.0" src="https://img.shields.io/badge/QAT-v3.0.0%20ATI-2ea44f?style=flat-square" /></a>
  <a href="https://github.com/Yousofalali/qat/actions/workflows/ci.yml"><img alt="QAT CI" src="https://github.com/Yousofalali/qat/actions/workflows/ci.yml/badge.svg?branch=main" /></a>
  <a href="https://yousofalali.github.io/qat/papers/qat-ati-2027.html"><img alt="ATI: 392 assertions · 192 adversarial attacks · 0 failures" src="https://img.shields.io/badge/ATI-392%20assertions%20%C2%B7%20192%20attacks-2ea44f?style=flat-square" /></a>
  <a href="https://github.com/Yousofalali/qat/blob/main/repro/RESULTS.md"><img alt="Reproduction: 170 checks · 166 passed · 0 failed · 4 ZK-only skips" src="https://img.shields.io/badge/repro-170%20checks%20%C2%B7%200%20failed-2ea44f?style=flat-square" /></a>
  <a href="https://yousofalali.github.io/qat/accreditation.html"><img alt="External audit: not performed" src="https://img.shields.io/badge/external%20audit-not%20performed-d9534f?style=flat-square" /></a>
  <a href="https://doi.org/10.5281/zenodo.25463794"><img alt="Software DOI: 10.5281/zenodo.25463794 (archives QAT v2.4.0)" src="https://zenodo.org/badge/DOI/10.5281/zenodo.25463794.svg" /></a>
</p>

<p align="center">
  <a href="https://github.com/Yousofalali/qat"><strong>QAT</strong></a> ·
  <a href="https://github.com/Yousofalali/qat/releases/tag/v3.0.0"><strong>v3.0.0 release</strong></a> ·
  <a href="https://yousofalali.github.io/qat/papers/qat-ati-2027.html"><strong>Technical report</strong></a> ·
  <a href="https://github.com/Yousofalali/qat/blob/main/ROADMAP.md"><strong>Roadmap</strong></a> ·
  <a href="https://yousofalali.github.io/qat/aegis.html"><strong>Live Proof Theatre</strong></a> ·
  <a href="https://github.com/Yousofalali/qat/issues/104"><strong>Break it</strong></a>
</p>

## What I am building now

### [QAT — prove what your AI agent actually did](https://github.com/Yousofalali/qat)

**Current release:** [QAT v3.0.0 — the ATI evidence upgrade](https://github.com/Yousofalali/qat/releases/tag/v3.0.0) · [Product page](https://qat.steadywrk.app) · [Technical report](https://yousofalali.github.io/qat/papers/qat-ati-2027.html) · [Adopt QAT](https://github.com/Yousofalali/qat/blob/main/ADOPTION.md) · [Sponsor the evidence work](https://github.com/Yousofalali/qat/blob/main/SPONSORS.md)

QAT turns a consequential agent action into an **effect transaction**:

```text
bounded trial → real-effect diff → policy verdict → commit/rollback → signed proof → human finality
```

The Rust workspace contains a signed Agent Flight Recorder, default-deny capability scopes, an MCP firewall, OS confinement (Windows AppContainer/Job Object, Linux Landlock/seccomp), deterministic policy, replay and offline `.qat-proof` bundles. **Aegis** adds proof-of-effect receipts and a browser Lens that recomputes the evidence; **Oracle** adds signed human escalation; **Probe** adds deterministic MCP proof-of-finding; **Lens** is the browser Proof Theatre that invites you to forge the evidence.

**v3.0.0 — what changed**

- **Boundary provenance:** fresh Aegis receipts sign the *measured* confinement fields — Landlock ABI, seccomp, BPF-LSM, cgroup, Windows AppContainer SID.
- **Real Linux runs:** 5/5 unprivileged Landlock ABI 8 + seccomp tests and 1/1 privileged cgroup-scoped BPF-LSM test passed on Ubuntu 24.04 kernel 7.0.
- **Challenge-bound attestation:** pinned-key EAT/CWT appraisal (COSE_Sign1 ES256/EdDSA, RFC 9711 claims) bound to a pre-execution challenge. No hardware quote claim.
- **Real Bulletproofs ZK:** two-sided Ristretto range proofs + fixed Merkle sibling disclosure + verifier-only WASM. Numeric-range predicates only.
- **QEMU proof layer:** pinned Alpine guest, real `unshare -n` isolation, qcow2 overlay rollback, signed `qat-vm.receipt/1`.
- **Cross-language reproduction kit (project-run):** 170 checks, 166 passed, 0 failed, 4 Bulletproof-only Python skips handled by browser/WASM; 17/17 tamper rejections; 30 verifier self-tests. ATI: 392 assertions, 192 adversarial attacks, 0 failures.

<p align="center">
  <a href="https://yousofalali.github.io/qat/aegis.html"><img src="https://raw.githubusercontent.com/Yousofalali/qat/main/docs/assets/aegis/aegis-tour.gif" width="860" alt="Animated tour of the QAT Aegis Proof Theatre: the thesis, effect timeline, tampered twin rejection and forgery lab" /></a>
</p>

**Proof, stated plainly:** all evidence is first-party and self-run; external audit, peer review, third-party reproduction, certification and standards adoption are **not held** — [verification &amp; accreditation register](https://yousofalali.github.io/qat/accreditation.html). The [papers library](https://yousofalali.github.io/qat/papers.html) has HTML, PDF, source and BibTeX. [Frontier signals 2027](https://github.com/Yousofalali/qat/blob/main/docs/FRONTIER_SIGNALS_2027.md) reads recent public work from Anthropic, OpenAI and NVIDIA against QAT's roadmap.

**Start here:** `qat aegis demo` · [Quickstart](https://github.com/Yousofalali/qat/blob/main/docs/QUICKSTART.md) · [Attack range + video](https://yousofalali.github.io/qat/aegis-attack-range.html) · [Drop-any-receipt verifier](https://yousofalali.github.io/qat/verify-receipt.html) · [ZK passport verifier](https://yousofalali.github.io/qat/passport-zk.html) · [Papers library](https://yousofalali.github.io/qat/papers.html) · [Verification register](https://yousofalali.github.io/qat/accreditation.html) · [Claude Code live proof](https://github.com/Yousofalali/qat/blob/main/docs/CLAUDE_CODE_LIVE_PROOF.md) · [AEGIS-Bench v0](https://github.com/Yousofalali/qat/blob/main/bench/aegis-bench-v0/README.md) · [Claim ledger](https://github.com/Yousofalali/qat/blob/main/docs/AEGIS_CLAIMS.md) · [Architecture](https://github.com/Yousofalali/qat/blob/main/docs/AEGIS_ARCHITECTURE.md)

**Download:** [QAT v3.0.0](https://github.com/Yousofalali/qat/releases/tag/v3.0.0) — Windows x64 CLI + HUD + installer, Linux x64/arm64, macOS x64/arm64, `.deb`/AppImage, CycloneDX SBOM, checksums and GitHub build-provenance attestations.

The first build’s adversarial review found four critical Windows issues; all four reproduced exploits are blocked in the current tree, and the [remediation and residual risks](https://github.com/Yousofalali/qat/blob/main/research/08-aegis-redteam-remediation.md) are published. If you run agents in production, I want to hear how you would attack this.

### [Guarana](https://github.com/Yousofalali/guarana)

An open-source Nintendo Switch 2 emulator tuned for integrated GPUs and handhelds. C++ emulator systems, Vulkan rendering, frame pacing, shader pipelines and performance investigation. Built on the Lichii emulator lineage; see the README for history and attribution.

**Explore:** [Project site and downloads](https://yousofalali.github.io/guarana/) · [Source](https://github.com/Yousofalali/guarana)

### [Proteus](https://github.com/Yousofalali/proteus)

An experimental Windows terminal in Rust that journals sessions, observes child processes, supports undoable commands and exposes real terminal sessions to MCP agents. An observability tool, not a command sandbox.

**Explore:** [README and demos](https://github.com/Yousofalali/proteus#readme) · [Releases](https://github.com/Yousofalali/proteus/releases)

## The idea behind the work

The agent economy has gateways that decide **before** an action and logs that describe it **afterwards**. Neither proves what changed. A gateway plus an identity passport gives you call-time permission — half a system. The missing half is the **effect transaction**: a portable, offline-verifiable record that binds authority, isolation, observed effects, a policy verdict, settlement and a named human decision where one is needed. A short-lived token expires; the receipt remains verifiable.

That is what QAT Aegis is for. The long version is in [the architecture](https://github.com/Yousofalali/qat/blob/main/docs/AEGIS_ARCHITECTURE.md).

## What I work on

- **Agent systems and security architecture** — capability scopes, deterministic allow/deny/review decisions, MCP integration, sandboxed trials, effect policy, signed evidence, offline verification.
- **Systems software** — Rust and C++ applications, multi-crate architecture, low-level process and filesystem work, local-first data, cross-platform packaging.
- **Evidence and trust tooling** — signed Merkle-DAG records, replay, canonicalization, proof bundles, selective disclosure, explicit trust boundaries.
- **GPU and performance engineering** — Vulkan rendering, wgpu, frame pacing, shader/pipeline work, integrated-GPU optimization.
- **Developer experience and delivery** — Python tooling, WebAssembly, release automation, installers, reproducible tests, technical docs.
- **Product architecture** — taking a hard technical problem from system design to usable software, measured behavior and an honest boundary.

**Core stack:** Rust · C++ · Python · JavaScript/TypeScript · WebAssembly · Vulkan · wgpu · SQLite · MCP · GitHub Actions

## How I work

I prefer measurable results to impressive-sounding claims. In QAT, Guarana and Proteus, performance and security statements are tied to documented methods, testable behavior and explicit limitations. I publish the source and the failures, and I welcome focused issues and adversarial review.

**Currently looking for:**

- gateway/harness and agent-manager design partners for QAT Aegis;
- safety, cryptography and red-team reviewers for the effect-receipt format;
- insurers, brokers and auditors who need recourse-grade evidence for agent actions;
- contributors for independent verifiers, effect adapters and benchmarks.

## More public work

- **Live products:** [Spend Firewall](https://spend.steadywrk.app) · [Agent Index](https://agents.steadywrk.app) · [Studio](https://studio.steadywrk.app) · [Advisory](https://advisory.steadywrk.app) · [Founder page](https://yousof.steadywrk.app) · [Storefront](https://steadywrk.app)
- **Showcases:** [Jordan at Night](https://yousofalali.github.io/jordan-at-night/) · [Jordan AI Noise](https://yousofalali.github.io/jordan-ai-noise/) · [SteadyWrk overview](https://yousofalali.github.io/steadywrk-fusion/)
- **Open tools and demos:** [GZAL GODLIKE P0](https://github.com/Yousofalali/gzal-godlike) · [Yansooni demo](https://yousofalali.github.io/yansooni-demo/)

## Connect

- **STEADYWRK:** [steadywrk.app](https://steadywrk.app/)
- **Profile and contact:** [yousof.steadywrk.app](https://yousof.steadywrk.app)
- **GitHub:** [QAT](https://github.com/Yousofalali/qat) · [Guarana](https://github.com/Yousofalali/guarana) · [Proteus](https://github.com/Yousofalali/proteus)
- **Press/research:** hello@steadywrk.app
