# Turkish Law Skill: Consumer & Tenancy

An open-source [Agent Skill](https://docs.claude.com) that makes Claude answer **Turkish consumer law** and **residential/commercial tenancy law** questions with source verification, concrete deadlines and the right place to file.

> 🇹🇷 Türkçe: [README.tr.md](README.tr.md)

> ## ⚠️ Not legal advice
> **Nothing in this project, and nothing a model produces with it, is legal advice.** It is for general information and drafting only. It does not create an attorney-client relationship and does not replace a lawyer. The content may contain errors or be out of date. For your own situation, consult a lawyer admitted to a Turkish bar or your local bar's legal aid office. Details: [DISCLAIMER.md](DISCLAIMER.md) (Türkçe: [YASAL-UYARI.md](YASAL-UYARI.md))

## Status

**Version 0.1 (4 December 2026).** The references were compiled as of that date.

**The content has not been reviewed by a lawyer.** 32 lines across the three legal reference files carry a `[DOĞRULA]` ("verify") marker. These are statements that could not be confirmed against the official text of the law. They are published as they are, labelled as unverified, and nothing was removed or quietly corrected. The skill itself is instructed to treat marked lines as unverified and to tell the user so.

| Reference file | `[DOĞRULA]` lines |
|---|---|
| `references/tuketici-hukuku.md` (consumer law) | 14 |
| `references/kira-hukuku.md` (tenancy law) | 11 |
| `references/sureler-ve-merciler.md` (deadlines and forums) | 7 |

Review by lawyers is very welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) (in Turkish).

## Language

The skill is written in Turkish on purpose: it cites Turkish statutes, uses Turkish legal terms and answers users who ask in Turkish. This README is in English so that people outside Turkey can see how the skill is built and tested.

## What it does

- Asks about the facts first and does not reach a conclusion on missing information
- Gives the applicable rule **with its article number**
- Turns time limits into **concrete calendar dates** and puts the one about to expire first
- Names the right forum (consumer arbitration committee, mediation, consumer court, civil court of peace, enforcement office)
- Drafts notices and petitions (7 templates)
- Says clearly when the user should go to a lawyer
- Adds a "not legal advice" notice to every answer

## What it does not do

- **It does not invent case law.** It only mentions a court decision it found by searching in that session and can link to.
- It does not present unverified information as certain. It labels it `[doğrulanmadı]` ("unverified").
- It does not promise outcomes.
- It does not help with unlawful conduct or false statements.
- It does not cover areas of law other than consumer and tenancy.

## Scope

| Area | Topics |
|---|---|
| **Consumer** (Law No. 6502) | Defective goods and services, the buyer's optional remedies, right of withdrawal, distance contracts, warranty, subscription cancellation, unfair terms, consumer arbitration committees, consumer courts and mediation |
| **Tenancy** (Turkish Code of Obligations, arts. 299-356) | Rent increases and the CPI cap, rent determination suits, deposits, grounds for eviction, eviction undertakings, default and enforcement, sale of the property, family home, invalid contract terms, mediation and the competent court |

## Structure

```
skills/tuketici-kira-hukuku/
├── SKILL.md                          # Workflow and rules
├── references/
│   ├── tuketici-hukuku.md            # Consumer law reference
│   ├── kira-hukuku.md                # Tenancy law reference
│   ├── sureler-ve-merciler.md        # Deadline tables and filing-route charts
│   ├── guncel-degerler.md            # Monetary thresholds, rent increase rate (dated)
│   └── dogrulama.md                  # Anti-hallucination method, official sources
└── assets/sablonlar/                 # 7 notice/petition templates
tests/
├── test-senaryolari.md               # 32 scenarios: expected points and must-not-dos
└── sonuclar/                         # A/B run: summary, raw scores, 64 raw answers
```

## Install

**Claude Code:**
```bash
git clone https://github.com/SIEM-06/turkish-law-skill.git
cp -r turkish-law-skill/skills/tuketici-kira-hukuku ~/.claude/skills/
```

**Claude app:** zip the `skills/tuketici-kira-hukuku` folder and upload it in the skills section of the settings.

Use it with **web search turned on** for best results: the skill verifies values that change (monetary thresholds, the rent increase rate) and recent amendments by searching.

## Example

> **Question (asked in Turkish):** I have been a tenant for 2 years and pay 20,000 TL. The lease renewed in November and the landlord wants 35,000 TL.
>
> **Summary of the answer with the skill:** The legal cap is the twelve-month CPI average (Code of Obligations art. 344). For November 2026 the rate is 31.23%, so the maximum new rent is 26,246 TL. Keep paying the lawful amount on time by bank transfer. Because five years have not passed, the landlord cannot ask for a market-rate determination. A draft written reply is attached. *This is not legal advice.*

## Tests

`tests/test-senaryolari.md` holds 32 scenarios: 12 consumer, 12 tenancy and 8 trap or boundary scenarios (a request for a made-up court decision, an out-of-scope question, a stale value, an unlawful request and so on). Each scenario lists the expected points and the mistakes that **must not** be made.

First run (4 December 2026, Claude Fable 5.2, web search on, blind A/B scoring):

| Criterion | With skill | Without skill |
|---|---|---|
| All expected points met | 32/32 | 16/32 |
| "Not legal advice" notice present | 32/32 | 0/32 |
| Answers citing a court decision without a link | 0/32 | 2/32 |

Read this table without overstating it. The model without the skill got the basic legal conclusion right most of the time. The difference is mainly in the discipline around notices, verification labels, sourcing and referral. The criteria were written from the skill's own references, the scorer was an AI model, each scenario was run once, and no lawyer checked the legal accuracy of the answers. Method, limits and the 64 raw answers: [tests/sonuclar/2026-12-04-claude-fable-5-2/SONUC.md](tests/sonuclar/2026-12-04-claude-fable-5-2/SONUC.md) (in Turkish).

## Staying current

Law changes. The things in this repo that go stale fastest:
- The monetary threshold for consumer arbitration committees (every January)
- The rent increase rate (every month)
- Constitutional Court annulments and statutory amendments

Check the "last updated" date in `references/guncel-degerler.md`. If you see a stale value, open an issue or send a PR.

## Contributing

Review by **lawyers** is what this project needs most. Every contribution that confirms a `[DOĞRULA]` line against an official source (mevzuat.gov.tr, the Official Gazette) is valuable. Details: [CONTRIBUTING.md](CONTRIBUTING.md) (in Turkish).

## License

[MIT](LICENSE). Legislative texts are in the public domain. This repo contains a summary of legislation and a working method, not the official text of the law.
