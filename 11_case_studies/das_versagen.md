# Case Study: Das Versagen (The Failure)

**Book**: *Das Versagen* by Katja Gloger & Georg Mascolo
**Genre**: Investigative non-fiction — the failure of Germany's Russia policy
**Publisher**: ibidem-Verlag (Christian Schon / Christoph Ohlwarther)
**Original language**: German (97,844 words)
**Translation**: English (110,135 words)
**Style**: American English, Chicago Manual of Style
**Date**: February 2026

## What Went Wrong (Pipeline Round 1)

1. **Wrong book in the editor pack** — The pipeline edited a Chinese WWII monograph instead of Das Versagen. No file validation step caught this.
2. **Broken terminology extraction** — Extracted random English words instead of German→English term pairs. Root cause: only read the English text.
3. **Too-light edit** — 237 edits across 110,000 words (0.2% touch rate). The approved sample chapter required dozens of changes per page.
4. **No German cross-reference** — Multiple factual errors survived.
5. **No speech verification** — Political quotes were back-translated from German instead of sourced from canonical English.

## What the Swarm Got Right (Round 2)

### Architecture
- **5 conceptual agents**: Editor, German Fidelity Checker, Terminology Enforcer, Speech Verifier, Note-Taker
- **Two-phase processing**: Mechanical preprocessing (regex) → Editorial judgment (LLM)
- **Parallel chapter processing**: 4 chapters simultaneously per batch
- **Approved sample as style anchor**: Every agent matched the approved Chapter 1 style

### Results
| Metric | Round 1 | Round 2 |
|--------|---------|---------|
| Total edits | 237 | ~1,200+ |
| Factual errors caught | 0 | 6 |
| Terminology items | 180 (broken) | ~200 (verified) |
| Translator's notes | 0 | ~60+ |
| Speech flags | 0 | 20+ |
| Publisher queries | 0 | ~35 |
| Names restored from German | 0 | ~30+ |

### Factual Errors Caught
1. "joining the EU" → "joining NATO" (Ch 7: Bucharest summit context)
2. "Strategic Arms Reduction Treaty (START)" → "Anti-Ballistic Missile Treaty (ABM)" (Ch 17)
3. Javelin missiles: "anti-aircraft" → "anti-tank" (Ch 13 — error in German original)
4. Invasion time: "6 p.m." → "six o'clock in the morning" (Ch 17)
5. US nomenclature for German ministries (Ch 14)
6. "European Court of Justice" → "European Court of Human Rights" (Ch 5)

### Key Editorial Decisions (from Publisher Comments)
- English transliteration preferred over German for Russian names
- "Inhumane" not "inhuman" (cruel, not non-human)
- Always add brief explanations for German references unfamiliar to English readers
- Don't insert speculative content where blanks exist in the original
- "gulag" in lowercase
- Section headings should match German structure
- AE, not BE

## Lessons for the Translation Agent

1. **File validation is P0** — A 10-line check would have caught the wrong-book disaster
2. **Terminology extraction must read both languages** — Not just the target
3. **Approved samples are the best style guide** — More reliable than written rules
4. **Two-phase processing is mandatory** — Regex for mechanics, LLM for judgment
5. **German fidelity checking is non-negotiable** — 6 factual errors in a professional translation
6. **Parallel processing cuts time dramatically** — 4x chapters per batch
7. **.docx comments are editorial gold** — Extract and convert to rules
8. **The index is always wrong** — Check it separately
