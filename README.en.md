<p align="center">
  <img src=".github/readme/hero.svg" alt="DeepSeek Mini-Router for Codex — Pro stays minimal. Flash decides and verifies." width="100%">
</p>

<h1 align="center">DeepSeek Mini-Router <sub>for Codex</sub></h1>

<p align="center">
  <strong>Pro keeps the official Minimal one-sentence anchor. Flash runs a task-aware decide &amp; verify contract.</strong><br>
  <strong>TL;DR</strong> — Give DeepSeek the right working contract in Codex: official Minimal, one sentence for Pro; decide &amp; verify for Flash — hook-first, skill fallback, fully audited.
</p>

<p align="center">
  <strong>English</strong> | <a href="README.md">中文（默认）</a>
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/github/license/hccccc01333/codex-deepseek-mini-router?style=flat-square&amp;label=license&amp;color=22D3EE"></a>
  <img alt="Language: JavaScript" src="https://img.shields.io/badge/language-JavaScript-F7DF1E?style=flat-square&amp;logo=javascript&amp;logoColor=black">
  <a href="plugins/deepseek-minimal-anchor/package.json"><img alt="Tests: 17 passing" src="https://img.shields.io/badge/tests-17%20passing-2EA043?style=flat-square&amp;logo=nodedotjs&amp;logoColor=white"></a>
  <a href="https://github.com/hccccc01333/codex-deepseek-mini-router"><img alt="GitHub stars" src="https://img.shields.io/github/stars/hccccc01333/codex-deepseek-mini-router?style=social"></a>
  <a href="https://github.com/hccccc01333/codex-deepseek-mini-router/forks"><img alt="GitHub forks" src="https://img.shields.io/github/forks/hccccc01333/codex-deepseek-mini-router?style=social"></a>
  <a href="https://github.com/hccccc01333/codex-deepseek-mini-router/issues"><img alt="Issues: welcome" src="https://img.shields.io/badge/issues-welcome-4D6BFE?style=flat-square&amp;logo=github&amp;logoColor=white"></a>
  <a href="https://github.com/hccccc01333/codex-deepseek-mini-router/pulls"><img alt="PRs: welcome" src="https://img.shields.io/badge/PRs-welcome-22D3EE?style=flat-square&amp;logo=github&amp;logoColor=0B1220"></a>
</p>

<p align="center">
  <a href="#why">Why</a> ·
  <a href="#install">Quick start</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#evidence">Evidence</a> ·
  <a href="#naming">v4 naming</a> ·
  <a href="#development">Development</a> ·
  <a href="#star-history">Star history</a> ·
  <a href="#contributing">Contributing</a>
</p>

<a id="why" name="why"></a>

## 💡 Why Mini-Router

A Codex plugin that fixes weak default reasoning for **DeepSeek models** (`deepseek-v4-pro` / `deepseek-v4-flash`). Pro sessions receive only the official Minimal one-sentence system prompt; Flash sessions get a task-aware decide-and-verify router persona. Delivery is via hooks on desktop and CLI, with the bundled skill as a self-checking fallback.

**Who this is for**: anyone running DeepSeek inside Codex (desktop or CLI, official Responses API) who wants Pro to stay on the Minimal one-sentence anchor (the community-measured high-score condition) and Flash to decide-and-verify instead of rambling.

Measured on a 6-task BigCodeBench subset (`deepseek-v4-flash`):
**baseline 8/12 -> router v0 10/12 -> router v4 "decide & verify" 16/18**.
Full methodology, per-task matrix, and honest limits: [docs/evidence.md](docs/evidence.md). Reproducible harness: [bench/README.md](bench/README.md).

### Highlights

