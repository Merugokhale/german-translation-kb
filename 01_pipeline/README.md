# The Editing Pipeline

## Why Order Matters

The single biggest lesson from editing *Das Versagen*: **the order in which you do things determines the quality of the output.** The original Editrix pipeline ran a single-pass LLM edit over the entire text. It produced 237 edits across 110,000 words — about 0.2% touch rate. The swarm approach produced 1,200+ edits — a 5x improvement — because it separated mechanical fixes from editorial judgment and processed them in the right order.

## The Two-Phase Architecture

### Phase 1: Mechanical Preprocessing (No LLM Required)

These are find-and-replace operations that have **known correct answers**. They should be done programmatically before any LLM touches the text.

1. **Name transliteration fixes** — See `03_transliteration/`
   - German→English for Russian names (Gorbatschow → Gorbachev)
   - German→English for Ukrainian names (Selenskyj → Zelensky)
   - Standardize within the text (pick one spelling, apply everywhere)

2. **Abbreviation corrections**
   - SWR → SVR (Russian foreign intelligence — German abbreviation vs English)
   - Other German abbreviations that shouldn't survive into English

3. **Term standardization**
   - "war of extermination" → "war of annihilation" (for Vernichtungskrieg)
   - "GULag" → "gulag" (lowercase)
   - See `06_political_terms/`

4. **Russian phrase transliteration**
   - "Moschem powtorit" → "Mozhem povtorit"
   - "Lisch ne bylo by wojny" → "Lish' ne bylo by voyny"
   - See `03_transliteration/russian_phrases.md`

### Phase 2: Editorial Judgment (LLM Required)

These require context, prose sense, and cross-referencing. They must be done by an agent (or human editor) reading the full text.

1. **Em dash insertion** — Replacing comma-offset parentheticals with em dashes where appropriate
2. **Translator's notes** — Adding bracketed explanations for German-specific references
3. **Section heading standardization** — Matching the German original's structure, Title Case
4. **Number spelling** — One through one hundred per Chicago
5. **Prose quality** — Active voice, word choice precision, varied sentence structure
6. **German fidelity verification** — Cross-referencing against the source text
7. **Speech flagging** — Identifying quoted speeches that need canonical verification

## The Full Pipeline

```
INPUT
├── Source text (German original)
├── Raw translation (English)
├── Approved sample edit (if available)
└── Publisher comments/instructions (if available)

STEP 1: VALIDATION
├── Language detection on both texts
├── Word count comparison (flag >20% difference)
├── File identity check (first 500 words match expected project)
└── FAIL FAST if wrong files

STEP 2: EXTRACT PUBLISHER COMMENTS
├── Parse .docx for Word comments
├── Convert comments to editorial rules
└── Add to style guide

STEP 3: ANALYZE APPROVED SAMPLE (if provided)
├── Compare sample vs raw translation (same chapter)
├── Extract all editorial patterns
├── Calculate edit density (edits per 1,000 words)
└── Produce style guide

STEP 4: BUILD TERMINOLOGY LIST
├── 5 parallel agents, each specializing in a domain:
│   ├── German government institutions & titles
│   ├── Russian/foreign institutions & titles
│   ├── Proper nouns & transliterations
│   ├── Political concepts & recurring terms
│   └── Politician speeches requiring verification
├── Cross-reference German original against English translation
├── Identify inconsistencies
└── Produce master terminology list

STEP 5: MECHANICAL PREPROCESSING
├── Apply all name transliteration fixes (regex)
├── Apply all term standardizations (regex)
├── Apply abbreviation corrections (context-aware regex)
└── Output: preprocessed text

STEP 6: CHAPTER-BY-CHAPTER EDITING (parallel agents)
├── Each agent receives:
│   ├── Preprocessed English chapter
│   ├── Corresponding German chapter
│   ├── Style guide
│   └── Terminology list
├── Each agent produces:
│   ├── Edited chapter text
│   └── Changelog with queries
└── Run 4 chapters in parallel per batch

STEP 7: ASSEMBLY & VERIFICATION
├── Combine all chapters
├── Update table of contents
├── Verify terminology consistency across full text
├── Run final quality checks (no remaining German forms)
└── Produce editorial report

STEP 8: SPEECH VERIFICATION (if applicable)
├── Extract all flagged quotes
├── Attempt to verify against canonical sources
└── Produce verification report

STEP 9: DELIVERY
├── Generate clean .docx
├── Generate tracked changes .docx (compare original vs edited)
├── Generate delivery manifest with SHA-256 hashes
└── Package for client
```

## What the Pipeline Got Wrong Before (Lessons Learned)

| Problem | Root Cause | Fix |
|---------|-----------|-----|
| Wrong book edited | No file validation step | Add Step 1 |
| 237 edits (too light) | Single-pass, no style anchor | Add Step 3 (approved sample) |
| Broken terminology list | Extracted from English only, not cross-referenced | Add Step 4 (parallel agents, both languages) |
| No fidelity checking | No German cross-reference | Add to Step 6 |
| No speech verification | Step didn't exist | Add Step 8 |
| No translator's notes | Not in the style guide | Add to Step 3 + 6 |
| Sequential processing | One chapter at a time | Parallelize Step 6 |
