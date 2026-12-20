# Library highlights: 2026-W51

Source-checked notes added to the library this week (✅ primary source checked · 🟡 partly checked).

## Security

- **Anthropic expanding AI-research safeguards on future Opus models** ✅: Anthropic announced it will block LLM pretraining research on upcoming Opus models and has tuned public model training to cap automated LLM R&D gains near Opus 5.5. Standard software engineering and non-LLM ML work are not targeted, though false-positive refusals are expected with fallback to earlier models. ([source](https://www.anthropic.com/news/expanding-safeguards-ai-research))
- **Salt Code: policy enforcement inside AI coding assistants** ✅: Governance layer that enforces 140+ pre-built security policies directly inside AI coding assistants across generated APIs, MCP integrations, and agent tools. Aims to catch insecure API patterns and risky tool wiring at generation time rather than after merge. ([source](https://salt.security/code))
- **eCapture v2.12.2: eBPF SSL/TLS plaintext capture without a MITM proxy** ✅: Captures SSL/TLS plaintext on Linux and Android using eBPF probes with no MITM proxy or custom CA certificate required. The v2.12.2 release fixes GoTLS ELF/ABI handling, adds probe length validation, and updates OpenSSL HKDF early-secret handling—useful for inspecting outbound agent and MCP traffic on a Linux host. ([source](https://github.com/gojue/ecapture/releases/tag/v2.12.2))
- **MuseAi-Guard: sandboxed cage for local AI agents** 🟡: Cataloged local agent containment wrapper rebuilt on MSP-1 to isolate autonomous coding and personal agents after rogue behavior. KitPloit listing verified; direct GitLab source repository returned HTTP 429 during automated fetch. ([source](https://kitploit.com/tools/gitlab/git-fed/museai-guard))

## Coding agents & tooling

- **Harness-first SaaS: declarative filesystem configs and AGENTS.md (Sierra Unity)** ✅: Exposing an agent platform's configuration as a declarative directory of files with AGENTS.md and skills lets teams edit, diff, review, test, and deploy agent behavior with standard coding harnesses and Git CI/CD instead of opaque web UIs. Both the UI and API read the same underlying files, giving change management an automatic audit trail and rollback path. ([source](https://sierra.ai/blog/unity))

## Evals & verification

- **30-point production governance checklist for write-capable enterprise agents** 🟡: Before letting an LLM agent write to ERP, ticketing, or contract systems, enforce dedicated agent identities, narrow non-generic write tools, schema validation into an exception queue with no auto-retry, idempotency keys, code-enforced dollar/volume caps, closed-period checks at posting time, and a read-only kill switch. Shadow-mode runs against live human traffic build real golden sets before turning on live writes. ([source](https://www.varickagents.com/))
- **SemiAnalysis GDPx benchmark for frontier economic and engineering tasks** ✅: GDPx evaluates frontier models across nine high-value domains—cyber, bio, finance, legal, quant, chip/hardware design, software engineering, materials science, and alignment—using multi-step tasks closer to paid knowledge work than short academic benchmarks. Useful as a domain-level sanity check when comparing frontier releases on complex agentic work. ([source](https://newsletter.semianalysis.com/p/gdpx-measuring-frontier-model-capabilities))

## Agent-first design

- **Industrial Atlas: AI transformation map across 1,012 NAICS industries** ✅: Interactive browsable atlas generated with a frontier model mapping concrete AI workflow transformation opportunities across all 1,012 NAICS industry classifications. A clean reference pattern for turning structured taxonomies into agent-generated interactive web artifacts. ([source](https://industrial-atlas.netlify.app/))

## Voice, video, creativity, animation

- **Code-driven 2D/3D video generation combining code gen with static reference frames** ✅: Even without a dedicated video diffusion model, frontier coding models can produce animated 2D and 3D videos by writing programmatic animation code paired with static generated reference frames. Treating video as code plus keyframes keeps timing, labels, and camera moves deterministic and editable. ([source](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/))
