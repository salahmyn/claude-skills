---
name: name-validation
description: Validate a proposed name for a project, product, company, app, library, or brand by checking whether it's already been used or claimed, and how much it overlaps with existing things. Use this whenever someone is naming or renaming something and wants to know if a name is available, original, distinctive, or risky — phrasings like "is this name taken?", "has anyone built something called X?", "help me name my startup/tool and make sure it's safe", "is X trademarked?", or any worry about name collisions, brand confusion, or SEO/discoverability. It searches for exact matches, similar or confusable names, and same-scope competitors, surfaces trademark and prior-art signals, flags generic or overloaded terms that are hard to own, and gives a clear collision-risk verdict. It also includes an optional step to derive a clean slug/handle and check domain and social-media handle availability. Trigger even when the user never says "validate" — any naming-plus-availability concern qualifies.
---

# Name Validation

Help someone decide whether a proposed name — for a project, product, company, app, code library, or brand — is safe and smart to use, by finding out who else already uses it (or something close to it) and how much that overlaps with what the user is building. The deliverable is an evidence-backed verdict, not a guess: a clear read on collision risk, how distinctive the name is, and (optionally) whether the matching domain and social handles are free.

The point is to avoid the expensive mistake of committing to a name that's already taken — legally, commercially, or just practically (every handle gone, or the word so generic nobody can own it). A name can be technically "available" and still be a bad choice if three unrelated companies already use it and the search results are a mess.

## How to think about "is this name taken"

"Claimed" is not one thing. Keep these senses separate, because they carry very different risk:

1. **Legal / trademark** — someone holds a registered mark for the name in a relevant class and territory. Strongest claim; using it can mean real legal exposure.
2. **Active commercial use** — a live company or product uses the name even without a registration. Creates brand-confusion risk, especially in the same space.
3. **Same name, different scope** — someone uses it in an unrelated field. Lower confusion risk, but still blocks the .com / handles and muddies search results.
4. **Similar, not identical** — a confusably close name (sound-alike, look-alike, one letter off). Confusion turns on similarity, not just exact matches, so these matter.
5. **Generic or overloaded** — the name is an ordinary word or a common technical term used everywhere. Nobody "owns" it, but it's hard to defend and hard to find.

**Scope overlap is the crux.** The same exact name is critical when a competitor in the same space uses it, and often a non-issue when it's a bakery on the other side of the world. Judge every hit by *what they do* relative to what the user is building — not just whether the string matches.

Two habits to hold throughout: **cite what you find** (link the company, the registry entry, the repo) so the user can verify, and **stay calibrated** — you're presenting evidence and a reasoned risk read, not certifying a name as free. Say what you checked and what you couldn't.

## Step 0 — Frame the check first

A search is only as good as its framing, and severity can't be judged without scope. Before searching, pin these down — infer what you reasonably can from the conversation, and ask only for what you genuinely can't:

- **The name** and any **variant spellings** worth checking.
- **What it is and its category/scope.** "A spec-driven SDLC framework / CLI" lands very differently from "a fintech app" or "a coffee brand." This drives both where you search and how you score collisions.
- **Form factor**, because it changes which sources matter:
  - *Software library / CLI / framework / repo* → package registries + GitHub are primary (a taken npm or PyPI name is effectively claimed for that ecosystem).
  - *Startup / company / commercial product* → trademark + company databases + app stores.
  - *Consumer brand* → domains, social handles, app stores.
- **Target market / jurisdiction.** Global, or a specific country/region? This selects which trademark offices and social platforms actually matter, and whether to check the name in another language.
- **How serious / commercial** it is. A weekend tool needs a lighter touch than a name you'll fundraise on. For anything materially commercial, plan to recommend formal legal clearance at the end.

If form factor or scope is genuinely unclear and would change the answer, ask one focused question rather than guessing.

## The workflow

Use `web_search` and `web_fetch` liberally — this is a research task, so run many targeted searches rather than one broad one, and search each candidate source separately. For the concrete source lists, query patterns, and similar-name generation rules, read `references/search-strategy.md`.

