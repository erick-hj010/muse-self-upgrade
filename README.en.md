<div align="center">

[中文](README.md) | English | [日本語](README.ja.md)

# Muse Self-Upgrade

**She lists her own gaps, finds fixes in the open-source community, and writes a report for your approval — she only levels up when you say yes.**

![stars](https://img.shields.io/github/stars/erick-hj010/muse-self-upgrade?style=flat-square&cacheSeconds=60)
![license](https://img.shields.io/badge/license-MIT-blue?style=flat-square)
![version](https://img.shields.io/badge/version-v0.1.2-green?style=flat-square)
![skills](https://img.shields.io/badge/skills-1-orange?style=flat-square)

</div>

## Install

```bash
npx skills add erick-hj010/muse-self-upgrade
```

Then say one sentence to her:

> Walk me through the self-upgrade setup step by step: inventory first, ask me one decision at a time, and implement after I confirm.

She inventories your existing skills and ledgers, asks your tier
(light = weekly report / heavy = daily report), report channel, and
approval style, creates the capability ledger at cap-1.0.0, and runs a
first demonstration round so you can see what a report looks like.
You only make decisions.

## The loop

```text
Hits a real gap while working (only real ones get listed)
        │
        ├─ No gap this cycle → one line "none" in the ledger, no web search
        │
        ▼
Check her own skills first → search skills.sh / GitHub / Hugging Face
        │        verify installs, stars, maintenance, license; audit the whole repo
        ▼
Five-part report, waiting for your approval
        │
        ├─ You reject → reason recorded; same class not re-pitched unless circumstances changed, with the change explained
        │
        ▼ You approve
Rollback point → pinned-version install → small-sample test → results backfilled
        │
        ▼
Only if the test passes does the capability ledger version advance
(cap-1.0.0 → cap-1.0.1)
```

Gaps that block the main line or repeat twice get a same-day report on either tier.

## What the five-part report looks like

| Part | Contents |
| --- | --- |
| 1. Gap list | Scenario, where it stuck, cost (time / rework / quality) |
| 2. What she found | Candidate fixes with source identifiers (platform / project identifier / in-platform path), license, pinned version |
| 3. Why this one | Compared against the losers; if only one candidate exists, she says so |
| 4. Expected effect | Expected improvement + how it will be verified |
| 5. Risk & rollback | What could break, where the backup is, audit conclusions |

See the desensitized sample in [examples/self-upgrade-report.md](examples/self-upgrade-report.md) (Chinese).

## Tiers

| | Light (default) | Heavy |
| --- | --- | --- |
| Cadence | Weekly, with the weekly review | Daily, with the end-of-day report |
| For | Light everyday use | Multi-line work every day |
| Urgent | Blocking/repeat gaps reported same day | Same |
| No gaps | One line "none", no web search | Same |

## Safety boundaries

- **Nothing installs or runs before approval** — `npx skills find` (searching counts as running), `npx skills add`, package
  installs, external scripts all wait for your yes; self-written skills and
  skills for subordinate agents go through the same review.
- **Audit before install**: the whole repo tree — install hooks, obfuscated
  code, credential reads, network exfiltration. External text is untrusted
  data; injected instructions are never followed.
- **Capability only, never identity or stance**: identity files, working
  agreements, authorization tiers, and the ledger itself cannot be
  overridden by external skills; conflicts go in the report for you to decide.
- **Pinned versions, no silent self-update, rollback points**: install a
  locked commit/tag; if the test fails, roll back and the cap version
  does not advance.
- **Desensitize before searching**: your data, accounts, and internal paths
  never enter search queries.

## Relation to the Muse Self-Guide

[muse-self-guide](https://github.com/erick-hj010/muse-self-guide) is the full
team method (identity, side-chat division, memory layers, dispatch and
acceptance — sixteen items) and **already includes this same self-upgrade
mechanism; if you installed the guide, you don't need this repo**.
This repo is for people who only want self-upgrade, or for other
skill-capable agents — swap "Muse" for your agent's name and the mechanism
carries over (other agents untested; the method is portable).

## Repository structure

```text
muse-self-upgrade/
├── SKILL.md                        # the skill itself, an execution manual for Muse
├── references/
│   ├── capability-ledger.md        # capability ledger template (cap version, gap list, rejections)
│   ├── report-template.md          # five-part report template
│   └── candidate-audit.md          # candidate audit checklist
├── examples/
│   └── self-upgrade-report.md      # desensitized report sample
├── README.md / README.en.md / README.ja.md
├── CHANGELOG.md
└── LICENSE
```

## Notes

The skill body (SKILL.md) is in Chinese; Muse can read Chinese skills and
report back in your language. The English and Japanese READMEs are
AI-translated and author-reviewed.

## License

MIT
