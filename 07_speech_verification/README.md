# Speech Verification

## The Problem

German non-fiction books frequently quote speeches by international politicians. The German text quotes from the German translation of the speech. When the book is translated into English, you cannot simply translate the German quote back into English — you must find the **original English version** of the speech (or the **canonical English translation** if the speech was in Russian, French, etc.).

Back-translating a speech produces a paraphrase, not a quotation. If Putin said "the greatest geopolitical catastrophe of the century" and the German text quotes "die größte geopolitische Katastrophe des Jahrhunderts," the English translation must use the canonical English version from the Kremlin's official transcript, not a fresh translation from German.

## When Speech Verification Is Required

1. **Speeches originally given in English** — Find the original transcript
2. **Speeches given in other languages with official English translations** — Find the official translation
3. **Speeches quoted in published English-language books** — Use the published translation
4. **Informal remarks or conversations** — May be translated freely (no canonical version exists)

## Where to Find Canonical Versions

| Speaker | Source |
|---------|--------|
| Putin (all speeches) | kremlin.ru — official English transcripts |
| US Presidents | whitehouse.gov archives |
| US Secretaries of State | state.gov archives; published memoirs |
| NATO | nato.int — official communiqués and declarations |
| UN Secretary-General | un.org — official transcripts |
| EU leaders | consilium.europa.eu |
| German government | bundesregierung.de — sometimes has English versions |
| Published memoirs | Published books (Rice's *No Higher Honor*, Burns's *The Back Channel*, Gates's *Duty*) |

## How to Handle It in the Pipeline

### During Editing
1. **Flag** all quoted speeches from political figures
2. **Do not alter** the quote — leave it as translated
3. **Add a speech verification flag** in the changelog: `[SPEECH FLAG: Verify against kremlin.ru]`

### During Verification (Post-Edit)
1. Collect all flagged quotes
2. Look up canonical English versions
3. Replace the back-translation with the canonical version
4. If no canonical version is found, note this in the query log

### Query Format for Publisher
```
SPEECH QUERY: Putin's Munich Security Conference speech (Feb 10, 2007)
Current English: "[back-translated text]"
Source for verification: Kremlin.ru official English transcript
Action needed: Replace with canonical English version or confirm this translation
```

## Priority Speeches (Common in German Political Non-Fiction)

### Putin
1. Bundestag speech (Sept 25, 2001)
2. Munich Security Conference speech (Feb 10, 2007)
3. "Greatest geopolitical catastrophe" — annual address (April 25, 2005)
4. Crimea annexation speech (March 18, 2014)
5. FSB Day speech — "advance team" (Dec 1999)
6. "Comrade Wolf" — Federal Assembly address (2006)
7. "mochit v sortire" (Chechnya, 1999) — Reuters/AP canonical translations

### US Officials
8. Burns — "NYET MEANS NYET" cable (Feb 2008) — WikiLeaks Cable 08MOSCOW265
9. Burns — *The Back Channel* (2019) quotes
10. Rice — *No Higher Honor* (2011) quotes
11. Gates — Munich reply + *Duty* memoir quotes

### NATO/International
12. Bucharest Summit Declaration Point 23 (April 2008) — nato.int
13. Trump-Zelensky phone call (July 2019) — White House release
14. Macron-Putin phone call (Feb 20, 2022) — Elysée released transcript
15. Guterres appeal to Putin (Feb 24, 2022) — UN transcript
16. Scholz Zeitenwende speech (Feb 27, 2022) — German govt English version

## The "mochit v sortire" Example

Putin's crude remark about Chechen militants (1999) is a perfect case study:

- **Russian**: "мочить в сортире"
- **German text**: "Wenn nötig, werden wir sie auch auf dem Klo umlegen"
- **English back-translation**: "If necessary, we'll kill them in the toilet"
- **Canonical English** (Reuters/AP): **"If necessary, we'll kill them in the shithouse"** or **"waste them in the outhouse"**

The canonical English version is coarser and more accurate. A back-translation from German sanitizes it.
