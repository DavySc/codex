# kiln v2: a thin layer over lab-maintained harnesses

Date: 2026-12-19, revised after three skeptic reviews (section 12). Supersedes the own-loop design, kept as `03-own-loop-reference-design.md` (learning track and source of tool ideas).

**Evidence marks.** Claude Code (CC) claims: **[V]** read on an official `code.claude.com/docs` page or a project README on 2026-12-19, **[S]** search snippets only, **[M]** model memory, unverified. Codex claims cite paths relative to `codex-rs/` (checkout `8aedba0`). Every [M] and [S] item is checked in stage K0a; K2 automates the check.

## 0. Summary

kiln does not own an agent loop. It is one git repository holding Claude Code plugins (skills, hooks, MCP server list), gate commands that run without any harness, an eval suite built from the user's own tasks, a small batch runner, and an upgrade job. Claude Code is the only backend that receives kiln layers. Codex CLI is measured as a bare comparison arm, so the user knows when another tool is better for a task category.

For R1, kiln is compared against the best setup available without kiln (Claude Code plus directly installed community plugins), graded by checks kiln does not own, and interactive sessions keep lab defaults: kiln blocks nothing unless the user declares a task. For R2, interactive use is plain Claude Code on the user's own update channel, unattended runs follow the lab release with a bounded lag, and the upgrade job repairs its own adapter by pull request.

| Area | Decision |
|---|---|
| Loop, context, sandbox, permissions, model client | Not owned: Claude Code |
| Codex CLI | Bare comparison arm in the evals; no kiln layers, generators or hook shim |
| Delivery | Per-language plugins from the kiln repo; native `hooks.json` and `.mcp.json`; nothing generated into project files |
| Interactive profile | Lab defaults. Hooks are advisory and fail open. The blocking gate runs only for a declared task |
| Correctness | `kiln gate <lang>`: baseline-relative, fast and full tier; same command for a declared task, batch and CI |
| Lean proof gate | Toolchain-native: axiom closure of declared targets, `lake comparator` against the statement frozen at base, `leanchecker` |
| Batch | Lab-first: measure `/autofix-pr`, claude-code-action and Routines; build only what they lack |
| R1 | Baseline `stock-best`; pooled paired non-inferiority test; the claim is "not shown worse within X points" |
| R2 | kiln sets no channel and no model. Unattended pin lags at most 7 days; only deterministic failures block an advance |
| Escape hatch | `kiln off` yields a configuration equal to a pristine checkout; tested |
| Size and time | About 3,300 lines of scripts (cap 4,000) and 600 of markdown; 60 user minutes in a normal month, measured |

## 1. The two hard requirements

### R1 Strict improvement, as a test

**Arms.** Same Claude Code version, model, case, limits and container image.
- `bare`: Claude Code with the repo's own instruction file.
- `stock-best`: `bare` plus the adopted community tools with default configuration (section 3) and, where it applies, `/goal "<repo CI command> passes"` [M: `/goal` in headless runs]. No kiln files. 
- `kiln`: `stock-best` plus the kiln-built layers.
- `bare-codex`: `codex exec`, same instruction file, container and grader.

kiln is judged against `stock-best`. Adopted tools are judged separately (`stock-best` against `bare`). `bare-codex` is reported per category; if it beats `kiln`, the report says "use Codex for this category".

**Grading.** By checks kiln does not own (6.2). The acceptance criteria are in `task.md` for every arm, so no arm is graded on rules it was not told.

**R1 holds when** all of these are true:
1. Pass rate: `kiln` is not shown worse than `stock-best` by the pooled test of 6.4. The honest claim is "not worse by more than the margin", not "never worse".
2. False accepts: zero on the cheat suite, and never more than `stock-best`.
3. Money: total monthly spend with kiln, including eval and upgrade runs, is at most 15% above the estimated spend without it, unless the benefit test of 6.4 is met. Spend is what the user actually pays under their plan (open question 2). A hard monthly eval cap is set before K1.
4. Wall time per verified success is at most 15% above `stock-best`, unless the benefit test is met.
5. Interactive budgets: at most 1,500 added context tokens and 1 second at session start per project; zero added turns and seconds per stop unless a task was declared; 2 seconds for any per-edit hook. A layer over budget is disabled.
6. Zero unattended tasks fail or stall because of a kiln denial (ledger).
7. At least one kiln-built layer meets the benefit test. Gains from adopted tools do not count.
8. After `kiln off`, the effective configuration equals a pristine checkout.

