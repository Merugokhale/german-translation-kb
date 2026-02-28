# German Fidelity Checking

## Why This Is Non-Negotiable

A fluent English sentence can be completely wrong. The translation agent's current pipeline does not cross-reference the English text against the German original paragraph-by-paragraph. This is the most critical gap.

From *Das Versagen*, examples of errors caught only by reading the German:

1. **"joining the EU" should have been "joining NATO"** — The Bucharest summit was about NATO membership, not EU membership. The translator confused the two. The English read fluently. Only the German original revealed the error.

2. **"Strategic Arms Reduction Treaty (START)" should have been "Anti-Ballistic Missile Treaty (ABM)"** — Entirely different treaties. The translation was fluent but factually wrong.

3. **"anti-aircraft missiles" should have been "anti-tank missiles"** — Javelins are anti-tank weapons. This error was in the German original itself, but a cross-reference against known facts would catch it.

4. **"6 p.m." should have been "six o'clock in the morning"** — The Russian invasion of Ukraine began at dawn, not in the evening.

5. **"Department of Transportation" should have been "Federal Ministry of Transport"** — The translator used US government nomenclature for German ministries.

6. **"European Court of Justice" should have been "European Court of Human Rights"** — Different courts with different jurisdictions.

## How to Do Fidelity Checking

### Paragraph-by-Paragraph Method
For each paragraph in the English:
1. Read the English
2. Read the corresponding German
3. Ask: Does the English say the same thing?
4. Focus on: names, numbers, institutions, causation, attribution

### Red Flag Triggers
Read the German carefully when the English:
- Names an institution (the translator may have used the wrong English name)
- Attributes a quote to someone (attribution may be wrong)
- Describes a sequence of events (order may be shuffled)
- Uses a number or date (transcription errors are common)
- Describes a legal or political process (the translator may not understand the system)
- Has an empty space, orphan possessive, or garbled text (preprocessing artifact — restore from German)

### Preprocessing Artifacts to Watch For
When .docx files are converted to .txt for processing, common artifacts include:
- **Empty parentheses**: "( )" — usually a name or abbreviation that was stripped
- **Orphan possessives**: "'s foreign minister" — a name was stripped before the possessive
- **Dangling commas**: ", then chancellor, said" — a name is missing
- **Missing subjects**: "decided that PfP..." — who decided?

In every case, check the German original to restore the missing content.

## The Agent's Current Gap

The translation agent (`src/consistency_checker.py`) checks:
- Terminology consistency
- Proper noun consistency
- Register consistency
- Style consistency

It does NOT check:
- **Factual accuracy** against the source text
- **Completeness** (missing sentences/clauses)
- **Correct attribution** of quotes
- **Institutional name accuracy**
- **Temporal accuracy** (dates, times, sequences)

## Recommended Architecture

Add a `FidelityChecker` agent that:
1. Takes paired paragraphs (German + English)
2. Checks for meaning preservation
3. Flags: omissions, additions, distortions, factual errors
4. Returns: list of issues with severity (critical/minor/query)

This should run as part of the chapter editing step, not as a post-processing check.
