<h1 align="center">greps.net</h1>

<p align="center"><strong>Find unregistered domains — across every TLD, at scale.</strong></p>

<p align="center">
Check a single name across 35 TLDs instantly, or sweep thousands of candidates at once
against the official IANA RDAP registry.
</p>

<p align="center">
<img alt="Status" src="https://img.shields.io/badge/status-live%20%C2%B7%20invite--only-2f9e44?style=flat-square">
<img alt="Laravel" src="https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white">
<img alt="React" src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black">
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
<img alt="Inertia.js" src="https://img.shields.io/badge/Inertia.js-9553E9?style=flat-square&logo=inertia&logoColor=white">
<img alt="RDAP" src="https://img.shields.io/badge/RDAP-authoritative-0b7285?style=flat-square">
</p>

![greps.net](docs/screenshots/landing.png)

> **This is a public showcase of the project.** It shows what greps.net does; the
> application source is private.
>
> **The site is live at [greps.net](https://greps.net).** Anyone can register, but scanning is
> invite-based: a new account starts with 0 credits, and credits are granted by hand rather
> than bought through a self-serve checkout.

---

## What it is

greps.net is a domain-availability scanner built for people who buy and brand domains.
Instead of checking names one at a time, you point it at a wordlist and it verifies
availability across your chosen TLDs using **RDAP** — the registries' own authoritative
protocol, not scraped WHOIS or guesswork — then scores and prices every hit so the good
ones rise to the top.

## Features

- **Instant check** — one name across 35 TLDs in a keystroke.
- **Bulk scans, eight ways** — see below.
- **41 built-in wordlists** — about 89,000 words across Nouns, Verbs, Adjectives, Animals,
  Colors, Gemstones, Astronomy, Brand Morphemes and more — plus upload your own.
- **Authoritative availability** — every check goes to the official IANA RDAP registry, so
  "available" actually means available.
- **Scored & valued** — each result gets a brandability score and an estimated resale value.
- **Manage the pipeline** — filter, search, sort and export (CSV / JSON); re-check any
  result via RDAP; star favorites; keep a watchlist that emails you the moment a taken
  domain frees up; and track buys and sells in a portfolio.
- **Registrar integration** — syncs account balance and domain holdings from the connected
  registrar's API, and edits live DNS records and nameservers for held domains in place.

## The scanner

Pick a strategy, point it at a wordlist, choose your target TLDs, and see a live estimate of
how big the run will be before you commit.

![The scanner](docs/screenshots/scan.png)

### Watch it run

Launch a scan and every candidate streams past in real time — a fast DNS pre-check, then an
authoritative RDAP lookup — alongside live progress and a running hit count.

![The scanner in action](docs/screenshots/scan-live.png)

### Eight ways to generate names

<table>
<tr>
<td width="50%" align="center"><img src="docs/screenshots/scan-type-wordlist.png" alt="Wordlist scan"><br><sub><strong>Wordlist</strong> — real words from a list; glue two lists for <code>word + word</code> brandables.</sub></td>
<td width="50%" align="center"><img src="docs/screenshots/scan-type-addon.png" alt="Add-on scan"><br><sub><strong>Add-on</strong> — wrap every word with a fixed prefix and/or suffix.</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="docs/screenshots/scan-type-letters.png" alt="Letters scan"><br><sub><strong>Letters</strong> — every possible combination from a character set, no wordlist needed.</sub></td>
<td width="50%" align="center"><img src="docs/screenshots/scan-type-numbers.png" alt="Numbers scan"><br><sub><strong>Numbers</strong> — count through a range, wrapped in optional fixed text.</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="docs/screenshots/scan-type-tldswap.png" alt="TLD Swap scan"><br><sub><strong>TLD Swap</strong> — re-try names you couldn't get across a new set of TLDs.</sub></td>
<td width="50%" align="center"><img src="docs/screenshots/scan-type-phonetic.png" alt="Phonetic scan"><br><sub><strong>Phonetic</strong> — names that <em>sound like</em> your base word (Soundex).</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="docs/screenshots/scan-type-domainhack.png" alt="Domain Hack scan"><br><sub><strong>Domain Hack</strong> — spell a word across the dot, using the TLD as the last letters (<code>stud.io</code>).</sub></td>
<td width="50%" align="center"><img src="docs/screenshots/scan-type-leet.png" alt="Leet scan"><br><sub><strong>Leet</strong> — look-alike digit and symbol swaps (<code>cyb3r</code>, <code>st4r</code>).</sub></td>
</tr>
</table>

### 35 TLDs, one picker

Three quick chips for the common endings, and a searchable popover for the full set —
from `.com` and `.io` to `.ai`, `.dev`, `.studio` and more.

![TLD picker](docs/screenshots/scan-tlds.png)

## Working the results

Every candidate, scored and priced — filter by length, TLD, score or scan, then export or
re-check in bulk.

![Results](docs/screenshots/results.png)

## Wordlists

41 curated system lists to scan against, plus your own uploads.

![Wordlists](docs/screenshots/wordlists.png)

## Engineering highlights

- **RDAP-first correctness** — every verdict comes from the registries' own authoritative
  protocol, not scraped WHOIS, including registry-specific quirks (e.g. some ccTLD
  registries return an ambiguous 404 for both "reserved" and "available" — resolved by
  reading the response body, not just the status code).
- **Concurrency-safe credit ledger** — every credit debit runs through a single row-locked,
  idempotent ledger. A batch of verifications takes the lock once, charges only definitive
  available/registered verdicts, and mathematically cannot take a balance negative or
  double-charge a retried request.
- **Real-time without a queue-per-request** — a client-driven pipeline (browser-side DNS
  pre-check → server-side RDAP verification → polled drain) paced by a token bucket tuned
  to measured verify throughput, so the live terminal streams smoothly whether the scan is
  a hundred candidates or a hundred thousand.
- **Built for volume** — the results pipeline (filter, bulk re-check, export) has been run
  against more than half a million stored results, across dozens of curated wordlists and
  all 35 supported TLDs.
- **Locked-down front end** — every page ships a strict, nonce-based Content-Security-Policy
  (no inline or eval'd scripts, an explicit list of outside hosts), alongside HSTS and
  anti-framing headers. A browser test loads every page in Chrome and Firefox and reports
  any policy violation.

## Built with

Laravel · Inertia · React · TypeScript · Tailwind CSS · RDAP · MariaDB · Redis

---

<p align="center"><sub>© 2026 greps.net · Showcase repository — application source is private.</sub></p>
