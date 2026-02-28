# Transliteration: German → English Standard

## The Core Problem

German uses its own transliteration system for Russian, Ukrainian, Arabic, Chinese, and other non-Latin scripts. When a German book is translated into English, **every transliterated name must be converted from the German system to the English system.** This is the single most common error class in German-to-English translation editing.

Examples:
- Gorbatschow → **Gorbachev** (not Gorbachow, not Gorbatchov)
- Selenskyj → **Zelensky** (not Selenskyy, not Zelenskyy)
- Tschernobyl → **Chernobyl**
- Tschechien → **Czechia** (but "Czech Republic" is also acceptable)

## Why This Can't Be Left to the LLM

1. The LLM doesn't reliably know which names are transliterated from Russian vs. which are German names
2. The LLM may "correct" a name to a different-but-also-valid transliteration
3. Consistency requires the same spelling every time — LLMs are stochastic
4. A regex find-and-replace is faster, cheaper, and 100% consistent

## How to Use This Directory

- `russian_names.md` — Lookup table for Russian names (German → English)
- `ukrainian_names.md` — Lookup table for Ukrainian names
- `russian_phrases.md` — Common Russian phrases in German transliteration
- `place_names.md` — Cities, regions, countries
- `rules.md` — The systematic letter-mapping rules (sch→sh, tsch→ch, w→v, j→y, etc.)

## The Systematic Rules

German-to-English transliteration of Russian follows predictable patterns. These are documented in `rules.md`, but the key mappings are:

| German | English | Example (DE → EN) |
|--------|---------|-------------------|
| sch | sh | Gorbatschow → Gorbachev |
| tsch | ch | Tschernobyl → Chernobyl |
| w | v | Wladimir → Vladimir |
| j | y | Jelzin → Yeltsin |
| -ow | -ov | Medwedew → Medvedev |
| -ij | -y | Selenskyj → Zelensky |
| -aja | -aya | Narochnitskaja → Narochnitskaya |
| sh | zh | Prigoschin → Prigozhin |
| s (before vowel) | z | Selenskyj → Zelensky |

**Warning**: These rules are patterns, not absolute laws. Some names have established English forms that don't follow the rules perfectly (e.g., Tchaikovsky, not Chaykovsky). Always check against the established English form.

## The Index Problem

In *Das Versagen*, the body text had mostly correct English transliterations, but the **index** preserved German forms throughout. This is because translators typically focus on the body text and forget to update the index. Always check the index separately.

## Ukrainian vs. Russian Forms

Since 2018, the international standard has shifted to Ukrainian transliterations for Ukrainian places and people:

| Russian form | Ukrainian form (preferred) |
|-------------|--------------------------|
| Kiev | **Kyiv** |
| Kharkov | **Kharkiv** |
| Lugansk | **Luhansk** |
| Donbass | **Donbas** |

Use Ukrainian forms unless quoting a historical source that used the Russian form.
