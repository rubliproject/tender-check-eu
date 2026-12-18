# Tender Check EU

**Open-source toolkit to read European public procurement: who buys, who wins, how it was awarded — with every warning sign explained and tested before it is shown.**

Status: planning (December 2026). Nothing to install yet. This repository holds the plan; code lands here as it is written.

## Why

Public procurement in the EU is published, but it is hard to use on deadline. Notices sit in EU TED and in national portals; company names are spelled many ways; the "red flags" people talk about are rarely defined and almost never tested. A no-bid award can be legal and routine. A supplier that wins most of a buyer's money may be the only maker of a part. Reporters, auditors and citizens need a fast, honest first read.

## What it will do

1. **Ingest** contract notices from EU **TED** (eForms) and national portals, starting with **Hungary's EKR**, into the open **OCDS** standard.
2. **Link suppliers and buyers** across sources (tax IDs where present, careful name matching otherwise), always showing why two records were linked and how sure the link is.
3. **Match** suppliers against public exclusion and sanctions lists, reusing **OpenSanctions** data rather than duplicating it.
4. **Flag** a small set of well-defined patterns — no competition, a single dominant supplier for a buyer, awards just under a threshold, very young first-time winners — each shown with what it means, its most common innocent explanation, what the data cannot show, and a citable source line.
5. **Validate before showing.** Every flag ships with its test results (how often it is right on known cases, and whether it beats simply sorting by money). Flags that don't pass are labelled "information only" or left out.
6. **Serve** it as a small web interface, an API and downloadable data.

## Background

This builds on experience from [RUBLI](https://rubli.xyz), a free, bilingual site on Mexican federal procurement: about 3.19 million contracts (2002–2026), refreshed weekly, with supplier/buyer linking and sanction-list matching. Its risk score was publicly downgraded after honest validation (from 0.827 to 0.70) and is presented as "a reading order, not evidence" — the standard this project adopts from day one.

## Data sources (planned)

| Source | What | Access |
|---|---|---|
| EU TED (eForms) | EU-level notices | Public API / bulk |
| Hungary EKR | National notices | Open data portal |
| OpenSanctions | Exclusion and sanctions lists | Open data |
| OCDS | Data standard and tooling | Open standard |

## Principles

- Public data only. No personal data beyond what official sources publish about companies and public bodies.
- Nothing here accuses anyone: flags describe the record, not intent.
- Every number states its basis (method · period · scope).
- Open source (AGPL-3.0); contributions welcome.

## Roadmap

| Milestone | Deliverable |
|---|---|
| 1 | TED + EKR ingest to OCDS, with tests |
| 2 | Supplier/buyer linking across sources |
| 3 | Sanctions/exclusions matching via OpenSanctions |
| 4 | Red-flag library with published validation |
| 5 | Web interface, API, documentation |

## Licence

[GNU Affero General Public License v3.0](LICENSE).