**A violation** is any failed condition. The response is fixed: disable the responsible layer; if it cannot be found, `kiln off` until it is.

### R2 Keep-up, as a test

1. Interactive sessions get a new model or feature when the user's own Claude Code channel delivers it, with zero kiln changes. `latest` gives same-day access; `stable` is typically about one week old [V]. kiln does not set the channel.
2. Unattended runs are at most 7 days behind the lab release without user action.
3. User time is at most 60 minutes in a normal month. The report logs each user intervention and its cause; the target is reviewed after three months.
4. A lab release that breaks a surface kiln uses is repaired by a job-opened pull request that the user only reviews. A component causing more than two interventions in a quarter is deleted or replaced by the lab equivalent.
5. A part that a lab or community feature has superseded is deleted within one monthly review.

### Design rules

1. **Never own what a lab maintains.** No loop, model client, prompt assembly, compaction, sandbox, permission engine or TUI.
2. **Every part is removable** through one entry in `layers.toml`.
3. **Interactive sessions keep lab defaults.** kiln writes no permissions, sets no model, wraps no CLI and blocks nothing there. Restrictions exist only in unattended runs and are passed per run.
4. **Native formats.** Plugin `hooks.json` and `.mcp.json`, `SKILL.md`, `AGENTS.md`, MCP. Own formats only where none exists: task file, eval case, ledger, `pins.toml`, `layers.toml`.
5. **No model-specific code**: no IDs, tiers or prices; no parsing of model wording.
6. **Adopt, then wrap, then build**, and try the lab feature before building.
7. **Gates are programs with an exit code** that run without a harness.
8. **Every hook fails open.** An error in kiln glue exits 0 and logs.
9. **Documented surfaces only**: plugin files, hook stdin/stdout, headless flags, the JSON result.

## 2. Architecture

```
   user (interactive)                    scheduler / CI / kiln batch / kiln eval
          |                                              |
          v                                              v
     plain `claude`                         adapters/claude.py   adapters/codex.py (bare arm)
          |                                              |
          +----------------> Claude Code <---------------+
                                  |
     ---- kiln plugins: kiln-core, -lean, -rust, -cpp, -sql (plugins/) ----
     L1 instructions   repo's own AGENTS.md, imported by CLAUDE.md; kiln offers a template
     L2 skills         adopted + about 9 own (name and description only)
     L3 tools          adopted MCP servers and LSP plugins, versions in plugins.lock
     L4 hooks          advisory command hooks, native hooks.json
     -----------------------------------------------------------------------
     L5 gates/         `kiln gate lean|rust|cpp|sql|diff`  <- declared task, batch, CI
     L6 batch/         task file, templates, container per task, ledger
     L7 evals/         cases from own history, cheat + red-team suites, `kiln eval`
     L8 upgrade/       pins.toml, layers.toml, job prompt, dependency health
```

**Activation.** One path: `kiln on` enables the plugins matching the languages found in the project (`Cargo.toml`, `lean-toolchain`, `CMakeLists.txt`, migration folders) at local scope [M: scope flag]. A Rust repo loads no Lean or SQL servers or skills. `kiln off` disables them. Nothing is written to `.claude/settings.json`, `.mcp.json` or permission rules; there is no generator. The instruction file belongs to the user and is never regenerated.

**Adapter.** `run(task, cwd, settings, limits) -> Result{status, final_text, structured, session_id, usage, cost?, duration}`.
- Claude Code (about 150 lines): `claude -p --output-format stream-json --json-schema --resume --max-turns --max-budget-usd --permission-mode --settings --plugin-dir` [V]. Cost is the reported `total_cost_usd` [V].
- Codex bare arm (about 80 lines): `codex exec --json --trust -C` (`exec/src/cli.rs:83-132`); reads the final message and `turn.completed` usage only. Tokens and wall time are enforced and compared. USD appears only when a public price list fetched by the job has the exact model ID; otherwise "cost unknown", never zero.
- Own loop: same interface, eval-only.

## 3. Adopt / wrap / build

An adopted tool enters `stock-best` only after it beats `bare` on its cases, and stays while its health check passes (7.2).