| | Capability | What it does |
| :---: | --- | --- |
| 🎯 | **Pro Minimal anchor** | Injects the official Minimal one-sentence prompt and nothing more |
| ⚡ | **Flash decide & verify** | Classifies the task in one step, closes every reasoning block with a decision or information need, runs a concrete check, retries once on failure |
| 🔒 | **Session lock** | Mode never flips mid-session; context compaction re-anchors the same contract |
| 🛡️ | **Dual-channel delivery** | Hooks are the main channel on desktop + CLI; the bundled skill is the fallback and reports the active channel |
| 🧾 | **Audit trail** | Every injection is written to `~/.codex/deepseek-minimal-anchor-reports/hook-log.jsonl` |

<a id="install" name="install"></a>

## 🚀 Quick start

```sh
git clone https://github.com/hccccc01333/codex-deepseek-mini-router
cd codex-deepseek-mini-router
codex plugin marketplace add .
codex plugin add deepseek-minimal-anchor@codex-deepseek-mini-router
```

Then:

1. Trust the hooks once (app plugin settings, or `/hooks` in the CLI). Trust is hash-keyed: after a plugin update, re-trust and start a new thread.
2. Open a new thread with a DeepSeek model — the contract applies automatically.
3. Ask *"Is the mini-router active?"* any time; the assistant answers from the audit log (`~/.codex/deepseek-minimal-anchor-reports/hook-log.jsonl`).

Environment:

| Variable | Values | Effect |
| --- | --- | --- |
| `DEEPSEEK_MINIMAL_ANCHOR` | `always`, `never` | Force / disable |
| `DEEPSEEK_MINIMAL_ANCHOR_MODE` | `auto`, `spec`, `react`, `flash` | Manual routing |

<a id="how-it-works" name="how-it-works"></a>

## 🧭 How it works

| Mode | Trigger | Contract |
| --- | --- | --- |
| pro | `deepseek-v4-pro` (auto) | **Minimal anchor**: inject exactly the official Minimal sentence `You are a helpful software engineer assistant.` and nothing else |
| flash | `deepseek-v4-flash` (auto) | **decide & verify**: decide task type in one step, end every reasoning block with a decision or an information need, run a concrete check after writing, retry once on failure |
| spec / react | env-forced only (experimental) | legacy classification personas kept for A/B control |

The mode is locked per session and never flipped mid-session. Flash gets per-turn guidance that adapts to task complexity (decision-closure deep anchor for complex tasks); Pro stays on the one-sentence anchor with no further injections.
Delivery is dual-channel: hooks are the main channel (desktop + CLI) and inject the contract as developer context; the bundled skill is the fallback and tells you which channel is active. After context compaction the contract is re-anchored automatically so the persona does not degrade mid-session. Every injection is written to the audit log.

<a id="architecture" name="architecture"></a>

## 🗺️ Architecture

<p align="center">
  <img src=".github/readme/architecture.svg" alt="Routing architecture: Pro automatically gets the official Minimal one-sentence anchor; Flash automatically gets decide and verify; spec and react are env-forced experimental controls; hooks are the main channel, the skill is the fallback, and every injection is logged." width="100%">
</p>

`pro` and `flash` are chosen automatically from the model name; `spec` / `react` are env-forced A/B controls only. Mode locks when the session starts and the same contract is re-anchored after compaction; if hooks are unavailable, the bundled skill takes over and reports the active channel.

<a id="evidence" name="evidence"></a>

## 📊 Evidence (reproducible)

![Pass rate by arm](docs/pass-rate-by-arm.png)

![Per-task pass-rate heatmap](docs/per-task-heatmap.png)

![Reasoning-style metrics by persona variant](docs/thinking-metrics.png)

Core numbers (BigCodeBench v0.1.4, 6-task subset, local scoring):

| Arm | Pass rate |
| --- | --- |
| Flash baseline (no plugin, n=2) | 8/12 (67%) |
| Flash v0 five anchors (n=2) | 10/12 (83%) |
| Flash v4 decide & verify (n=3) | **16/18 (89%)** |
| Pro baseline (n=1) | 5/6 (83%) |
| Pro static-spec forced (n=1) | 4/6 (67%) |
| Pro router (n=1) | 5/6 (83%) |