1. **Exact-name prior art.** Search the name in quotes, the name plus its category, and the name plus intent words (startup, app, tool, company, library). Hit the sources that match the form factor (registries, GitHub, app stores, Crunchbase/LinkedIn, etc.). For each hit, capture: who they are, what they do, how active/prominent, and the scope overlap.
2. **Similar / confusable names.** Generate the strongest spelling, phonetic, spacing, and affix variants, and search the top few. Same-scope near-matches are the ones to worry about.
3. **Trademark signal.** Search the relevant trademark databases (WIPO globally, plus national offices for the target market) and a plain `name + trademark` web search. Treat this as a *signal*, and be explicit that it is not legal clearance — a registration in a relevant class is a red flag worth surfacing, and for serious commercial use an attorney should run a formal class-specific search.
4. **Distinctiveness / overload check.** Is the name a common dictionary word, a widely-used technical term, or shared by many unrelated entities (a long Wikipedia disambiguation page, many businesses)? If so, flag the discoverability/SEO problem and how hard it is to own, and suggest distinguishing it (a distinctive prefix/suffix or coined element).
5. **Synthesize the verdict** (see Output below).

## Optional Step 6 — slug/handle, domain, and social availability

Run this when the name clears the collision check, or whenever the user explicitly asks about handles, domains, or "is the .com free." It answers a different question — not "can I legally/safely use this name" but "can I actually get the digital real estate to build a brand on it." Read `references/handle-availability.md` for the slug rules, the per-audience platform list, the checking methods, and the caveats. Summarize the result as a small availability matrix and call out the best handle that's consistent across the platforms that matter.

## Output

Lead with the verdict, then the evidence. Present it as structured Markdown — inline for a quick check, or saved as a `.md` report when the check is thorough or the user wants a record (offer this). Use this shape:

```markdown
# Name check: [proposed name]

**Verdict:** [Clear / Proceed with caution / High risk] — [one-line reason]

## Collision risk: [Clear / Caution / High]
Findings, most severe first:
- **Same name, same scope:** [entity — what they do — link] (critical)
- **Same name, different scope:** [...] (moderate — blocks domain/handles, SEO noise)
- **Similar names:** [...] (watch)
- **Trademark signal:** [registry hits + class/territory, or "none surfaced"] — not legal clearance

## Distinctiveness: [Distinctive / Descriptive / Generic or overloaded]
[Why — e.g. common word, crowded term — and a distinguishing suggestion if weak]

## Digital availability   [include only if Step 6 ran]
| Asset | Handle / Domain | Status |
|---|---|---|
| .com | name.com | [available / taken / parked] |
| GitHub org | /name | [...] |
| X | @name | [...] |
[best consistent handle: ...]

## Recommendation
[Proceed / proceed with modifications / avoid] + concrete next steps:
- [e.g. secure name.com + GitHub org now]
- [e.g. run formal trademark clearance in the relevant class before launch]
- [e.g. compound the name to disambiguate from X]

## Sources
[links checked]
```

Adapt the sections to what you actually found — drop empty ones, don't pad. The risk levels mean: **Clear** = no meaningful collisions in scope; **Caution** = same-scope similar names, the same name in an adjacent space, a trademark worth a closer look, or a weakly distinctive term — usable with care or a tweak; **High risk** = the exact name live in the same/overlapping scope, a live mark in a relevant class, or all the key digital real estate gone.

## Honesty and limits

Be straight about the boundaries, so the user calibrates correctly:

- **Best-effort, not exhaustive.** Search results can be stale or incomplete, and some trademark / registry / social / registrar sites block automated access or hide behind JavaScript. When a source can't be reached, say so and point the user to the canonical checker (the official trademark office, a domain registrar, the platform's signup page) rather than inventing a result.
- **Not legal advice.** A clean search is not a trademark clearance. For anything you'd fundraise or build a business on, recommend a professional clearance search in the relevant classes and territory.
- **Availability moves fast.** Domains and handles get taken daily; treat the snapshot as indicative and tell the user to grab what matters quickly. And never recommend squatting on a name that's clearly someone else's established mark.