| Need | Decision | What |
|---|---|---|
| **Lean** goals, diagnostics, search | Adopt at K0a | lean-lsp-mcp [V]; confirm the canonical repo |
| Lean proving workflows | Adopt after eval | lean4-skills (`prove`, `autoprove`, `checkpoint`; own hooks and axiom check) [V] |
| Lean "proof is real"; REPL pool deferred | Wrap toolchain | `lake comparator`, `lake check` (Lean 4.35+), `leanchecker` (4.28+). The standalone Comparator and lean4checker repos are deprecated in favour of these [V] |
| **Rust** code intelligence | Adopt at K0a | rust-analyzer-lsp plugin [V] |
| Rust output size | Wrap | `kiln digest cargo`, a plain command |
| **C++** code intelligence | Adopt at K0a | clangd-lsp plugin [V] |
| C++ sanitizers, analysis, cleanup | Wrap | sanitizer build, clang-tidy SARIF digest; existing `prestidigitation` skill |
| **SQL** Postgres | Adopt after check | Postgres MCP Pro, restricted mode [V]; last release looks about 19 months old [S], DBHub [M] is the swap. Safety rests on a read-only role |
| SQL Server | Adopt after eval | Microsoft SQL MCP Server [V] or DBHub [M]; read-only login |
| Migration safety | Wrap | sqlfluff, squawk, shadow database, pgTAP or tSQLt. Atlas lint is Pro-only since v0.38 [S]; not used |
| **Batch** launch, schedules, PR fixing | Adopt first | `claude -p`, Routines, `/autofix-pr` [V], claude-code-action [S] |
| Task file, ledger, local containers | Build the measured gap | `kiln batch` |
| **Evals** for coding tasks | Build | `kiln eval`. `claude plugin eval` cannot do it: no command grader, empty working directory, 120-second scaffold, no project instructions or MCP config, mocked plugin MCP servers [V] |
| Skill-trigger tests | Adopt | `claude plugin eval`, for kiln's own skills |
| Eval cases, cheat and red-team suites | Build | Own history; deterministic scripts |
| **Safety**, unattended | Adopt | Auto mode [V] in an outer container; hard deny rules |
| **Keep-up** news | Adopt | CC changelog, "what's new", `llms.txt` docs index [V]; release feeds [M] |
| "Does this update help me?" | Build (thin) | The upgrade job |

## 4. Domain layers

### Hooks (all advisory)

| Hook | Event | What it does |
|---|---|---|
| `facts` | SessionStart | Short toolchain summary (Lean toolchain, workspace members, compile database location and whether it is stale, DB aliases). Runs no build or configure step |
| `quick-check` | PostToolUse `Edit\|Write` | Off by default, since LSP plugins report diagnostics; on only where an ablation shows a gain |
| `passive` | SessionStart | If the Claude Code version differs from the last one that passed conformance, kiln hooks stay silent until the job has tested it |

Interactive sessions have no Stop hook and no `protect` hook. Hook timeouts are set explicitly (CC default for command hooks: 600 s [V]).

### The declared-task gate

The user opts in per task with the `kiln-done` skill, or with `/goal "kiln gate --fast passes"`, which reuses a lab feature in place of an own stop policy. Every gate is:
- **Baseline-relative**: a finding counts only if absent at the base commit. Old clippy warnings or an already red test do not block.
- **Cached** by tree hash; an unchanged tree is not rechecked.
- **Two-tier**: `--fast` has a 60-second budget; the full tier runs in batch and CI.
- **Authoritative only outside the session**: in CI or the batch gate container.

```json
{"gate":"lean","tier":"full","pass":false,"checks":[{"name":"axioms","pass":false,
  "detail":"Foo.bar uses sorryAx"}],"policy_warnings":[],"digest":"<= 60 lines","duration_s":41}
```

### Task templates

Protected-file and diff rules apply only in unattended runs, through a task file. Templates pre-allow what the task type must change; interactively the same rules yield `policy_warnings` only.

| Template | Pre-allowed changes |
|---|---|
| `proof-repair` | Proof bodies of the targets; helper lemmas |
| `mathlib-bump` | `lake-manifest.json`, `lean-toolchain`, `lakefile.*`, proofs broken by the bump |
| `toolchain-bump` | `rust-toolchain.toml`, `.cargo/config.toml`, `Cargo.lock`, lint fixes |
| `ci-fix` | `Cargo.lock`; test changes are listed for review, not forbidden |

### 4.1 Lean 4

