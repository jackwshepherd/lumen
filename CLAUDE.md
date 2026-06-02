# Lumen — CLAUDE.md

Lumen is a structured guide to AI for practising lawyers, built from Jack Shepherd's dictations and curated articles. The intended reader is a lawyer who feels overwhelmed by AI — returning from leave, or simply hasn't had time to get to grips with it. The tone is direct, practical, and reassuring: not a technology sales pitch.

---

## Directory structure

```
sources/
  dictations/     Raw transcripts from voice dictations (immutable — never edit)
  articles/       Saved articles and web clips (immutable — never edit)
content/          Published wiki pages (LLM-maintained, deployed to the site)
  index.md        Home page / reading guide
  log.md          Append-only ingest record (not published)
```

Only `content/` is published. `sources/` never appears on the site.

---

## Session protocol

Every session follows this sequence:

1. **Orient** — Read `content/log.md` and `content/index.md`.
2. **Scan for new sources** — Check `sources/dictations/` and `sources/articles/` for files not recorded in `log.md`.
3. **Process new sources** — For each new source, update or create pages in `content/` (see rules below).
4. **Update index** — Keep `content/index.md` current: one-line description per page, logical reading order.
5. **Append to log** — Record what was ingested and what changed. Format: `## [YYYY-MM-DD] <type> | <filename> → <what changed>`.

---

## Processing rules

### Dictations

Dictations are informal, stream-of-consciousness, and may be repetitive or contradictory. Treat them as raw material, not as final copy.

- Extract the **core claims and observations** — discard filler, repetition, and tangents.
- Identify which `content/` page the material belongs to. If no page exists yet, create one.
- Write in a clear, authoritative, non-jargon voice. The reader is an intelligent adult who is not a technologist.
- **Preserve Jack's perspective** — these are his views, not Wikipedia summaries. Write in a third-person voice that attributes opinions to "practitioners" or "the author" rather than claiming universal truth.
- Flag any claim that seems worth checking with a `> ⚠️ check:` blockquote.

### Articles

- Extract the **key insight or finding** relevant to lawyers. Do not summarise the full article.
- Synthesise with existing page content rather than appending a new section.
- Cite the source inline: `([Author, Publication, Year](url))`.

---

## Content pages

Each page in `content/` covers a single topic. Target length: 400–800 words. Structure:

```
---
title: "Page Title"
---

# Page Title

**One-sentence summary of the page's main point.**

## [Section]
...

## [Section]
...

---
*Sources: list of dictations/articles that contributed to this page*
```

### Target topics (build these out as sources arrive)

Start with the topics that matter most to a lawyer returning to practice:

- **What AI can actually do** — capabilities, limitations, where it fails
- **Using AI as a research tool** — how to use it well, how not to get burned
- **AI in document drafting** — what it's good for, what it's not
- **How law firms are deploying AI** — the vendor landscape, what's real vs hype
- **Practical AI habits** — daily/weekly practices for staying informed without being overwhelmed
- **What to ignore** — how to filter AI news noise
- **The bigger picture** — where this is going, what it means for legal careers

---

## Index format (`content/index.md`)

```markdown
---
title: "Lumen — AI for Lawyers"
---

# Lumen

A practical guide to AI for practising lawyers. Written for people who want to get up to speed without the hype.

## Reading guide

Read in this order if you're starting from scratch:

1. [What AI Can Actually Do](what-ai-can-actually-do.md)
2. ...

## All pages

| Page | Summary |
|------|---------|
| [Title](file.md) | One line |
```

---

## Tone guidelines

- **Practitioner voice, not tech enthusiast voice.** The reader is a lawyer. They are busy, sceptical, and have seen plenty of technology trends come and go. Earn their trust.
- **Concrete over abstract.** Prefer specific examples over general principles. "A model confidently cited a case that doesn't exist" beats "models can hallucinate."
- **No jargon without explanation.** Define terms when first used: *large language model (LLM)*, *hallucination*, *prompt*.
- **Honest about uncertainty.** Don't overstate what AI can do. The reader will spot it.
- **Short paragraphs.** Lawyers read for speed.