Seven persona variants were screened; v4 (decide & verify) is the only one that beat v0. Reasoning text is extracted from session transcripts (`reasoning_text`) and scored for decisions / verification / let-me / we.

> Pro now defaults to the Minimal one-sentence anchor (routing is no longer applied to Pro); the Pro static/router rows above are historical controls — routing never beat baseline for Pro, so Pro keeps only the Minimal condition.

Honest limits: small samples (n=1-3), a single "implement from spec" benchmark (react side) — the spec/maintenance side is not yet measured in Codex; phrasing ("I need" vs "let me") changes which task fails, not the pass rate; third-party "beats Opus 4.8" claims are not endorsed by this project.

<a id="naming" name="naming"></a>

## 🏷️ What "v4" means (naming, once and for all)

Two different version numbers have been conflated:

- **Plugin versions**: v1 = static minimal anchor -> **v2 = mini-router (current)**. This is the plugin generation.
- **Persona variants**: v0-v6 are internal screening IDs for the Flash working contract. They are **not** plugin versions.

| Persona variant | Flash working contract | Result (BigCodeBench 6-task) |
| --- | --- | --- |
| v0 | five anchors (community w7 lineage) | 10/12 (n=2) |
| v1 | reproduce first | 5/6 (n=1) |
| v2 | spec-to-code | 4/6 (n=1) |
| v3 | converge fast | 3/6 (n=1) |
| **v4** | **decide & verify (current default)** | **16/18 (n=3)** |
| v5 | verify first | 4/6 (n=1) |
| v6 | decisive first person ("I need" / "I will") | 10/12 (n=2) |

So when the README or charts say "router v4", it means **persona variant 4 (decide & verify)**, not plugin version 4. v4 is the only variant that beat v0; v6 tied v0 but its gain was task-level noise on a small sample (details in [docs/evidence.md](docs/evidence.md)).

<a id="development" name="development"></a>

## 🛠️ Development & license

```sh
cd plugins/deepseek-minimal-anchor
npm test            # 17 automated tests (router + hooks)
```

Benchmark reproduction: see [bench/README.md](bench/README.md).
Charts: `python bench/make-charts.py`.

MIT ([LICENSE](LICENSE)). Design and persona wording reference dsh-router-standard, dsh-anchored-standard, and modeltest (MIT, see [NOTICE.md](plugins/deepseek-minimal-anchor/NOTICE.md)). Community project, not affiliated with DeepSeek or OpenAI.

Official Plugins Directory submission pack and self-check checklist: [docs/publish-checklist.md](docs/publish-checklist.md).

<a id="star-history" name="star-history"></a>

## ⭐ Star History

<p align="center">
  <a href="https://star-history.com/#hccccc01333/codex-deepseek-mini-router&amp;Date">
    <img src="https://api.star-history.com/svg?repos=hccccc01333/codex-deepseek-mini-router&amp;type=Date" alt="Star History Chart for hccccc01333/codex-deepseek-mini-router" width="100%">
  </a>
</p>

<a id="contributing" name="contributing"></a>

## 🤝 Contributing & feedback

- 🐛 **Report a bug or request a feature**: open an [Issue](https://github.com/hccccc01333/codex-deepseek-mini-router/issues). Include the DeepSeek model, delivery channel (desktop / CLI), hook trust state, and minimal reproduction steps; redact sensitive logs first.
- 🔧 **Send code or docs improvements**: [Pull requests](https://github.com/hccccc01333/codex-deepseek-mini-router/pulls) are welcome. Describe the intent and checks you ran, and keep the change focused.
- 💬 **Browse existing discussions**: [Issues](https://github.com/hccccc01333/codex-deepseek-mini-router/issues) · [Pull requests](https://github.com/hccccc01333/codex-deepseek-mini-router/pulls).
- ⭐ **Star the repo**: [hccccc01333/codex-deepseek-mini-router](https://github.com/hccccc01333/codex-deepseek-mini-router). If it helps your Codex sessions, a star is the most direct way to support it.
