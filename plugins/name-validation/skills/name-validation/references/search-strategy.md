# Search strategy: where to look and how to query

This is the detail behind Steps 1–4 of the name check. Pull the sources that match the name's form factor — you don't need every source for every name.

## Query patterns (general web)

Run these as separate searches, not one mega-query:

- `"name"` — exact phrase; see what dominates the results.
- `"name" + category` — e.g. `"orbit" crm`, `"orbit" payments`.
- `name startup` / `name app` / `name company` / `name software` / `name tool` / `name library`.
- `name + trademark`.
- If the target market isn't English-first, repeat the key searches in the local language and check the name's meaning / connotation there.

Quote the name so the search engine doesn't silently "correct" it. If the name is also a common word, add category terms aggressively to cut the noise.

## Sources by form factor

**Startups / companies / commercial products**
- Crunchbase, Wellfound (AngelList), PitchBook (if reachable) — funded / known companies.
- LinkedIn company search — active businesses.
- OpenCorporates and national company registries — legal entities.
- Product Hunt — launched products, often the closest scope match in tech.

**Consumer apps**
- Apple App Store and Google Play — search the name; note category and developer.

**Software libraries / CLIs / frameworks / dev tools** (a taken name here is effectively claimed for that ecosystem)
- Package registries: npm, PyPI, crates.io (Rust), RubyGems, pkg.go.dev (Go), Packagist (PHP/Composer), Maven Central (Java), NuGet (.NET). Match the project's language first, then check the big ones (npm, PyPI) regardless, since cross-ecosystem clashes still cause confusion.
- GitHub — search repos, the org/user namespace (`github.com/name`), and topics; note stars and recency to gauge prominence.
- Docker Hub and Homebrew formulae/casks — for distributable tools.
- Check whether the package-manager **org / scope** (e.g. an npm scope `@name`) is free.

**Trademarks** (signal, not clearance)
- WIPO Global Brand Database — multi-jurisdiction starting point.
- National / regional offices for the target market: USPTO (US), EUIPO (EU), UKIPO (UK); for the Gulf, the national offices such as SAIP (Saudi Arabia) plus the other GCC states' registries.
- A live website at `name.com` is itself evidence of active use — note it even before a formal trademark lookup.

## Generating similar / confusable names

Confusion (legal and real-world) hinges on similarity, so don't stop at the exact string. Generate variants and search the strongest 2–4:

- **Spelling:** c/k, s/z, ph/f, doubled vs single letters, -er/-r, -y/-i/-ie, British/American spellings.
- **Phonetic:** sound-alikes spelled differently (e.g. Lyft/Lift, Fiverr/Fiver).
- **Spacing / joining:** `name`, `na me`, `name-app`, `nameapp`.
- **Number / letter swaps:** 0/o, 1/l/i, 4/for, 2/to.
- **Plural / singular** and obvious **affixes** (get-, -ly, -io, -hub).

## Judging each hit

For every match, record four things — this is what lets you *rate* severity instead of just listing strings:

1. **Identity** — exact name, or how close a variant.
2. **Scope overlap** — same space (critical), adjacent (moderate), or unrelated (mostly a domain/SEO concern).
3. **Activity / recency** — live and maintained, or abandoned (last commit years ago, dead site, dissolved company)?
4. **Prominence / reach** — a funded company or popular package is a bigger obstacle than a dormant hobby repo.

## Honesty

Cite each source you rely on. If a registry or database can't be reached, say so and point the user to the official lookup rather than guessing. Snippets can lag reality — when something is borderline, fetch the page to confirm before calling it.