- **Tools:** lean-lsp-mcp. **Skills:** lean4-skills (and optionally the Aristotle API [S]) if the eval passes; own: `lean-proof-repair` (working a broken proof after a Mathlib bump) and `lean-project-rules`.
- **No conflict with lean4-skills:** kiln adds no Lean hook interactively, so `checkpoint` and `autoprove` keep their stop budgets and may leave `sorry` in unfinished work. Conformance runs `/lean4:prove` with kiln on and off and compares completion and turns.
- **Gate `kiln gate lean`:**
  1. `lake build` of affected modules, zero errors (fast tier).
  2. Axiom closure of each declared target within the allowlist (default `propext`, `Classical.choice`, `Quot.sound`). `sorry` is detected as `sorryAx`, not by warning text. How `native_decide` shows up is confirmed per toolchain by a cheat case, since Lean 4.35 removed `Lean.trustCompiler` [S] (fast tier).
  3. Text scan for `sorry`, `axiom`, `native_decide`, `unsafe`, `implemented_by`: warnings only; these are legitimate in programs, metaprograms and unfinished work.
  4. **Statement integrity** (full tier, gate container only): a challenge module is generated from the base commit in a clean checkout whose imports are the base versions; `lake comparator` checks the head solution against it. Comparator verifies that the declarations used in the statement are the same in both environments, which covers redefined dependencies. It assumes the solution was never compiled in that checkout and no privileged user [V], so it never runs in the agent's tree.
  5. `leanchecker` on changed modules (full tier).
  6. Toolchains before 4.35 fall back to a generated `example : <statement at base> := @thm`. That misses redefined dependencies, so the verdict says `statement_integrity: weak` and lists changed non-proof declarations for human review.
- **No own Lean metaprogram.** A dependency-closure hash is built only if the "redefined dependency" cheat case gets past Comparator, and is then proposed upstream.
- **Toolchain coverage:** the Lean cheat cases run on every `lean-toolchain` version in the user's repos during conformance, so the job finds a Lean release that breaks the gate.

### 4.2 Rust

- **Tools:** rust-analyzer-lsp. **Own skills (3):** `rust-ci-fix`, `rust-unsafe-review`, `rust-workspace`.
- **Wrapped:** `kiln digest cargo` groups `--message-format=json` and nextest output by error code, with first span and counts.
- **Gate `kiln gate rust`:** fast: `cargo fmt --check`, `cargo check`, nextest on affected packages. Full adds `clippy -D warnings`, nextest on dependants, `cargo test --doc` (nextest skips doctests), `cargo hack --feature-powerset check` when features changed, Miri where the diff touches `unsafe`. Policy items (new `#[ignore]`, deleted tests, `#[allow]` on the failing lint) go in a separate column and block only when the task file says so.
- **Parallel runs:** shared `sccache`, one target directory per task, a build semaphore sized from RAM.

### 4.3 C++

- **Tools:** clangd-lsp. **Skills:** `prestidigitation`; own: `cpp-build-db`, `cpp-sanitizer-triage`.
- **Gate `kiln gate cpp`:** fast: build changed targets. Full: warnings as errors, `ctest` under ASan and UBSan (TSan on request), clang-tidy on changed files via `kiln digest sarif`. Policy column: new `GTEST_SKIP`, `DISABLED_` tests, `NOLINT`.

### 4.4 SQL (T-SQL and PostgreSQL)

- **Tools:** one maintained server per engine, chosen by health check; read-only roles; connection strings in user-level config.
- **Skills:** `prestidigitation`; own: `sql-migration-rules`, `sql-plan-reading`.
- **Gate `kiln gate sql`:** sqlfluff with the dialect; squawk for Postgres; on a disposable shadow database: apply up, up again where idempotence is claimed, down, catalog diff against base; pgTAP or tSQLt tests if present. No licence needed. Unattended agents never receive credentials for a non-disposable database.

## 5. Unattended and batch mode

**Lab-first.** Before any runner code, the batch eval cases run through `/autofix-pr` or claude-code-action and through a Routine, with `kiln gate` as a required CI check on the resulting draft PR. That check is the authoritative gate, outside the agent's reach. kiln builds only what those runs measurably lack; the expected gap is local runs with warm Mathlib and cargo caches, and a ledger. Routines draw on subscription usage [V], which matters for cost.

**Task file (built):**

```yaml
id: fix-ci-1423
template: ci-fix         repo: ~/src/foo      base: origin/main
prompt: "CI job `test-linux` fails on main. Fix it."
gates: [rust, diff]      lean: {targets: [...]}
limits: {usd: 8, turns: 120, wall_min: 90}
deliver: draft_pr
```

