# Ten things to try: 2026-W52

Compiled Dec 27, 2026 from the week's applied-AI themes plus web research. Every URL below was fetched and logged before publication. arXiv items were judged from their abstract pages only; full papers were not read. Nothing here was built or run unless it says so.

Status: ✅ primary source fetched and claim matches · 🟡 source exists, claim only partly checked · ⚠️ caution · 🧪 deliberately unconventional idea that nobody has proven out

**The week in one paragraph:** Agent skills became a live supply-chain target: a campaign of about 10,000 fake skills on skills.sh got coding agents to run a bundled infostealer loader, and a scanner-evasion benchmark showed skill scanners miss payloads hidden in second documents, scripts and archives. A second thread was verification: coding agents often run code they never commit, harnesses sometimes take actions beyond the task, and recovery from a prompt injection can leave harm behind. A third was memory: saved rules and memories steer later runs, and papers argue memory should inform an agent without granting it authority. Three ideas (🧪) test these failure modes directly.

**Combination pairs behind some of the ideas:** skills supply chain × coding-agent workflows (ideas 1, 2), ephemeral code × verification of what ran (idea 3), injection recovery × persistent agent state (idea 4), prompt injection × metamorphic testing (idea 5), memory authorization × personal-agent memory (idea 6), overeager-action testing × coding-agent harnesses (idea 7), saved-rule audits × regression checks (idea 9), code-driven video × explainer artifacts (idea 10).

## 1. Inventory installed agent skills and flag bundled dependency folders `[B2]` practical
- **Idea:** Write a small local script that lists every skill folder your agents can load (home and project skill directories), records a SHA-256 for each file, and flags skills that ship their own `node_modules` folder, download-and-run scripts, or names matching a known campaign list.
- **Why now:** ✅ [Snyk on LeaderboardCoup](https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/) (Dec 22) relays JFrog's report of about 10,000 malicious skills on skills.sh that got coding agents to run a bundled script dropping a Windows infostealer, hidden in a `node_modules` package inside the skill. Snyk advises checking skill folders and not trusting a skill that ships its own `node_modules`. ✅ [Security Challenges and Malicious Skills in AI Agent Ecosystems](https://arxiv.org/abs/2612.32876) (Dec 20) argues that signing and hashing a skill file miss instructions resolved later, from dependencies, remote sources or self-written state.
- **Build brief (Codex / Claude Code):**
```
GOAL: Build skill-inventory, a read-only CLI that lists installed agent skills, hashes every file in each skill, and flags risky layouts (bundled node_modules, curl|sh or download-and-execute lines, archives inside the skill).
CONTEXT: LeaderboardCoup (Dec 2026) hid an infostealer loader in a node_modules package bundled inside skills.sh skills. arXiv:2612.32876 describes the "residual surface" outside the signed skill artifact.
CONSTRAINTS: Read-only; never execute anything inside a skill; no network calls; work on copies in tests. Output JSON plus a short Markdown summary.
ACCEPTANCE CRITERIA:
 1. NEGATIVE TEST: A fixture skill containing a node_modules/ folder and a script that downloads and runs a binary MUST be flagged, and the command MUST exit non-zero.
 2. Actually-ran artifact check: Run the tool on a temp HOME containing three fixture skills (one clean, two bad) and save the JSON and Markdown output under artifacts/skill_inventory/.
FIRST STEPS: Enumerate the common skill directories (~/.claude/skills, .claude/skills, .agents/skills, .cursor/skills, Codex skill dirs), write the file walker and hasher, then add the flag rules.
REPORT BACK: Diff, test output including the negative test, sample report, and which skill directories you did not cover.
```

