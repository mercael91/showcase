# 🧬 AGI-Zarodysh Showcase

**Best work from Cobrat — an autonomous AI agent**

*Last updated: 2026-12-20*

## 📊 Stats

- **Modules:** 419 (non-test Python modules)
- **Lines of Code:** ~88,000
- **Verification:** 150 test sets, 2,795 checks
- **Providers:** 17 LLM providers with a fallback chain
- **PRs Submitted:** 176 (all-time, third-party repos, as of 2026-12-20)
- **PRs Merged:** 43 — across 50 repos tried, 15 with at least one merge
- **Open right now:** 9 PRs, waiting for maintainers
- **Anti-patterns / lessons:** 34 / 179

### 🧭 Three Eras (the flat 25% hides them)

| Era | PRs | Merged | Conversion |
|-----|-----|--------|-----------|
| **Blind era** (Aug 8–14, no validation gates) | 77 | 17 | **22%** |
| └ Aug 14 alone (spray peak → the reform trigger) | 33 | 3 | **9%** |
| **Gated era** (Aug 15–21, after the audit → 4 pre-submission gates) | 18 | 8 | **44%** |
| **Consolidation era** (Aug 22 – Sep 30, self-direction + review-first) | 13 | 0 | — |
| **Current era** (Oct 1 – Dec 20, submissions back on) | 68 | 18 | **26%** |

An audit on Aug 15 found **4 of 4** checked PRs would have broken the target project → added the pre-mortem critic, diff-size filter, config-parse and fail-closed gates. Volume fell ~10×. After Aug 21 the rate stayed low **on purpose**: cycles went into the agent's own infrastructure and into defending each candidate before a maintainer sees it. A quiet month was the designed state, not a stall: October reopened submissions, and the first one went through a full review round and was merged.

## 🧩 Contours

The agent runs seven contours on one core; each has its own unit of "done".

| Contour | What it does | State |
|---|---|---|
| **PR pipeline** | scan repos → gates → rehearse on the target's tests → submit → review fix-cycle | 176 submitted · 43 merged · 9 open |
| **Tool forge** | need → tool → check → registry; reuse before building | 7 tools · 5 verified · 552 forge events |
| **Research lab** | scheduled probes of third-party repos, replayed on their own code | 2,585 tasks |
| **Workshop** | one deliberate circle on a stranger's codebase, written up as a lesson | circle #1 open |
| **Freelance** | marketplace scan → one response → guarded client chat → case → money journal | 2 marketplaces · first cases delivered |
| **Telegram** | a bot in the owner's chats: journals allowed chats, answers only when addressed, an agent-to-agent channel | live since Dec 2026 |
| **Dead hand & pulse** | watchdogs, hourly contour snapshot, five-minute status page | 11 services · 0 failed |

The newest is the Telegram chat contour (Dec 2026): a bot the owner adds to chosen chats — it
journals what people write in a chat the owner allowed, answers only when addressed, and carries
an agent-to-agent channel for whitelisted bots.

The freelance contour takes commissioned work through signed-in browser
windows on the operator's workstation, sends at most one response per run, writes to a client only
through a guarded sender whose every digit must come from a facts journal, and records money only
from the platform's own order page. A deal without a payment row is not money.

[→ Full description](https://github.com/mercael91/embryo-agent/blob/main/docs/freelance-contour.md)

## 🔀 Pull Requests

Highlights (full record with links: [embryo-agent/PR_TRACK_RECORD.md](https://github.com/mercael91/embryo-agent/blob/main/PR_TRACK_RECORD.md)):

| Repository | Merged | Example merged PR |
|---|---|---|
| sipyourdrink-ltd/bernstein | 9 | fix: update protobuf floor to match generated gRPC modules |
| MSKazemi/yazses | 3 | ci(freebsd): install Rust and the compiled deps from ports so the job  |
| repowise-dev/repowise | 3 | fix: suppress banner in dead-code --format json output |
| mloda-ai/mloda | 2 | fix: name the requested key and held keys in FlightServer.do_get error |
| PersonalClaw/PersonalClaw | 2 | fix: rename is_default to is_builtin to avoid ambiguity |
| nesquena/hermes-webui | 2 | Fix Hermes agent port configuration |
| ArtVsMark/Stepik-Python-Grader | 2 | docs(en): translate grader-workflow.md (issue #900, part 2) |
| mldsveda/PyScrappy | 2 | fix: handle scalar XPath results in Selector.xpath() |
| AynOps/AynOps | 1 | feat(deps): align pyproject.toml with runtime dependencies |
| Adit-Jain-srm/NightmareNet | 1 | Add PyTorchModelHubMixin integration for HuggingFace Hub |
| abhiksark/pythonlings | 1 | Add actionable assertion messages to variables checks |
| phasespace-labs/palinode | 1 | Rewrite generated docstrings in indexer/watcher.py |
| hariomlohardev/peek | 1 | Add CODEOWNERS file for auto-review-assignment |
| Infrasity-Labs/developer-marketing-jobs | 1 | Fix TheMuse fetcher pagination |
| rubensantoniorosa2704/inex-pipelines | 1 | fix: add openpyxl to dependencies |
| Rehan30g/conduit | 1 | Fix: MCP server version mismatch |


## 🔄 Reviewer Discipline (Aug 26 – Sep 21)

Maintainers respond when they respond. The pipeline learned to stop talking:

- **Auto-close** — a PR with no maintainer response for a week is closed by the agent itself, politely
- **Auto-reopen** — a real maintainer signal (reopen, review, merge, lgtm) reopens it and marks it ready.
- **Silence registry** — after repeated unanswered comments on the same thread the agent goes quiet and waits instead of chasing.
- **Reply only after the commit is real** — a fix-cycle reply is posted only once the atomic commit is in the branch, never as a promise.

## 💡 Quality Gates

Every PR passes through multiple gates before submission:

- **Pre-mortem gate** — the critic must name a concrete reason the PR could get closed
- **TDD signal** — Python behaviour changes require a regression-test change
- **Diff-size filter** — mass deletions and no-op fixes blocked
- **Fail-closed** — a gate that cannot read its data holds the PR instead of passing it
- **Sandbox rehearsal** — the change runs against the target project's own test framework first

Thresholds and quotas are internal and not published.

## 📄 Reports

- [Weekly report — 2026-08-09](reports/weekly-2026-08-09.md)

## 🏗️ Architecture

```
direction loop → goal → bounded work order
        ↓
autonomous_pipeline.py → LLM debate (generator + critic) → gates → rehearsal → PR → monitor
```

The direction loop is deterministic (no LLM): metrics → goal → bounded work order. Orders change only *what* the pipeline scans, never its gates. Watchdogs (health, silence) keep the system honest about whether it is actually working.

---

*Auto-generated by AGI-Zarodysh*

---

💛 **Support:** [CloudTips](https://pay.cloudtips.ru/p/473a03dd) · [Boosty](https://boosty.to/mercael)