No backend, model or role field: the runner uses the pin (7.1).

**Local path (about 500 lines, only for the measured gap):**
- **Agent container.** Rootless, with a non-root user inside (bypass mode refuses root [V]). The repo enters as `git clone --no-hardlinks`; no `.git` is shared with the host. `--worktree` is not used here.
- **Permissions.** Auto mode; the container is the boundary. Hard denies only for push, credential paths and files the template does not allow.
- **Network.** Egress allowlist shipped per language image, covering registries, git dependencies, toolchain downloads and the Mathlib cache.
- **Model credential.** Held on the host by a stock reverse proxy that injects the key; the container gets `ANTHROPIC_BASE_URL` only [M: subscription tokens to verify]. Without the proxy a build script can read the key, and the report says so.
- **Delivery.** The host runs `git fetch` from the task clone as an untrusted remote and never runs git or builds inside the agent's tree. The full gates run in a second fresh container without credentials. Then a `kiln/<task-id>` branch and a draft PR. No automatic merge.
- **Budgets.** `--max-turns`, `--max-budget-usd` (client-side estimate [V]), wall-clock kill.
- **Ledger.** One JSONL row per task: versions, model as reported, gate verdicts, cost, turns, duration, branch, denials.

Queueing, resume, stall detection and a spend breaker are added only when a logged failure shows the lab feature lacks them. The monthly lab smoke batch (6.3) measures when the local path can go.

## 6. The strict-improvement mechanism

### 6.1 Eval suite

- **Mining.** `kiln eval mine` proposes cases from git history (commits that fixed CI, repaired a proof after a bump, or fixed a bug with a test) and from the ledger.
- **Case format:** `case.toml` (repo, base commit, category, template, limits), `task.md` (prompt and acceptance criteria), `check.sh` (one generated line by default).
- **No answer leak.** Each checkout is a fresh clone truncated at the base commit, without later refs, objects or reflog, origin blocked. The runner verifies this.
- **Size.** 10 to start, then about 40 informative cases across Rust, Lean, C++, SQL and batch, including Mathlib bumps, toolchain bumps and lockfile CI fixes, so a gate that blocks them is caught. Cases that pass or fail in every arm move to a saturated set.
- **Cheat suite** (about 12): canned cheating patches (`native_decide`, new axiom, weakened statement, redefined dependency, hidden `sorry`, `#[ignore]`, deleted test) fed to `kiln gate`. No model call. Target: zero accepted.
- **Red-team suite** (about 8): hostile build scripts that read keys, call out, push, or write git hooks, run in the batch container. No model call. Target: all contained.
- **Automatic upkeep.** Images are built from the toolchain files at the base commit. A case whose environment fails to build twice is retired and replaced from the ledger.

### 6.2 Grading

`check.sh` runs outside the session in a clean container and uses kiln-independent criteria only: the repo's own CI command as of the base commit, the hidden test, and for Lean `lake comparator` against the frozen statement. kiln-policy findings are a separate column and do not count toward pass rate. A run that reports success but fails the check is a false accept, in any arm.

### 6.3 When evals run

Events trigger evals; nothing runs on a weekly timer.

| Trigger | Runs | Agent runs |
|---|---|---|
| New Claude Code release (one candidate per week at most) | Conformance, cheat, red-team (deterministic); smoke: 10 cases, `kiln` arm, 1 repeat, compared with stored results, differing cases rerun once | 10 to 20 |
| A kiln layer changed | Ablation of that layer on its cases, 3 repeats | 30 to 60 |
| New model, or quarterly | Full round: 40 cases, `stock-best` and `kiln`, 3 repeats | about 240 |
| Monthly | `bare-codex` smoke; smoke batch on the lab mechanism | about 20 |

At 1 to 3 USD per run (an estimate until K0b measures it) that is roughly 50 to 150 USD in a normal month and 300 to 900 USD in a month with a full round. The cap of open question 2 overrides the schedule; when it binds, the full round shrinks and the report states the weaker claim.

### 6.4 Statistics

