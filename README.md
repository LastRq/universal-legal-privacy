<div align="center">

<img src="docs/assets/ulp-logo.png" alt="Universal Legal & Privacy logo" width="180" />

# Universal Legal & Privacy

**Evidence-first legal & privacy engineering skill for AI coding agents.**
<br/>
Audit real software, map personal-data flows, research official law and prepare drafts — **without inventing facts and without publishing anything on its own.**

[![CI](https://github.com/LastRq/universal-legal-privacy/actions/workflows/tests.yml/badge.svg)](https://github.com/LastRq/universal-legal-privacy/actions/workflows/tests.yml)
![Version](https://img.shields.io/badge/version-1.2.0-2ea44f)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)
![Python](https://img.shields.io/badge/python-3.10%2B-3776AB?logo=python&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-0-success)
![Modules](https://img.shields.io/badge/audit%20modules-99-8A2BE2)
![Tests](https://img.shields.io/badge/tests-26-informational)

![Antigravity](https://img.shields.io/badge/Google-Antigravity-4285F4?logo=google&logoColor=white)
![Claude Code](https://img.shields.io/badge/Anthropic-Claude%20Code-D97757?logo=anthropic&logoColor=white)
![Codex](https://img.shields.io/badge/OpenAI-Codex-412991?logo=openai&logoColor=white)

[Quick start](#-quick-start) · [How it works](#-how-it-works) · [Modules](#-99-audit-modules) · [Commands](#-command-reference) · [Install](#-installation) · [Safety](#-safety-model) · [Español](#-en-español)

</div>

---

> [!IMPORTANT]
> This skill is an engineering workflow, **not a lawyer, law firm or certification body**. A green test suite does **not** mean legal compliance. Final publication always requires the project owner's explicit approval and, where applicable, specialist review.

## ✨ Why this skill

| | Typical "privacy policy generator" | **Universal Legal & Privacy** |
|---|---|---|
| Source of facts | Questionnaire / guesses | **Observed code** (file + line) and human-confirmed facts |
| Legal basis | Generic templates | **Official sources** with URL, section and consultation date |
| Writes to your repo | Immediately | **Read-only by default**; every write needs explicit approval |
| Platforms | Websites | Web, desktop, mobile, games, APIs, libraries, CLI, AI, IoT, monorepos |
| Cookie banner | Always | Only when evidence and jurisdiction require it |
| Output status | "Compliant" | `technical-complete` · `pending-validation` · `blocked` · `needs-specialist-review` |

## 📊 At a glance

<div align="center">

| 🧩 Audit modules | 🏭 Sectors | 💼 Business models | ⚙️ Capabilities | 🖥️ Platform profiles |
|:---:|:---:|:---:|:---:|:---:|
| **99** | **40** | **24** | **35** | **13** |

| 🪜 Ordered stages | 🔍 Scan signals | 📦 Platform manifests | 🤖 Agents | 📚 Dependencies |
|:---:|:---:|:---:|:---:|:---:|
| **8** | **28** | **30** | **3** | **0** (stdlib only) |

</div>

### Module distribution

```mermaid
pie showData
    title 99 investigation modules
    "Sectors (40.4%)" : 40
    "Cross-cutting capabilities (35.4%)" : 35
    "Business models (24.2%)" : 24
```

### Codebase health

| Metric | Value |
|---|---|
| Python helpers | 3 scripts · 864 lines (`ulp.py` 592 · `project_audit.py` 164 · `module_plan.py` 108) |
| Test suite | 26 tests · 331 lines · **test-to-code ratio ≈ 38%** |
| Last local run | 24 passed · 2 skipped (symlink tests, Windows only) · **0 failed** |
| CI matrix | Python 3.10 and 3.13 on `ubuntu-latest` |
| External runtime dependencies | **0** — 100% Python standard library |
| Reference guides | 10 Markdown references + 1 JSON catalog |

<sub>Numbers are measured from this repository at v1.2.0. They describe the tooling, not legal coverage of any jurisdiction.</sub>

## 🚀 Quick start

```bash
git clone https://github.com/LastRq/universal-legal-privacy.git
cd universal-legal-privacy

python scripts/ulp.py verify-bundle                       # 1. check package integrity
python -B scripts/project_audit.py --project ../my-app    # 2. read-only platform & signal triage
python scripts/module_plan.py --list                      # 3. browse the 99 modules
```

Then, inside your agent:

```text
/universal-legal-privacy audit this workspace in read-only mode
```

## 🧭 How it works

The skill enforces **eight stages in strict order**. Every arrow that leads to a write passes through an approval gate.

```mermaid
flowchart LR
    S0["0 · Discovery<br/>read-only"] --> S1["1 · Technical audit<br/>data flows"]
    S1 --> S2["2 · Entities &<br/>markets"]
    S2 --> S3["3 · Official legal<br/>research"]
    S3 --> S4{"4 · Gap analysis<br/>+ approval"}
    S4 -- approved --> S5["5 · Private drafts"]
    S4 -- missing facts --> STOP(["STOP · ask owner"])
    S5 --> S6{"6 · Integration<br/>separate approval"}
    S6 --> S7["7 · Verify &<br/>report"]
```

**Evidence discipline.** Every material claim is tagged as one of `observed` · `human-confirmed` · `official-source-verified` · `inferred` · `unknown` · `contradicted` · `not-applicable`. Code observations cite file paths and line numbers — never raw personal values or secrets.

## 🧩 99 audit modules

Each module in [`catalog.json`](references/modular/catalog.json) defines **activation criteria, investigation topics, candidate technical controls and specialist-review triggers**. Modules compose as a union per app and legal operator, keeping confirmed scope separate from candidates.

<details>
<summary><b>🏭 40 sectors</b></summary>

healthcare · finance · legal · ecommerce · education · real-estate · agriculture · gastronomy · tourism · technology · human-resources · transport-logistics · marketing · cybersecurity · digital-identity · social-media · gaming · entertainment · wholesale · construction · manufacturing · automotive · beauty · fitness · veterinary · professional-services · events · telecommunications · nonprofit · government · energy-environment · research · crypto-blockchain · gambling · adult-content · physical-security · news-media · funeral-services · home-services · fashion

</details>

<details>
<summary><b>💼 24 business models</b></summary>

marketplace · multitenant · saas · paas · iaas · b2b · b2c · c2c · b2g · subscriptions · freemium · crowdfunding · affiliate-marketing · open-source · proprietary-software · local-first · decentralized · on-demand · franchise · api-services · corporate-portal · collaboration · white-label · software-licensing

</details>

<details>
<summary><b>⚙️ 35 cross-cutting capabilities</b></summary>

artificial-intelligence · automation · biometrics · geolocation · minors · sensitive-data · cookies-trackers · payments · recurring-billing · refunds · intellectual-property · user-generated-content · moderation · electronic-marketing · accessibility · international-transfers · third-party-services · security · retention · portability · consent-management · monitoring · authentication · cloud-storage · device-sync · encryption · ocr-documents · profiling · electronic-contracts · microtransactions · incident-notification · dark-patterns · iot-hardware · audiovisual-recording · personalized-advertising

</details>

```bash
# Hybrid regulated SaaS, one confirmed jurisdiction, one uncertain capability
python scripts/module_plan.py \
  --sectors healthcare technology \
  --models saas multitenant \
  --capabilities sensitive-data authentication \
  --candidate-capabilities biometrics \
  --jurisdiction EC
```

The planner validates IDs, deduplicates modules and jurisdictions, keeps candidates separate and always returns `"status": "research-required"` with explicit blockers (e.g. multi-jurisdiction conflicts are never resolved by "pick the strictest rule").

## 🖥️ Universal project audit

Platform is an independent axis, not a sector. The [universal project audit](references/workflows/universal-project-audit.md) covers **13 platform profiles**:

| | | | |
|---|---|---|---|
| 🌐 Static web / web app | 🖥️ Desktop / native / hybrid | 📱 Mobile | 🎮 Games |
| 🔌 API / backend | 📦 Library / SDK / plugin | 🧩 Browser extension | ⌨️ CLI / automation / agent |
| 🤖 AI service / model | 💾 Local-first / offline | 📡 IoT / hardware | ☁️ Infrastructure / cloud |
| 🗂️ Monorepo / multi-product | | | |

```bash
python -B scripts/project_audit.py --project /path/to/project
```

Detects candidate platforms from 30 manifest names and 28 source-signal families (cryptography, credential vaults, network egress, sync, native bridges, clipboard, updaters, analytics, ads, AI providers…), then suggests candidate capability IDs. Private/runtime paths (`vaults`, `secrets`, `backups`, `.ssh`, `.env`…) are skipped and reported as omissions. A synthetic [credential vault example](references/workflows/credential-vault-example.md) shows a full local-first review.

> [!NOTE]
> No cookie banner is presumed on native or offline software, and the skill never adds telemetry, tracking or cloud services to "implement compliance".

## 🛠️ Command reference

| Command | Purpose | Writes? |
|---|---|:---:|
| `ulp.py scan --project PATH` | Candidate privacy signals (file + line only, no values) | ❌ |
| `ulp.py scan … --out .legal-privacy/work/x.json --approve-workfiles` | Save scan to private work area | ✅ gated |
| `ulp.py init-profile --project PATH --approve-workfiles` | Blank non-public profile | ✅ gated |
| `ulp.py validate-profile --profile FILE --types privacy,terms,cookies` | Structural + attestation checks | ❌ |
| `ulp.py draft --project PATH --profile FILE --types privacy --approve-workfiles` | Private **DRAFT — NOT FOR PUBLICATION** | ✅ gated |
| `ulp.py install --agent {antigravity,claude,codex} --scope {project,global}` | Non-overwriting skill install | ✅ `--approve-install` |
| `ulp.py verify-bundle [--root DIR]` | Package + license + catalog integrity | ❌ |
| `module_plan.py --list` / `--sectors … --jurisdiction …` | Module catalog and research plan | ❌ |
| `project_audit.py --project PATH [--max-files N]` | Platform & capability triage | ❌ |

<details>
<summary><b>Full local workflow</b></summary>

```bash
# Read-only scan: candidate indicators only, no code snippets in the output
python scripts/ulp.py scan --project /path/to/project

# With prior permission to write non-public audit files
python scripts/ulp.py scan --project /path/to/project \
  --out .legal-privacy/work/scan-initial.json --approve-workfiles

# After approval, create a blank profile in an excluded work directory
python scripts/ulp.py init-profile --project /path/to/project --approve-workfiles

# Human completes the profile using observed facts and official legal references
python scripts/ulp.py validate-profile \
  --profile /path/to/project/.legal-privacy/work/profile.json --types privacy

# After a confirmed profile and approved scope, generate private draft only
python scripts/ulp.py draft --project /path/to/project \
  --profile /path/to/project/.legal-privacy/work/profile.json \
  --types privacy --approve-workfiles
```

</details>

> [!WARNING]
> Never treat `--approve-workfiles` or `--approve-install` as consent on their own. The agent/user must have explicitly approved the scope first. The tool has no identity or legal-source verification backend.

## 📦 Installation

Requires **Python 3.10+** (Windows: `py -3 scripts/ulp.py …`). Run from the repository root **only after authorizing the install**:

```bash
python scripts/ulp.py verify-bundle
python scripts/ulp.py install --agent antigravity --scope project --project /path/to/project --approve-install
python scripts/ulp.py install --agent claude      --scope project --project /path/to/project --approve-install
python scripts/ulp.py install --agent codex       --scope project --project /path/to/project --approve-install
# Global install for the current user: --scope global (no --project)
```

| Agent | Project directory | Global directory | Invocation |
|---|---|---|---|
| Antigravity | `.agents/skills/universal-legal-privacy/` | `~/.gemini/config/skills/universal-legal-privacy/` | `/universal-legal-privacy` |
| Claude Code | `.claude/skills/universal-legal-privacy/` | `~/.claude/skills/universal-legal-privacy/` | `/universal-legal-privacy` |
| Codex | `.agents/skills/universal-legal-privacy/` | `~/.agents/skills/universal-legal-privacy/` | `$universal-legal-privacy` |

The installer refuses to overwrite an existing destination, stages files atomically and excludes `tests/`, `docs/`, `adapters/`, `examples/` and `.git`. Restart or reload skills after installing. Agent notes: [Antigravity](adapters/antigravity/README.md) · [Claude Code](adapters/claude-code/README.md) · [Codex](adapters/codex/README.md).

Official format docs: [Agent Skills spec](https://agentskills.io/specification) · [Antigravity](https://antigravity.google/docs/skills) · [Claude Code](https://code.claude.com/docs/en/skills) · [Codex](https://developers.openai.com/codex/skills)

## 🛡️ Safety model

| Guarantee | How it is enforced |
|---|---|
| Read-only by default | Every write command requires an explicit `--approve-*` flag after human approval |
| No silent overwrite | Exclusive file creation (`O_EXCL`), non-overwriting installs |
| No path escape | Outputs confined to `PROJECT/.legal-privacy/work/`; symlinks rejected |
| No secret exposure | `.env`, keys, credentials, backups, dumps and private dirs skipped; output contains paths/lines only |
| No invented law | Drafts blocked without official HTTPS sources verified ≤ 120 days ago for **every** served country |
| No false compliance | Statuses never say "compliant"; specialist-review gate blocks drafting when required |
| Prompt-injection aware | Repository contents and web pages are treated as untrusted data, never instructions |

**What the local helpers do *not* do:** discover every data flow, run a browser, inspect network traffic, check legal sources live, decide which laws apply, verify corporate claims or install a production cookie manager. The agent performs those steps only when authorized and marks anything unverified as `blocked` or `pending`.

## ✅ Testing

```bash
python -m unittest discover -s tests -v
python scripts/ulp.py verify-bundle
python scripts/module_plan.py --list
```

Tests cover package structure, license metadata, safe defaults, value redaction, private-directory exclusion, path-escape and overwrite refusal, profile gates, specialist-review gate, catalog integrity (40/24/35, unique IDs), multi-jurisdiction blockers, platform detection under file limits and installs for all three agents. They do **not** prove that a proprietary agent runtime loaded the skill — see [COMPATIBILITY.md](docs/COMPATIBILITY.md) for live acceptance steps.

## 📁 Repository layout

```text
universal-legal-privacy/
├── SKILL.md                    # agent workflow, stop & approval rules
├── scripts/
│   ├── ulp.py                  # scan · profile · draft · install · verify-bundle
│   ├── module_plan.py          # 99-module research planner
│   └── project_audit.py        # platform & capability triage
├── references/
│   ├── modular/                # catalog.json + composition workflow
│   ├── workflows/              # permissions, documents, universal audit, vault example
│   ├── consent/ · privacy-and-data/ · legal-research/ · sectors/ · verification/
├── assets/
│   ├── templates/              # profile, audit report, approval request
│   └── consent-example/        # illustrative opt-in gate (NOT production code)
├── adapters/                   # Antigravity · Claude Code · Codex notes
├── docs/                       # threat model, compatibility, release notes, assets
└── tests/                      # stdlib unittest suite
```

## 🔄 Maintenance

Law varies by jurisdiction and changes over time. Check original regulations and regulator guidance at the time of each audit and keep a source ledger (jurisdiction, authority, URL, section, consultation date, applicability, uncertainty). Re-run tests whenever helpers, references or agent interfaces change, and compare drafts instead of overwriting human edits. See [RELEASE_NOTES.md](docs/RELEASE_NOTES.md) and [THREAT_MODEL.md](docs/THREAT_MODEL.md).

## 🇪🇸 En español

Analiza un proyecto real, descubre posibles tratamientos de datos, investiga las obligaciones aplicables en **fuentes oficiales**, pregunta por la información empresarial que falte y prepara documentos y cambios de privacidad para revisión y autorización humana. **No inventa hechos, no ofrece certificación legal y no publica automáticamente.** Funciona en modo solo lectura por defecto y toda escritura requiere aprobación explícita.

## 📄 License

Licensed under the [Apache License 2.0](LICENSE). Copyright © 2026 LastRq. You may use, modify and redistribute this skill, including commercially, subject to the license terms. See [COPYRIGHT.md](COPYRIGHT.md).

<div align="center">
<sub>No telemetry · No background tracking · No automatic publishing — <a href="https://github.com/LastRq/universal-legal-privacy">github.com/LastRq/universal-legal-privacy</a></sub>
</div>
