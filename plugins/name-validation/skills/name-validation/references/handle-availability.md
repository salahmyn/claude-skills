# Optional step: slug/handle, domain, and social availability

This step answers "can I actually get the digital real estate for this name," which is separate from "is the name legally/commercially safe." Run it when the name has cleared the collision check, or when the user explicitly asks about domains or handles.

## 1. Derive the slug / handle

Turn the name into clean handle candidates:

- Lowercase; transliterate non-ASCII to ASCII (e.g. café → cafe).
- Drop spaces and punctuation; choose **flat** (`nameco`) or **kebab** (`name-co`). Flat for social handles (most don't allow hyphens or have length caps); kebab is fine for domains and some package names.
- Avoid platform reserved words (admin, api, settings, help, about, login, etc.) and purely numeric handles.
- Mind length caps (e.g. X/Twitter is 15 chars; many platforms cap at 30).

Generate a few candidates so there's a fallback if the exact one is gone:

- **Exact:** `name`.
- **Prefix:** `get`, `use`, `try`, `join`, `go`, `hey` + name (e.g. `getname`).
- **Suffix:** name + `app`, `hq`, `io`, `labs`, `dev`, `co` (e.g. `namehq`).
- One distinctive coined fallback if the space is crowded.

## 2. Domains

Check in priority order; `.com` still carries the most weight for a serious brand:

- `.com` first.
- Then the modern relevant TLDs: `.io`, `.dev`, `.ai`, `.app`, `.co` — pick by audience (`.dev` / `.io` for developer tools, `.ai` for AI products).
- The **ccTLD** for the target market when it's region-specific (e.g. `.sa` for Saudi Arabia, `.ae` for the UAE).

How to check:

- `web_fetch` the domain — a live site means it's taken and in use (note what's there).
- Search the domain, or use a registrar / WHOIS lookup page to see registration status.
- Flag **parked / premium** domains: technically "for sale," but often expensive — not the same as freely registrable.

Treat search-based results as indicative only; tell the user to confirm at a registrar before relying, since that's where they'd actually buy it.

## 3. Social handles

Pick the platforms by audience rather than checking everything:

- **Developer tool / open source:** GitHub (org *and* user), X, the package-registry org/scope (npm `@name`, PyPI), often Discord; sometimes Reddit.
- **Consumer brand:** Instagram, TikTok, X, YouTube, Facebook.
- **Professional / B2B:** LinkedIn (company), X, plus the relevant niche platforms.

How to check: visit the profile URL (e.g. `x.com/name`, `instagram.com/name`, `github.com/name`). A "not found" / 404 usually means free; a real profile means taken. Be careful — some platforms cloak, redirect, or block automated checks, and reserved/blocked names exist. When a platform can't be checked reliably, say so and point the user to that platform's signup page.

## 4. Report a consistency matrix

Branding is much stronger when one handle works everywhere, so present availability as a matrix and surface the best consistent option:

| Asset | Candidate | Status |
|---|---|---|
| .com | name.com | available / taken / parked |
| GitHub org | /name | available / taken |
| X | @name | available / taken |
| Instagram | @name | available / taken |
| npm scope | @name | available / taken |

End with a recommendation: the single handle (and matching domain) that's free across the platforms that matter, or the best fallback if the exact name is gone.

## Caveats

- Availability changes daily — this is a snapshot; tell the user to grab what matters quickly.
- Don't recommend taking a handle or domain that clearly belongs to someone's established brand or trademark.
- "Available to register" is not "free" — premium domains and some handles cost money.
