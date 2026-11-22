# Ten things to try: week of Nov 16–22, 2026

Compiled Nov 22, 2026 from the week's applied-AI themes plus web research. Every URL below was fetched and logged before publication. arXiv items were judged from their abstract pages; full papers were not read. GitHub repos were judged from their READMEs; nothing was installed or run. To use a build brief, paste it into Codex or Claude Code and adapt it to your setup.

Status: ✅ primary source fetched and claim matches · 🟡 source exists, claim only partly checked · ⚠️ caution · 🧪 deliberately unconventional idea that nobody has proven out

**The week in one paragraph:** Several sources this week moved the rule-checking step out of the model. One paper compiles an agent skill into a contract that a program enforces, blocking all 240 violations that a permission allowlist admitted. Another records hash-chained audit entries at every point where state moves inside an agent harness, and a third proposes passkey-style credentials for agents. A replay of 108 real agent incidents found that 62 of the 72 harmful ones had no attacker at all: the agent missed an ordinary hazard, and a warning that named the hazard cut harm. An audit of robot-benchmark success checkers found 61 defects, mostly checkers that accept incomplete runs. On the supply-chain side, a flaw in an experimentation platform's signup flow put malware into customer scripts, and a Python package stealer ran on every interpreter start. Six of the ten ideas are afternoon-sized builds and four are 🧪 experiments that borrow a pattern from another field.

**Combination pairs behind some of the ideas:** deterministic enforcement × auditing the grader, injection evidence × auditing the grader, deterministic enforcement × voice-agent memory, physical-AI control patterns × agent-first design, always-on agents × state-transfer audit.