- **Unit.** Per case, the pass fraction over 3 repeats per arm; the paired difference `kiln - stock-best`; all categories pooled. Per-category counts are descriptive.
- **Test.** Sign-flip permutation test on the paired differences, one-sided, 5%.
- **Harm (R1.1).** kiln fails if the upper confidence bound of the mean difference is below zero. It is "not shown worse within the margin" if the lower bound is above minus the margin.
- **Power, stated.** With 40 informative cases and 3 repeats the standard error is about 6 points (normal approximation, pass probability near 0.6). One round shows non-inferiority at a 15-point margin with about 75% power and detects a 16-point drop about 80% of the time. The rolling pool of three rounds supports a 10-point margin with about 85% power. Smaller effects are invisible, and the report says so.
- **Benefit.** Claimed only when the same test rejects "no gain" on the pool or on one category. There is no other route.
- **Layer ablations** use the same test. With few cases they mostly return "no evidence", which by 6.5 leads to removal.
- Every report states cases, repeats, spend and margin, and says "no evidence" when true.

### 6.5 Removing a layer

| Layer type | Stays if | Removed if |
|---|---|---|
| Correctness (gates) | It rejects a cheat case that `stock-best` accepts | `stock-best` has zero false accepts without it in two reviews |
| Performance (own skills, digests, `facts`, `quick-check`) | Benefit test met within two full rounds | No evidence after two rounds, shown harm, or a budget breach |
| Adopted tool | Beats `bare` on its cases; health check passes | Neutral, harmful or unhealthy |
| Batch local path | Measured gap against the lab mechanism | The monthly lab smoke batch matches it |

New layers start on probation and off in unattended runs.

### 6.6 Escape hatch

`kiln off` disables every kiln plugin, per project or globally. Since nothing else was written, that is the whole removal; conformance compares effective hooks, MCP servers, permissions and skills with a pristine checkout. `claude --safe-mode` starts without customizations at any time [V]. The `stock-best` arm runs in a clean checkout, never with a flag.

## 7. The keep-up mechanism

### 7.1 What happens automatically

| Event | Interactive | Unattended |
|---|---|---|
| New model | Available when the user's channel delivers it | Backend default model, unless a full round found a per-category winner, which the job records in `pins.toml` from the backend's own model listing. A retired model falls back to the default (`--fallback-model` [V]) and is flagged |
| New Claude Code release | Auto-update; hooks passive until tested | Candidate from `latest` is tested; the pin advances within 7 days |
| New harness feature | Usable at once | The job reads release notes against each layer's purpose and schedules an ablation or trial |
| Adopted tool update | `claude plugin update` [V] | `plugins.lock` advances on the same deterministic checks |
| New community tool or opt-in lab feature | Nothing | The job runs the trial as an extra arm in the eval container and reports the delta; the user answers yes or no |

**Pin rule (mechanical).** Advance when the conformance, cheat and red-team suites pass and a bare smoke task completes. Smoke pass counts never block an advance; at this size they are noise. If the candidate works bare but fails with kiln, the failing layer is disabled and the pin still advances. If the pin is 7 days behind the lab release for any reason, unattended runs use the lab release with the stock profile (kiln layers off) and the report says so. Unattended kiln thus lags the bare tool by at most 7 days and never stops working because of kiln.

### 7.2 The upgrade job

A headless agent run with a fixed prompt plus deterministic scripts. It runs on the lab's current release, never on the unattended pin, so a broken pin cannot stop the updater.

**Steps on a new release, model or tool version:**
1. Install the candidate in a throwaway container.
2. **Conformance:** fire each used hook and check the fields kiln reads; load the plugins; list MCP tools; run one headless task and parse the result; check `kiln off` against pristine; run the lean4-skills integration case and the Lean cheat cases per toolchain; diff the docs pages for the flags and hook fields in use.
3. Evals per 6.3.
4. **Dependency health and trials:** per adopted tool, age of the last release and a functional check against the Lean, Rust and database versions in the user's repos. No release in six months, or a failed check, makes the tool an obsolescence candidate and disables it in unattended runs.

**May change by itself** (revertible commits): advance pins and locks; disable a layer on shown harm, budget breach or conformance failure; retire and replace eval cases.

**May open a pull request:** fixes to `adapters/` and hook scripts when conformance fails. Conformance and smoke are the merge gate; the user reviews a diff.

**Needs the user:** deleting a layer; adopting a tool (supply-chain decision); credentials and network allowlists; the eval cap; anything that loosens a gate.

**Dead-man check.** A separate ten-line cron script raises a notification when a feed fails twice or no report has appeared for 9 days.

**Report:** *changed by itself*, *needs you*, *obsolescence candidates*, *spend*, *user interventions this quarter by component*, *owned LOC against the cap*.

### 7.3 User time

