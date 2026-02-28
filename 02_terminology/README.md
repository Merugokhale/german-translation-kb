# Building a Terminology List

## Why This Matters

A terminology list is not optional. It is the first thing you build and the last thing you check. Every inconsistency in the final text — every "Chancellery" that should be "Chancellor's Office" or vice versa — is a failure of terminology management.

The translation agent's current approach: run a consistency checker after translation. This is backwards. **Build the list first. Edit with it. Check against it.**

## How to Build the Terminology List

### Step 1: Identify Domains

For any German non-fiction text, you'll need terminology for:

1. **German government institutions** — Bundestag, Kanzleramt, Auswärtiges Amt, etc.
2. **Foreign institutions** — depending on subject (Russian, EU, NATO, etc.)
3. **Proper nouns** — people, places, organizations
4. **Political/academic concepts** — recurring terms with precise meaning
5. **Quoted material** — speeches, documents, treaties that have official English versions

### Step 2: Extract Terms from Both Languages

This is critical: you must read BOTH the German original and the English translation.

- From the German: extract all Fachbegriffe (technical terms), institutional names, proper nouns, recurring phrases
- From the English: find how each was translated, and whether the translation is consistent

**The agent's mistake**: it only read the English text and extracted random English words. That's not terminology extraction — that's word frequency analysis.

### Step 3: Cross-Reference

For each German term, check:
- How many different ways was it translated?
- Is one translation clearly better?
- Is there a standard English form (for institutions, political terms)?
- Does the translation match the client's preferences?

### Step 4: Resolve Inconsistencies

Categorize each inconsistency:
- **Critical**: Name spellings that vary (Gorbatschow / Gorbachev)
- **Important**: Institutional names with multiple translations (Chancellery / Chancellor's Office)
- **Minor**: Stylistic preferences (war of extermination / war of annihilation)

### Step 5: Produce the Master List

Format: Markdown table with German term, canonical English, and notes.

See `../12_templates/terminology_list_template.md` for the standard format.

## Terminology Categories (German Non-Fiction)

### A. German Government
See `../05_institutional_names/german_government.md`

### B. Foreign Governments/Institutions
See `../05_institutional_names/` (one file per country/organization)

### C. Proper Nouns & Transliterations
See `../03_transliteration/`

### D. Political Concepts
See `../06_political_terms/`

### E. Speeches & Official Documents
See `../07_speech_verification/`

## Anti-Patterns

1. **Extracting terms from only the English text** — You'll get English words, not German→English mappings
2. **Building the list during editing** — You'll introduce inconsistencies in early chapters that you only notice in later ones
3. **Not checking the index** — The index often preserves German transliterations that the body text corrected
4. **Treating all terms equally** — A wrong name spelling is critical; a style preference for "dialogue" vs "dialog" is not
5. **Not involving the client** — Some terminology decisions are publisher preferences, not objective truth