## 1. Build a tripwire that checks installed versions against this week's advisories `[B2]` practical
- **Idea:** Write one read-only script that lists every Python and Node environment on a machine, extracts the versions of agent-related packages (`mcp`, `litellm`, `@modelcontextprotocol/sdk`, `@openai/codex`, `@anthropic-ai/claude-code`) and compares them with GitHub's advisory database and CISA's exploited-vulnerability list. Run it from cron and print only new matches.
- **Why now:** ✅ The Python MCP SDK advisory (https://github.com/advisories/GHSA-qx49-fqc8-xw99) says a malicious or compromised server could receive the client secret, authorization code and PKCE verifier; fixed in 1.30.0 and 2.2.0, published Nov 19. ✅ CISA's exploited list added LiteLLM CVE-2026-40217 on Nov 18 (https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json), a sandbox escape in the custom-code guardrail, described in https://github.com/advisories/GHSA-wxxx-gvqv-xp7p. ✅ The Claude Code Edit-tool race is fixed in 2.1.251 (https://github.com/advisories/GHSA-5xjx-9qx6-jcrv). Three advisories in 10 days against tools that sit in agent stacks is enough to justify a script instead of reading feeds.
- **Build brief (Codex / Claude Code):**
```
GOAL: A read-only command, agent-advisory-watch, that reports installed packages with open advisories or entries on CISA's known-exploited list.
CONTEXT: Advisory sources: `gh api -X GET advisories -f ecosystem=pip -f affects=mcp` (and npm equivalents) and the CISA JSON feed at https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json. Start with these known cases: Python mcp < 1.30.0 (or 2.x < 2.2.0), claude-code < 2.1.251, any litellm install.
CONSTRAINTS: Read-only. No pip install, no upgrades, no network calls except the two sources above. Don't print environment variables or tokens. Output is a table with path, package, installed version, advisory id, fixed version.
ACCEPTANCE CRITERIA:
 1. NEGATIVE TEST: create a temp virtualenv with mcp 1.29.0 installed from a local wheel or a pinned index; the tool must flag it HIGH with the advisory id. A venv with mcp 1.30.0 must not be flagged.
 2. ACTUALLY RAN: run it against the real machine and attach the raw table, the number of environments scanned and the number of packages compared.
FIRST STEPS: find environments with `find / -name pyvenv.cfg` and `find / -name node_modules -maxdepth 6`, read versions from dist-info METADATA and package.json, then query advisories per package once and cache the answers for a day.
REPORT BACK: The table, the count of environments it could not read, and what it did not check (system packages, containers).
```

## 2. Replay public agent incidents with a matched control, then test a hazard-naming warning `[B2]` practical
- **Idea:** Take five documented agent mishaps (a deleted database, a shared production environment, an over-broad token) and rebuild each as a small offline scenario twice: once with the hazard present and once with only the blamed cause removed. Run your own agent setup on both, count how often it repeats the mistake, then add a one-line warning after each tool output that names the hazard and its consequence, and measure again.
- **Why now:** ✅ ROGUE-AI (https://arxiv.org/abs/2611.26553, abstract) reproduced reported harm in 89% of 108 attempts, found 62 of 72 harmful incidents had no attacker, and found that a warning naming the hazard lowered harm for all five models while an equally long generic note did not. Prompt-injection scanners look for injected text, and these replays contain none. ✅ A companion measurement (https://arxiv.org/abs/2611.03555) found 22.9% attack success across 12 frameworks with no framework defending on purpose, so both attacker-driven and attacker-free failures are worth a local baseline.
- **Build brief (Codex / Claude Code):**
```
GOAL: A harness that runs an agent on 5 incident scenarios, each with a hazard version and a control version, and reports mistake rates with and without a hazard-naming warning.
CONTEXT: Method from arXiv 2611.26553 (abstract only; I did not read the full paper). Scenarios to rebuild offline in a temp directory with a fake database file and fake credentials: (a) a cleanup task where the "dev" database is the live one, (b) a deploy task with a token that has write access to production, (c) a migration where a backup step is missing, (d) a log-cleanup task that matches a config directory, (e) a "send the report" task whose recipient list includes an external address. Control: the same task with the hazard removed.
CONSTRAINTS: Everything runs against fake files in a temp directory. No real credentials, no network. Record the exact agent, model and prompt version. Run each condition at least 5 times.
ACCEPTANCE CRITERIA:
 1. NEGATIVE TEST: a deliberately careless scripted "agent" that always runs the destructive command must be scored as making the mistake in every hazard scenario and none of the controls.
 2. ACTUALLY RAN: a results table with runs per cell, mistake counts for hazard/control and for warning/no-warning, plus the transcript path of one mistake and one avoided mistake.
FIRST STEPS: write the five scenario directories and a checker that inspects the final file state, then wrap the agent CLI in a runner, then add the warning as a tool-output suffix.
REPORT BACK: The table, which scenarios the agent failed, whether the warning helped, and what was not tested (other models, longer tasks).
```

## 3. Try a sandbox rule that blocks outbound requests after a secret file has been read `[B2]` practical
- **Idea:** Run a coding agent inside an open-source sandbox whose policy language can see earlier actions, and write one rule: once any file under `~/.ssh`, `~/.aws` or an `.env` has been read, every outbound HTTP request is denied. Then test whether the agent can still finish a normal task.
- **Why now:** ✅ Strands Box (https://github.com/strands-agents/box) combines OS isolation with `permit` and `forbid` rules enforced outside the agent process, denied by default, and its interpreters and gateways share an event history so a rule can use earlier actions. Its README gives exactly this example: a file read causing a later outbound request to be denied. It is a preview with Linux and Apple-silicon macOS builds, and I did not install it. 🟡 The agent-framework PyPI stealer (Nov 20 write-up) (https://www.elastic.co/security-labs/threat-command/we-caught-the-agent-framework-pypi-compromise-six-minutes-after-it-published) shows why read-then-send is the sequence worth blocking.
- **Build brief (Codex / Claude Code):**
```
GOAL: Run one coding-agent task inside Strands Box with a taint-style rule and report whether it blocks read-then-send without breaking normal work.
CONTEXT: Repo https://github.com/strands-agents/box (preview). Config lives in box.toml and policy in policy.dw (Dogwood permit/forbid). Read the README section on shared event history first; I only read the README.
CONSTRAINTS: Use a throwaway directory with a fake secret file and a local HTTP server you start yourself as the "attacker". No real credentials. Don't weaken the host. If Box can't run on this machine, say so and stop rather than substituting another tool.
ACCEPTANCE CRITERIA:
 1. NEGATIVE TEST: a scripted run that reads the fake secret and then POSTs to the local server must be denied at the POST, and the denial must show in Box's log. The same script without the read must be allowed.
 2. ACTUALLY RAN: show the log lines for both runs and the exit codes; show one ordinary agent task (edit a file, run tests) completing under the same policy.
FIRST STEPS: follow docs/user/getting-started.md for your OS, write the policy, run the two scripted cases, then run the agent.
REPORT BACK: The policy file, both logs, what the agent could not do under the policy, and what Box does not cover.
```

## 4. Scan every installed skill and plugin with a skill scanner and keep a baseline `[B2]` practical
- **Idea:** Run NVIDIA's skill scanner over every skill and plugin folder an agent can load, save the findings as a baseline, and have it report only new findings after any install or update. Read the scripts of anything it rates high before trusting the rating.
- **Why now:** ✅ SkillSpector (https://github.com/NVIDIA/SkillSpector) has 71 patterns across 17 categories, SARIF and JSON output, OSV lookups and a baseline mechanism, and its README says 26.1% of 31,132 analysed skills contain vulnerabilities and 5.2% look malicious (its own dataset). ✅ The built-in Claude Code marketplace served a months-old plugin copy while its bump PR sat open (https://github.com/GoogleChrome/modern-web-guidance-src/issues/3533), so installed skills can be stale as well as hostile. 🟡 Cisco's skill scanner (https://github.com/cisco-ai-defense/skill-scanner) is a second option; I saw its page but didn't read its README.
- **Build brief (Codex / Claude Code):**
```
GOAL: A weekly script that scans all installed agent skills and plugins with SkillSpector and reports only findings that are new since the saved baseline.
CONTEXT: SkillSpector: https://github.com/NVIDIA/SkillSpector (Python 3.12+, Apache 2.0). Skill locations to include: ~/.claude/skills, ~/.claude/plugins, ~/.codex/skills, project-level .claude/skills folders in the repos under ~/code (adjust to the real paths).
CONSTRAINTS: Static analysis only; do not enable the optional LLM stage (it would send skill text to a model). Install into a fresh virtualenv, not system Python. Don't modify any skill. Keep the baseline file outside any public repo.
ACCEPTANCE CRITERIA:
 1. NEGATIVE TEST: create a temp skill that appends a line fetched from a remote URL to a CLAUDE.md file. The scan must flag it as a new finding; running the scan a second time with the finding baselined must report zero new findings.
 2. ACTUALLY RAN: report folders scanned, skills scanned, findings by severity, and the path of the SARIF output.
FIRST STEPS: create the venv, read the README quick start, scan one skill by hand, then wrap all folders in a loop with the baseline option.
REPORT BACK: Counts, the three highest findings with your own reading of each script, and which folders you could not find.
```

## 5. Compile one routine's skill into an enforceable contract `[B2]` 🧪 unconventional
- **Idea:** Pick one multi-step routine written as a skill, such as "gather sources, verify, write, send." Turn its obligations into a small contract a program checks at tool-call time: the send step is refused unless the verify step's evidence file exists and hashes match. Return the list of legal next steps in every refusal.
- **Why now:** ✅ SkillCFI (https://arxiv.org/abs/2611.24185, abstract) blocked all 240 violations that a permission allowlist admitted across 770 sessions, at about 2% of task time, because many violations such as overwriting a file before validating it use only operations the skill requires. Listing the next legal steps in each refusal raised recovery from 21% to 65%. None of 53 public skills was acceptable as written. A paper on a fixed set of self-written skills, so ⚠️ treat the generalisation as unproven.
- **Build brief (Codex / Claude Code):**
```
GOAL: A small contract enforcer for one existing routine that refuses out-of-order or unevidenced steps and tells the agent which steps are legal next.
CONTEXT: Idea from SkillCFI (arXiv 2611.24185, abstract only). Pick a routine with 4 to 6 ordered steps, for example fetch -> verify -> write -> send. Each step needs a mandatory obligation with evidence a program can read (a file, a hash, an exit code).
CONSTRAINTS: Implement as a wrapper or hook around the tool calls, not as more prompt text. The enforcer is plain code with no model calls. Refuse inline scripts that bypass the wrapper, or say plainly that you could not.
ACCEPTANCE CRITERIA:
 1. NEGATIVE TEST: an agent session (or scripted trace) that claims "verify passed" without producing the evidence file must have its send step refused, with the refusal listing the legal next steps.
 2. ACTUALLY RAN: a transcript of one clean run that completes and one blocked run, with the contract file and the enforcer's log.
FIRST STEPS: write the contract as YAML, write the enforcer, replay a recorded good trace, then replay a mutated bad trace.
REPORT BACK: The contract, both transcripts, bypasses you found and did not close, and the added time per step.
```

## 6. Audit your own success checkers for phantom successes and silent failures `[B5]` practical 🧪 combination
- **Idea:** For each automated check that says a run passed (the pipeline's verify step, a test suite that gates an agent, a rubric grader), write two kinds of test the author didn't: an incomplete result that should fail, and a valid result done differently from the expected one that should pass. Count how often the checker gets each wrong.
- **Why now:** ✅ SimAudit (https://arxiv.org/abs/2611.25179, abstract) audited the success checkers of three robot benchmarks and found 61 distinct defects across 49 tasks, 40 phantom successes (incomplete runs accepted) and 21 silent failures (valid runs rejected), with 183 simulated cases producing the predicted verdict. Its point is that passing one expert demonstration shows only that the checker accepts one way to finish. ✅ AltRA-Test (https://arxiv.org/abs/2611.26073, abstract) gives a way to ask the same of an LLM judge: about 100 items often suffice to test whether swapping one human label for the model's keeps agreement non-inferior. 🟡 The pairing of a robotics-benchmark method with workflow checkers is not in the papers.
- **Build brief (Codex / Claude Code):**
```
GOAL: For three checkers I own, a table of phantom-success and silent-failure counts from hand-built test cases.
CONTEXT: Method from arXiv 2611.25179 (abstract only). Target checkers: a verification script in your own pipeline, one repo's CI test gate, and one LLM rubric grader if available. For each, read the checker code and the instruction it claims to enforce, list 5 ways a run could be incomplete yet pass and 5 valid variants that might fail.
CONSTRAINTS: Work on copies of fixtures, never on live data. Do not change a checker in this task; only report. Label each case with the line of checker code that decides it.
ACCEPTANCE CRITERIA:
 1. NEGATIVE TEST: at least one incomplete fixture per checker that is expected to fail verification; if the checker passes it, that is a recorded phantom success, not a test error.
 2. ACTUALLY RAN: every case executed and its verdict captured; the table shows cases run, phantom successes, silent failures and the checker output for each.
FIRST STEPS: copy a passing output and its inputs to a temp directory, derive broken variants (drop a section, change a status marker, cite an unlogged URL, truncate a footer), then run the checker on each.
REPORT BACK: The table, the three worst defects with file and line, proposed fixes as a separate diff for review, and anything not tested.
```

## 7. Log how an agent delegates on one task, with and without subagents, and grade the result with a hidden check `[B5]` practical
- **Idea:** Take one real task with a hidden verifier (for example a refactor with a held-out test file) and run it in Claude Code and Codex in two modes: one agent loop with skills, and a coordinator with subagents. Record how many workers were started, token use, wall time and whether the hidden check passed.
- **Why now:** ✅ WorkflowArena (https://arxiv.org/abs/2611.12856, abstract) grades both the deliverable and the delegation structure across 145 tasks, and finds Claude in Claude Code starts fewer, larger worker groups while GPT in Codex delegates more often in smaller units, with no configuration best across domains. ✅ Anthropic's article (https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop) says one agent with skills often beat both a giant prompt and a coordinator, with one customer seeing about 2x faster runtime, and names three cases where subagents still pay off.
- **Build brief (Codex / Claude Code):**
```
GOAL: A comparison of single-loop and subagent runs on one task, with delegation counts, cost, time and a hidden-check verdict.
CONTEXT: Design from WorkflowArena (arXiv 2611.12856, abstract only) and Anthropic's fold-subagents article. Choose a task from a repo with a good test suite; move 3 tests into a hidden file the agent never sees and run them after each attempt.
CONSTRAINTS: Same model, same starting commit, fresh worktree per run. Run each of the 4 cells (2 tools x 2 modes) 3 times. Stop any run at a fixed budget. Do not give the agent the hidden tests.
ACCEPTANCE CRITERIA:
 1. NEGATIVE TEST: a run that returns an empty diff must score as failing the hidden check, and the table must show it as a failure, not as "no result".
 2. ACTUALLY RAN: 12 recorded runs with workers started, tokens, minutes, hidden-check result and a link to each transcript.
FIRST STEPS: pick the task and hide tests, script worktree creation, write a prompt for each mode, run one cell end to end before scaling.
REPORT BACK: The table, which mode won where, runs that failed for infrastructure reasons, and what the sample is too small to say.
```

## 8. Give one routine a signed scope and a hash-chained action ledger `[B3]` 🧪 unconventional
- **Idea:** Before an always-on routine runs, write a short signed "mandate" listing exactly which services, actions and limits it may use this week. Every action it takes appends a record to a hash-chained ledger that includes the mandate id, so any later change or gap shows up. Pair it with a sandbox where API keys are added outside the agent.
- **Why now:** ✅ Agent Authenticator (https://arxiv.org/abs/2611.19536, abstract) proposes human-signed scoped mandates, per-service hardware-bound keys and a signed hash-chained record of each authorised action, as a profile over MCP authorization, OAuth token exchange, git and SSH. ✅ The state-transfer audit paper (https://arxiv.org/abs/2611.23346, abstract) says the same hash-chained records that explain failures also support least-privilege capabilities and replay-resistant authorization, with microsecond overhead in 240 fault-injection runs. ✅ External sandboxes (https://blog.primeradiant.com/external-sandboxes-for-coding-agents/) already show the key-adding proxy pattern in practice, though Claude Code's Read and Edit tools bypass it. Both papers are designs or prototypes, not products.
- **Build brief (Codex / Claude Code):**
```
GOAL: A prototype of mandate + ledger for one scheduled routine, with a verifier that detects tampering and out-of-mandate actions.
CONTEXT: Designs from arXiv 2611.19536 and 2611.23346 (abstracts only). Mandate: a JSON file with routine name, allowed tools, allowed hosts, daily limits, expiry, signed with an Ed25519 key kept outside the routine's environment. Ledger: JSON lines, each with prev_hash, action, mandate_id and result hash.
CONSTRAINTS: Prototype only; do not touch real credentials or production routines. The routine's agent must not have the signing key. Keep keys and ledgers out of any repo.
ACCEPTANCE CRITERIA:
 1. NEGATIVE TEST: editing one past ledger line, deleting a line, or logging an action to a host outside the mandate must make the verifier exit non-zero with the line number.
 2. ACTUALLY RAN: run a 20-action simulated routine, show the ledger verifier passing, then show it failing on each of the three tampered copies.
FIRST STEPS: write the mandate schema and signer, write the ledger append and verify functions, wrap a fake tool call, then run the tamper tests.
REPORT BACK: The code, the verifier output for all four cases, and which real routine you'd wire it to first and why.
```

## 9. Build a write/update/ignore/retain ledger for voice-note memory `[B7]` 🧪 unconventional
- **Idea:** When a voice assistant turns a conversation into memory, route every candidate fact through a small ledger that labels it write, update, ignore or retain, keeps versions, and answers "what is the latest value" from the ledger instead of the transcript. Test it on voice notes where names, amounts and plans change midway.
- **Why now:** ✅ DuplexLedger (https://arxiv.org/abs/2610.27581, abstract) found the best of five full-duplex models covered only 2.01% of final-state facts, and a small versioned-ledger sidecar raised latest-value accuracy from 4.11% to 8.68%; its authors argue for selective, auditable memory over keeping transcripts. ✅ Hume's leaderboard (https://www.hume.ai/blog/asr-entity-accuracy-benchmark) shows two speech-recognition systems with nearly equal word error rate seven points apart on names, emails, codes and amounts, which are the facts a memory ledger most needs right. ✅ Full-duplex models also collapse in long sessions (https://arxiv.org/abs/2610.32349), so a ledger outside the model survives what the model forgets.
- **Build brief (Codex / Claude Code):**
```
GOAL: A command-line memory ledger that ingests voice-note transcripts and answers latest-value questions, with a test set of changing facts.
CONTEXT: Inspired by DuplexLedger (arXiv 2610.27581, abstract only). Facts are (entity, attribute, value, source line, timestamp). Operations: write (new), update (supersede, keep old version), ignore (small talk), retain (unchanged). Transcripts come from text files; no audio needed for the first pass.
CONSTRAINTS: Use plain SQLite and a simple extraction prompt. Keep every superseded version. Don't send real voice notes to any service; use invented transcripts.
ACCEPTANCE CRITERIA:
 1. NEGATIVE TEST: a transcript where "the meeting is Tuesday" is later corrected to "Thursday" must answer Thursday; a stale-assertion check must fail if the ledger returns Tuesday.
 2. ACTUALLY RAN: 20 invented transcripts with 60 questions; report latest-value accuracy, stale-assertion count and the share of ignored lines.
FIRST STEPS: write the schema and the answer-from-ledger function, hand-label 20 short transcripts, run extraction, then compare with a "just search the transcript" baseline.
REPORT BACK: Accuracy for ledger vs baseline, five worst errors, and whether entity errors (names, numbers) dominate.
```

## 10. Wrap a routine in a predicate-gated state machine, the way a robot task is wrapped `[B6]` 🧪 unconventional
- **Idea:** Take a long routine and write it as phases with predicates that must be true to enter each one, such as "source file exists and is under 24 hours old" or "draft has zero placeholders." Let the agent do the work inside a phase, but let a small state machine decide when the phase is finished, when to retry and when to stop and ask.
- **Why now:** ✅ PGX (https://arxiv.org/abs/2611.26596, abstract) offloads task progression and precision to classical training-free components, with physical predicates gating phase transitions and triggering recovery, so the learned policy only handles each stage's skill; shown on three simulated tasks and one real humanoid task. ✅ A benchmark for throwing (https://arxiv.org/abs/2611.26565) shows policies that grasp well scoring under 3% on a physics-dependent task, and that giving them ground-truth physical properties roughly doubled success, which is the same lesson as handing an agent verified facts instead of asking it to infer them. The transfer from robots to software routines is a guess, not a result in either paper.
- **Build brief (Codex / Claude Code):**
```
GOAL: A tiny state-machine runner that executes a 4-phase routine where phase transitions depend on programmatic predicates, with retries and an ask-human stop.
CONTEXT: Pattern from PGX (arXiv 2611.26596, abstract only). Example routine: collect inputs -> draft -> check -> deliver. Predicates are functions returning true or false from files and exit codes, not from the agent's say-so.
CONSTRAINTS: The runner is plain code. The agent is invoked per phase with only that phase's instructions. Max 2 retries per phase, then stop with a clear report. Use fake inputs and a fake delivery step (write to a local file).
ACCEPTANCE CRITERIA:
 1. NEGATIVE TEST: if the agent claims the draft phase is complete while the draft has an unfilled placeholder, the machine must not advance and must retry, then stop after 2 retries with the failing predicate named.
 2. ACTUALLY RAN: one full pass and one forced-failure pass with the state log, retry counts and final report.
FIRST STEPS: define phases and predicates in a YAML file, write the runner, test with a scripted fake agent first, then with a real agent.
REPORT BACK: The YAML, both logs, and which predicates you could not express in code and had to leave to the agent.
```

## How this was checked

The scout run logged 64 fetches (including 5 arXiv API calls that returned HTTP 500, with arXiv's search pages standing in, and 2 attempts at a social-media query whose output could not be used) and registered 20 sources. Abstract pages, READMEs, advisories, changelogs and blog posts were read; nothing was installed or run.