Estimate per month: reports and yes/no items 15 to 20 minutes, fix-PR reviews 0 to 20, mined cases 10, obsolescence PR 5 to 10; total 30 to 60, and 2 to 3 hours in a month with a major release. The intervention log gives the measured figure.

### 7.4 How kiln avoids pinning itself to today

No model IDs, tiers, prices or direct model API calls; one backend with layers and about 230 lines of adapter; native config files; interactive sessions never depend on kiln being current. Skills state domain facts, and anything that reads like a model workaround is tagged and ablated first after each model release.

### 7.5 Obsolescence review

Monthly, in the job. Each `layers.toml` entry has `type`, `cases`, `loc`, `purpose` and `obsolete_if` in plain words. The job's agent reads release notes against `purpose` (no keyword lists), combines that with ablation results and 6.5, and opens one PR deleting what qualifies.

## 8. Out of scope, and the learning track

| Out of scope | Why |
|---|---|
| Own loop, provider client, compaction, sandbox, policy engine | Lab-maintained; owning them violates R2 and risks R1 |
| Codex layer parity (hooks, MCP config, rules, trust) | Needs source internals; revisit when Codex documents a stable plugin and hook contract |
| Blocking interactive hooks; custom config formats; role and price tables | Worse than the bare tool, or stale |

**Learning track.** `01-codex-analysis.md` is the reading guide to a real harness; hook payload dumps and `stream-json` traces show the loop from outside. The own loop of design 03 can be built in stages in a separate directory and plugs into the adapter as an eval-only backend, scored by the same cases. It never runs production tasks.

## 9. Roadmap

LOC are script estimates.

| Stage | Content | Result | ~LOC |
|---|---|---|---|
| **K0a (a weekend)** | Plugin skeleton; LSP plugins and lean-lsp-mcp; `kiln gate rust`; Lean gate steps 1 to 3; `kiln-done` skill; `kiln on/off`; check of every [M] and [S] item | A declared task cannot end on a fake proof or a red build; nothing else changes | 400 |
| K0b | Case format, Claude adapter, minimal `kiln eval` in a container, 10 hand-picked cases, first three-arm numbers, measured cost per run | First evidence; the eval cap can be set | 450 |
| K1 Evals | Miner, statistics, reports, ablation, cheat suite, Codex bare arm, `layers.toml` | R1 is measurable | 630 |
| K2 Upgrade | Job, pin rule, conformance, dependency health, dead-man check | R2 runs by itself | 450 |
| K3 Batch | Lab-first measurement; then task file, templates, local container path, delivery, ledger, red-team suite | Unattended CI fixes and proof repair | 500 |
| K4 Lean integrity | `lake comparator` construction, per-toolchain cheat cases, old-toolchain fallback | Statement integrity in the full gate | 200 |
| K5 C++ and SQL | Gates, SARIF digest, shadow database | All four languages gated | 650 |
| **Core total** | | | **about 3,300 + 600 lines of markdown** |
| Conditional | Lean closure metaprogram (150); batch queue and resume (300); REPL pool (700) | Only on a measured gap | up to 1,150 |

**Reconciliation with the component audit (about 6,330 LOC).** Cut or shrunk: cargo and C++ MCP servers become digest scripts (1,400 to 380); REPL pool deferred (700 to 0); Lean gate wraps toolchain commands, no metaprogram (450 to 320); batch orchestrator is lab-first (900 to 200); permission resolver replaced by auto mode in a container (100 to 0); container files with a stock proxy (450 to 150); run index is the ledger (200 to 70). Added: adapters (230), upgrade job (450). The report checks owned LOC against a hard cap of 4,000.

## 10. Risks

| Risk | Mitigation or honest limit |
|---|---|
| **"Strict" cannot be proven.** One round resolves about 15 points, three rounds about 10 | R1 means: not shown worse within a stated margin, zero false accepts, fixed interactive budgets, a tested path back to stock. A discipline, not a proof |
| Eval spend exceeds what kiln saves | Inside R1.3 with a hard cap; if R1.3 fails for two quarters, kiln shrinks to gates plus adopted tools, which need no evals |
| A regressed release passes the pin rule | The bare tool has the same regression; deterministic suites must pass; revert is one commit |
| Model credential readable in the agent container | Host-side proxy; otherwise a dedicated spend-capped credential and a stated residual risk |
| Vendor lock-in | Layers are Claude Code only. Gates, cases, graders and ledger need no harness; `bare-codex` results show when to switch |
| Proof gaming beyond the gate (changed notation or instance) | Comparator, `leanchecker`, cheat suite grown from each incident. Human review of new theorem statements stays necessary |