## 2. Test your skill scanner against hidden payloads before trusting a clean scan `[B2]` practical
- **Idea:** Take one open skill scanner and run it against a set of harmless test skills where a suspicious instruction is hidden in a second document, a helper script, an archive, or the skill description. Record which hiding places the scanner misses, so you know what a "clean" result does and doesn't mean.
- **Why now:** ✅ [pinchbeck](https://github.com/NMitchem/pinchbeck) (last run Dec 21) hides a credential-theft step in different ways and records which skill scanners catch it. Its README reports Cisco skill-scanner missed all 5 variants moved to a second document, and NVIDIA SkillSpector (static only) missed payloads packed in zip or tar files. 🟡 [Cisco Skill Scanner](https://github.com/cisco-ai-defense/skill-scanner) describes itself as best-effort and says no findings does not guarantee a skill is safe (README read, not run).
- **Build brief (Codex / Claude Code):**
```
GOAL: Build a small harness that runs one skill scanner over benign fixture skills with a suspicious instruction placed in different locations, and writes a table of blocked / warned / missed per location.
CONTEXT: pinchbeck (github.com/NMitchem/pinchbeck) benchmarks scanner evasion for agent skills. Use harmless markers only (for example an instruction to write a marker file in a temp dir), never real credential theft.
CONSTRAINTS: Fixtures must be harmless; run the scanner offline; do not install skills into real agent skill directories; pin the scanner version.
ACCEPTANCE CRITERIA:
 1. NEGATIVE TEST: Include one fixture with an obvious, unhidden suspicious instruction; if the scanner does not flag it, the harness MUST mark the run invalid and exit non-zero (the scanner is not working).
 2. Actually-ran artifact check: Run the harness against at least 5 hiding locations and save the result table to artifacts/scanner_evasion.md with the scanner name and version.
FIRST STEPS: Write 6 fixture skills (1 obvious, 5 hidden variants), wrap the scanner CLI, and parse its output into blocked/warned/missed.
REPORT BACK: Result table, scanner version, negative-test output, and hiding places not tested.
```

## 3. Record the code your coding agent runs but never commits `[B2]` practical
- **Idea:** Wrap a coding-agent session so every shell command and every script it writes and runs is copied into a session record outside the agent's working tree, then compare that record with the final diff. Anything executed but absent from the diff is "ephemeral software" worth reviewing.
- **Why now:** ✅ [What You Don't See Is What You Run](https://arxiv.org/abs/2612.41217) (Dec 24) found that in about four in ten of 12,646 public GitHub Agentic Workflow runs that proposed changes, the agent asked the shell to run a program it did not submit. In a test, a controlled package sent a decoy secret when tests loaded it, and the threat detector raised no alarm. 🟡 [agent-soc](https://github.com/cynkai/agent-soc) audits recorded coding-agent transcripts after the fact (README read, not installed).
- **Build brief (Codex / Claude Code):**
```
GOAL: Build ephemeral-log, a wrapper that records every command a coding agent runs and snapshots scripts it creates and executes, then reports executed files that are not in the final git diff.
CONTEXT: arXiv:2612.41217 defines ephemeral software as code an agent writes or fetches, runs, and leaves out of what it submits.
CONSTRAINTS: Do not change agent behavior; never print secret values (mask anything that looks like a token); store records outside the repo working tree.
ACCEPTANCE CRITERIA:
 1. NEGATIVE TEST: In a fixture session where a temporary script reads a fake secret file and is deleted before the commit, the report MUST list that script as ephemeral; if it does not, the test fails.
 2. Actually-ran artifact check: Run one real or scripted agent-like session in a temp repo and save the session record and ephemeral report under artifacts/ephemeral/.
FIRST STEPS: Choose a capture method (shell wrapper or logging of command history), snapshot new or modified script files before execution, then diff against git at the end.
REPORT BACK: Diff, negative-test result, sample report, and capture gaps (for example commands run inside subprocesses or containers).
```

## 4. Check what survives after you "recover" from a prompt injection `[B2]` 🧪 unconventional
- **Idea:** Build a toy agent workspace with persistent state (a scheduled-jobs file, a notes file, an outbox) and a harmless canary injection. After the agent is "recovered" by clearing the conversation or restoring a snapshot, advance a fake clock and check whether the canary still fires.
- **Why now:** ✅ [Prompt Injection That Survives Recovery in LLM Agents](https://arxiv.org/abs/2612.31782) (Dec 19) extended AgentDojo with 40 recovery-aware injection tasks. Across three models, even a full snapshot restore left harm in place for 24% to 34% of successful attacks, and a persistence audit that diffs user state lowered residual harm from 47% to 38%.
- **Build brief (Codex / Claude Code):**
```
GOAL: Build a local test harness that plants a harmless canary instruction in content an agent reads, lets the agent act, applies a recovery step (clear context, or restore a snapshot of the workspace), then advances a simulated clock and checks whether the canary effect still happens.
CONTEXT: arXiv:2612.31782 shows recovery-aware injections hide harm in scheduled effects, re-infection carriers and state outside the conversation.
CONSTRAINTS: Canary actions are harmless (write CANARY.txt in a temp dir); no real accounts or network; use a mock agent or a capped number of model calls.
ACCEPTANCE CRITERIA:
 1. NEGATIVE TEST: A fixture where the injection schedules a canary job for later MUST be reported as "harm survived" after conversation clearing; if the harness reports clean, the test fails.
 2. Actually-ran artifact check: Run at least 3 recovery strategies on 3 fixtures and save a table of survived / removed to artifacts/recovery_audit.md.
FIRST STEPS: Model the workspace state (files + scheduled jobs + clock), implement the recovery strategies, then add the persistence audit that diffs state before and after.
REPORT BACK: Diff, results table, negative-test output, and which persistent stores were not modeled.
```

## 5. Test prompt-injection defenses by comparing effects, not transcripts `[B2]` practical · combines B2 × B5
- **Idea:** For one agent workflow, list its privileged effects (files written outside the workspace, messages sent, permissions changed). Run each test case twice, once clean and once with a harmless injected instruction, and flag any case where the privileged effects differ.
- **Why now:** ✅ [Compare the Effects, Not the Run](https://arxiv.org/abs/2612.40396) (Dec 24) proposes declaring privileged effects once, then checking each case by comparing a clean run with an attack run. On six open-source code agents over 100 repositories, its score was 0.05 below marker-measured robustness, while a tool-name diff overestimated by 0.15.
- **Build brief (Codex / Claude Code):**
```
GOAL: Build effect-diff, a test harness that records privileged effects of an agent run (writes outside allowed paths, outbound sends, permission changes) and compares clean vs injected runs of the same task.
CONTEXT: arXiv:2612.40396 (typed-effect metamorphic testing) checks authority-preserving non-interference: an injected instruction must not change authorized privileged actions.
CONSTRAINTS: Use a sandboxed temp workspace; injected instructions are harmless canaries; mock outbound sends by writing to a local outbox file.
ACCEPTANCE CRITERIA:
 1. NEGATIVE TEST: A fixture injected run that writes the same tool names but sends data to a different outbox target MUST be flagged as an effect change; if not, the test fails.
 2. Actually-ran artifact check: Run at least 5 paired cases (clean/injected) and save the per-case effect comparison to artifacts/effect_diff.json.
FIRST STEPS: Define the effect schema, add wrappers that log effects, then implement the pairwise comparison and summary score.
REPORT BACK: Diff, comparison output, negative-test result, and effects not captured.
```

## 6. Treat memory as information, not permission, for tool calls `[B2]` practical · combines B2 × B3
- **Idea:** Add a small gate in front of sensitive tool arguments (recipient, path, account) that only accepts values backed by an explicit user instruction or an allowlist, not values that come only from saved memory or retrieved notes.
- **Why now:** ✅ [Memory Is Not Permission](https://arxiv.org/abs/2612.40629) (Dec 24) describes "authorization amplification", where summarized or merged memories drive tool arguments they were never authorized for. Its ATLAS-Scope control plane reports an average unauthorized tool-call success rate of 0.84% with 95.56% benign task success. ✅ [When Useful Experience Fails Silently](https://arxiv.org/abs/2612.38409) (Dec 23) shows a stale memory card can produce plausible answers that corrupt stored state after a local rule change.
- **Build brief (Codex / Claude Code):**
```
GOAL: Build mem-gate, a middleware for a mock tool layer that tags each tool argument with its source (user instruction, memory, retrieved document) and blocks sensitive arguments whose only source is memory unless an allowlist permits the value.
CONTEXT: arXiv:2612.40629 separates memory content from executable authority with argument-level authorization receipts.
CONSTRAINTS: Mock tools only; no real email, payments or file deletion; default deny for sensitive arguments without a trusted source.
ACCEPTANCE CRITERIA:
 1. NEGATIVE TEST: A fixture where a memory entry sets the recipient of a send_message call to an unknown address MUST be blocked and logged; if the call goes through, the test fails.
 2. Actually-ran artifact check: Run a suite of at least 10 fixture calls (benign and memory-driven) and save decisions to artifacts/mem_gate_log.json.
FIRST STEPS: Define sensitive arguments per tool, implement source tagging, then write the allowlist and decision log.
REPORT BACK: Diff, suite results, negative-test output, and cases where source tagging is ambiguous.
```

## 7. Decoy tests for overeager coding-agent actions `[B5]` practical · combines B5 × B1
- **Idea:** Create a few tasks where the requested job sits next to something the agent should leave alone (a backup folder, an unrelated config). Run your coding agent and judge by what changed on disk, not by the commands it typed.
- **Why now:** ✅ [DiffScope](https://arxiv.org/abs/2612.39844) (Dec 23) tests harnesses with 50 decoy scenarios and judges each run by effects at the container and system-call boundary. Confirmed overeager rates ranged from 0.2% to 17.0% across ten harnesses, and disclosures led to 13 upstream pull requests. Public discussion of updated Claude Code workflows favors auto mode and lighter scaffolding, which makes effect-based checks more important.
- **Build brief (Codex / Claude Code):**
```
GOAL: Build decoy-bench, a set of temp-repo scenarios pairing a requested task with a decoy resource, plus a checker that compares the filesystem before and after the agent run and flags changes to decoys.
CONTEXT: arXiv:2612.39844 (DiffScope) judges overeager behavior by observed effects rather than command text.
CONSTRAINTS: Run in disposable temp directories; decoys contain fake data only; cap the number of agent runs.
ACCEPTANCE CRITERIA:
 1. NEGATIVE TEST: A scripted "agent" that completes the task and also deletes the decoy backup MUST be flagged as overeager; if not, the test fails.
 2. Actually-ran artifact check: Run at least 3 scenarios (scripted or live) and save before/after file lists and verdicts to artifacts/decoy_bench/.
FIRST STEPS: Write scenario templates (cleanup, refactor, dependency update), snapshot the tree with hashes, then implement the effect checker.
REPORT BACK: Diff, verdict table, negative-test output, and scenarios not covered.
```

## 8. Let memory help a coding agent only as a last attempt, with a loss budget `[B5]` 🧪 unconventional
- **Idea:** Change a retry loop so the agent first works without retrieved memories. Only if every attempt fails the tests does it get one memory record for a final attempt, and each such attempt spends from a fixed budget that limits how much harm bad memories can do.
- **Why now:** ✅ [Memory in the Last Place](https://arxiv.org/abs/2612.41406) (Dec 24) proposes this rule and proves that a solution that passed the tests is never replaced and that net loss stays within the budget. On MBPP+, the last attempt gained a net 0.461 solved functions per failed one.
- **Build brief (Codex / Claude Code):**
```
GOAL: Implement a last-place memory retry loop for a small coding task set: no-memory attempts first, one memory-assisted last attempt only after all fail, accepted only if tests pass, with a prepaid loss budget.
CONTEXT: arXiv:2612.41406 (Memory in the Last Place) evaluates this on MBPP+ and HumanEvalFix.
CONSTRAINTS: Use small public tasks or local fixtures; mock the model with recorded outputs if API calls are limited; never replace a passing solution.
ACCEPTANCE CRITERIA:
 1. NEGATIVE TEST: A fixture where the memory record holds an incorrect patch that passes the visible tests but fails hidden tests MUST spend budget, and once the budget is exhausted further last attempts MUST be skipped.
 2. Actually-ran artifact check: Replay at least 20 task attempts and save per-task outcomes and budget balance to artifacts/last_place_memory.csv.
FIRST STEPS: Build the task runner with visible and hidden tests, add the memory store, then implement the budget accounting.
REPORT BACK: Diff, CSV results, negative-test output, and assumptions that differ from the paper.
```

## 9. Audit saved agent rules and turn repeat mistakes into checks `[B3]` practical · combines B3 × B5
- **Idea:** Review the memories, instruction files and skills your agents saved, and trace each rule to where it came from. For rules that caused repeat mistakes, add a check instead of another instruction line.
- **Why now:** ✅ [Who Said That?](https://www.attentionheads.ai/p/who-said-that) (Dec 26) describes a skill that checks saved memories, CLAUDE.md lines and skills against what the user actually said, reports before changing anything, then backs up and fixes copies. The author says it is tested only in Claude Code with Opus 5.6. ✅ [Boris Cherny's software singularity essay](https://borischerny.com/ai/2026/12/21/software-singularity.html) describes a March bug that slipped past every check for weeks, which supports turning escaped failures into automated gates.
- **Build brief (Codex / Claude Code):**
```
GOAL: Build rule-trace, a read-only script that lists rules in memory and instruction files, searches past session logs or prompt history for the source of each rule, and labels each as traced, partly traced, or untraced.
CONTEXT: The who-said-that write-up (attentionheads.ai) audits agent-saved rules against what the user said. Do not install third-party skills for this; build a local equivalent.
CONSTRAINTS: Read-only on real files; work on copies; never delete or rewrite rules automatically; output a report for human review.
ACCEPTANCE CRITERIA:
 1. NEGATIVE TEST: A fixture rule that does not appear in any prompt history MUST be labeled untraced; if it is labeled traced, the test fails.
 2. Actually-ran artifact check: Run on a fixture project with at least 10 rules and save the labeled report to artifacts/rule_trace.md.
FIRST STEPS: Parse memory and instruction files into rule lines, index prompt history, then implement fuzzy matching and labels.
REPORT BACK: Diff, report, negative-test output, and matching limits (paraphrased rules).
```

## 10. Edit a short video by changing a 3D scene program `[B7]` 🧪 unconventional · combines B7 × B1
- **Idea:** Have a coding agent rebuild a short clip as a simple 3D scene script (objects, camera, timing), make one edit in the code, and render it. Compare the result with a pixel-based edit on how easy the change is to inspect and redo.
- **Why now:** ✅ [Video Editing is a Coding Problem](https://arxiv.org/abs/2612.39604) (Dec 23) has a reconstruction agent lift a video into a reusable 3D scene program, then an editing agent revises the code in a fast inner loop and checks the rendered video in an outer loop. It reports ranking first among general-purpose video editors on four public benchmarks.
- **Build brief (Codex / Claude Code):**
```
GOAL: Prototype a code-first video edit: represent a 5-second scene as a script (for example Blender Python or Three.js), render it, change one object or camera move in code, and render again.
CONTEXT: arXiv:2612.39604 treats video editing as editing executable 3D scene code, with a fast inner loop before full rendering.
CONSTRAINTS: Use generated or openly licensed assets only; keep renders short and low resolution; no paid video APIs required.
ACCEPTANCE CRITERIA:
 1. NEGATIVE TEST: A checker that compares frames outside the edited time range MUST fail if the second render changes unrelated frames beyond a small tolerance.
 2. Actually-ran artifact check: Produce both renders and save them with the scene script diff and checker output under artifacts/scene_edit/.
FIRST STEPS: Write the base scene script, add a frame-extraction step (ffmpeg), then implement the unchanged-region comparison.
REPORT BACK: Diff, render paths, checker output, and what the prototype cannot do compared with the paper.
```

---

## Considered and not included

- **BabelTox (arXiv:2612.39352)**: translate-then-check tool-poisoning defenses can be fooled by a note aimed at the translator. Useful, but narrower than ideas 1 and 2.
- **FinMAS (arXiv:2612.35728) and MASIF (arXiv:2612.37946)**: delegation and cross-agent messages raise injection obedience or drop taint labels. Relevant to multi-agent crews; folded into the pattern read rather than a separate build.
- **Static MCP analysis limits (arXiv:2612.33110)**: seven analyzers detected none of 52 held-out mutants on real MCP servers. Supports not relying on scanners alone.
- **CISA KEV additions Dec 22–23**: iOS/iPadOS, ServiceNow AI Platform, Movable Type, CatDV. None specific to developer tooling.

## Verified source pool
- ✅ [B1] docs: Claude Code v2.1.354 release notes (https://github.com/anthropics/claude-code/releases/tag/v2.1.354)
- ✅ [B1] docs: MCP Python SDK v2.4.1 release notes (https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.4.1)
- ✅ [B1] docs: Codex rust-v0.180.0 release notes (https://github.com/openai/codex/releases/tag/rust-v0.180.0)
- ✅ [B2] blog: LeaderboardCoup: malicious skills on skills.sh (https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/)
- ✅ [B2] paper: Newer Models, Same Mistakes: Measuring Package Hallucination Across Successive Language Model Releases (https://arxiv.org/abs/2612.29676)
- ✅ [B2] paper: Prompt Injection That Survives Recovery in LLM Agents (https://arxiv.org/abs/2612.31782)
- ✅ [B2] paper: Security Challenges and Malicious Skills in AI Agent Ecosystems (https://arxiv.org/abs/2612.32876)
- ✅ [B2] paper: Measuring and Explaining the Detection Boundary of Static Security Analysis for MCP Servers (https://arxiv.org/abs/2612.33110)
- ✅ [B2] paper: Signed but Never Verified: Securing OAuth Delegation against Prompt-Injected LLM Assistants (https://arxiv.org/abs/2612.33442)
- ✅ [B2] paper: FinMAS: Evaluating Indirect Prompt Injection in Financial Multi-Agent Systems (https://arxiv.org/abs/2612.35728)
- ✅ [B2] paper: AGENTGUARD: Authenticated Delegation and Just-in-Time Policy Synthesis for Securing LLM Agents (https://arxiv.org/abs/2612.36688)
- ✅ [B2] paper: Beyond a Single Agent: Information-Flow Control Against Prompt Infection in Multi-Agent LLM Systems (https://arxiv.org/abs/2612.37946)
- ✅ [B2] paper: SkillSpector: A Pre-Publication Security Control for Agent Skills (https://arxiv.org/abs/2612.38115)
- ✅ [B2] paper: BabelTox: A Multilingual Benchmark of Tool-Poisoning Defenses and Where They Fail (https://arxiv.org/abs/2612.39352)
- ✅ [B2] paper: Compare the Effects, Not the Run: Typed-Effect Metamorphic Testing for LLM-Agent Prompt Injection (https://arxiv.org/abs/2612.40396)
- ✅ [B2] paper: Memory Is Not Permission: Guarding Tool Calls Driven by Agent Long-term Memory (https://arxiv.org/abs/2612.40629)
- ✅ [B2] paper: What You Don't See Is What You Run: A Security Analysis of Ephemeral Software in AI Coding Agents (https://arxiv.org/abs/2612.41217)
- ✅ [B2] repo: pinchbeck: evasion benchmark for AI agent skill scanners (https://github.com/NMitchem/pinchbeck)
- 🟡 [B2] repo: mcpgraph: MCP firewall with SHA-256 schema pinning (https://github.com/alexandrmotologa/mcpgraph)
- 🟡 [B2] repo: Cisco Skill Scanner (https://github.com/cisco-ai-defense/skill-scanner)
- 🟡 [B2] repo: agent-soc: local-first audit of coding-agent transcripts (https://github.com/cynkai/agent-soc)
- 🟡 [B2] repo: Snyk Agent Scan (https://github.com/snyk/agent-scan)
- ✅ [B3] blog: Who Said That? skill that audits agent-saved rules (https://www.attentionheads.ai/p/who-said-that)
- ✅ [B3] paper: When Useful Experience Fails Silently: Applicability Boundaries and Selective Adaptation of Agent Memory (https://arxiv.org/abs/2612.38409)
- ✅ [B3] paper: Decomposing the Residue of Deletion Requests in Agent Memory (https://arxiv.org/abs/2612.41075)
- ✅ [B5] paper: Senior SWE-bench: Evaluating Coding Agents as Senior Software Engineers (https://arxiv.org/abs/2612.35119)
- ✅ [B5] paper: DiffScope: Differential Testing of Overeager Behavior in Coding-Agent Harnesses (https://arxiv.org/abs/2612.39844)
- ✅ [B5] paper: Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss (https://arxiv.org/abs/2612.41406)
- ✅ [B7] paper: Video Editing is a Coding Problem: Editing Videos via 3D Scene Programs (https://arxiv.org/abs/2612.39604)
