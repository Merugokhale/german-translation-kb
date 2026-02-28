# German-to-English Translation Editing Knowledge Base

A structured knowledge base for editing manuscripts translated from German to English. Built from real editorial experience on investigative non-fiction, political history, and literary translations.

This repository is the companion knowledge layer for the [Editrix translation agent](https://github.com/Merugokhale/translation-agent). While the agent handles the mechanics of translation and editing, this knowledge base captures the **editorial judgment** — the thousands of decisions a professional editor makes that can't be reduced to find-and-replace.

## What This Is

When you edit a German-to-English translation, you're not just fixing grammar. You're navigating:

- **Two transliteration systems** (German and English) for Russian, Ukrainian, and other names
- **Institutional terminology** that has no direct English equivalent (Kanzleramt, Verfassungsschutz, Ministerpräsident)
- **Political vocabulary** with precise connotations (Aufarbeitung, Zeitenwende, Ostpolitik)
- **Quoted speeches** that may have canonical English translations you must use
- **Cultural references** that English readers won't understand without help
- **A translation that may look fluent but silently distort meaning**

This knowledge base documents all of it.

## Repository Structure

```
01_pipeline/          How to structure the editing process (phases, agents, order of operations)
02_terminology/       How to build and enforce a terminology list from source + target texts
03_transliteration/   Rules for converting German transliterations to English standard
04_style_rules/       American English, Chicago Manual of Style, em dashes, numbers, etc.
05_institutional_names/ German government, Russian government, international organizations
06_political_terms/   Recurring political concepts and their canonical English forms
07_speech_verification/ How to handle quoted political speeches and official documents
08_translator_notes/  When and how to add bracketed explanations for English readers
09_fidelity_checking/ Cross-referencing the English against the German original
10_checklists/        Pre-flight checklists for each editing phase
11_case_studies/      Documented editorial decisions from real projects
12_templates/         Reusable templates for terminology lists, style guides, changelogs
```

## Key Principles

1. **Always read the German original.** A fluent English sentence can still be wrong. Cross-reference.
2. **Mechanical fixes first, judgment calls second.** Regex for transliterations; LLM for prose.
3. **The approved sample is law.** If the client approved a sample chapter, every subsequent chapter must match it.
4. **Build the terminology list before you start editing.** Not after. Not during.
5. **German transliterations of Russian names are not English transliterations.** Gorbatschow ≠ Gorbachev. This is the single most common error class.
6. **When in doubt, query.** Flag it for the author/publisher rather than guessing.

## How This Feeds the Translation Agent

The translation agent at `Merugokhale/translation-agent` uses:
- `translation_guidelines/german_to_english.md` for general DE→EN rules
- `feedback_database/` for learned patterns

This knowledge base extends that with:
- Structured terminology databases (not just free-text guidelines)
- Transliteration lookup tables (mechanical, not LLM-dependent)
- Institutional name mappings (verified, not generated)
- Speech verification protocols (the agent doesn't have this at all)
- A proper two-phase pipeline architecture (preprocessing + editorial judgment)

The goal is to convert this knowledge into structured data that the agent can consume programmatically, reducing reliance on the LLM for decisions that have known correct answers.

## Origin

This knowledge base was built during the editing of *Das Versagen* (The Failure) by Katja Gloger & Georg Mascolo — a 110,000-word investigative non-fiction book about the failure of Germany's Russia policy. The project required:
- 200+ terms standardized
- 14 name transliteration inconsistencies resolved
- 6 factual errors caught by cross-referencing the German original
- 60+ translator's notes added
- 20+ political speeches flagged for canonical verification
- 35+ publisher queries raised

Every document in this repository is grounded in that experience.