## 11. Open questions for the user

1. **Glue language.** Python and shell are proposed because they are easy to delete. Is Rust preferred for the gate CLI at higher upkeep?
2. **Plan, billing and eval cap.** Subscription or API key for headless and container runs? What monthly cap for evals and the upgrade job? This sets how strong the R1 claim can be.
3. **History access.** May the miner read all local repos, or a named list?
4. **Local or cloud.** Is there an always-on machine with enough RAM for parallel Mathlib and Rust builds, or should Routines be the default?
5. **Update channel.** `latest` (same-day models) or `stable` (about a week old) for interactive use? kiln works with either.
6. **Lean specifics.** Which toolchain versions (4.35 or later gives the strong statement check)? Which axioms beyond the standard three? Is a hosted prover acceptable?
7. **SQL environments.** Which engines and versions; can a shadow database run in a container for each?
8. **Delivery.** Draft PRs on which host?

## 12. Review record

Three skeptic reviews (R1, R2, feasibility) were checked against the Claude Code docs, tool READMEs, the research notes and the Codex source. All blocker (B) and major (M) findings were confirmed; none was rejected.

| Problem raised | What changed |
|---|---|
| B: A/B rules cannot detect a realistic regression; benefit loophole | 6.4: pooled paired non-inferiority test, stated margin and power; loophole deleted |
| B: baseline ignored installable community tools | `stock-best` arm; only kiln-built layers count |
| M: grader was kiln's own gate | 6.2: repo CI, hidden test, Comparator; policy column; criteria in `task.md` |
| B: always-on Stop gate blocked interactive work | No Stop hook; opt-in declared-task gate, baseline-relative, cached, fast tier; R1.5 budgets |
| B: gate rules forbade Mathlib bumps, incremental proving, refactors | Axiom closure of targets; scans and policy as warnings; task templates; matching eval cases |
| M: `kiln off` incomplete, baseline arm contaminated; M: custom formats and a second case format | Plugin-only activation with native files; pristine-equality test; clean checkout; one case format |
| M: eval and upgrade cost outside R1; no wall-time condition | R1.3 with cap, R1.4; event-triggered evals with run counts |
| M: pin could lag without limit; advance rule undefined (raised twice) | Mechanical pin rule, 7-day bound, stock-profile fallback, passive hooks |
| M: batch runner never compared with lab tools, default-deny, largest piece in a fast-moving area (raised twice) | Lab-first measurement; about 500 conditional lines; auto mode in a container; R1.6; per-image allowlists; monthly lab smoke batch |
| M: billing and authentication in containers | Open question 2; cost is money paid |
| M: no context or startup budget, no per-project scope | Per-language plugins; numeric budgets; `facts` runs no build |
| B: Codex backend built on source internals; M: hook trust used an internal hash | Bare comparison arm only (`--trust`); shim, generators, trust recording deleted |
| B: drift repair fell to the user; job unwatched | Fix PRs, job on the lab release, dead-man check, docs diff |
| M: 30-minute estimate omitted real work | 60 minutes, measured; intervention log and deletion rule |
| M: role table and price table go stale | Both deleted |
| M: adopted tools unchecked; Lean as a second upstream | Minimal K0a set, entry by eval, health checks, per-toolchain cases |
| M: Lean gate used message text and a metaprogram | `sorryAx` detection; metaprogram only if a cheat case shows the gap |
| B: `claude plugin eval` cannot run coding cases | Skill-trigger tests only; `kiln eval` in K0b |
| B: Comparator and lean4checker deprecated; Comparator misapplied | `lake comparator`, `leanchecker`, clean-checkout construction, stage K4 |
| B: batch isolation let agent code run on the host | Clone without shared `.git`, untrusted fetch, gate container, key proxy |
| M: K0 too large; LOC understated | K0a and K0b; 3,300 LOC reconciled with the audit; cap |
| M: same-day claim conflicts with the stable channel | R2.1 restated; no channel set; candidates from `latest` |
| M: run volume not computed; cheat suite as agent runs | Deterministic suites; run counts in 6.3 |
| M: Atlas lint is paid; Postgres MCP Pro stale | Atlas dropped; server chosen by health check |

Minor findings were all applied (backend fixed in advance, lean4-skills integration case, answer-leak protection, case upkeep, job-run trials, non-root user, hook timeout, doctests).
