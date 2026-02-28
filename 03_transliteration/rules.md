# Systematic Transliteration Rules: German → English (for Russian Cyrillic)

## The Two Systems

German and English each have their own conventions for rendering Cyrillic characters in Latin script. When editing a German→English translation, you need to convert from one system to the other.

## Letter-by-Letter Mapping

| Cyrillic | German system | English system | Example |
|----------|-------------|---------------|---------|
| В | W | **V** | Wladimir → **Vladimir** |
| Ж | Sh / Sch | **Zh** | Prigoschin → **Prigozhin** |
| З | S | **Z** | Selenskyj → **Zelensky** |
| Й | J | **Y** | Selenskyj → **Zelensky** |
| Ч | Tsch | **Ch** | Tschernobyl → **Chernobyl** |
| Ш | Sch | **Sh** | Gorbatschow → **Gorbachev** |
| Щ | Schtsch | **Shch** | Schtschekotschichin → **Shchekochikhin** |
| Э | E | **E** | Same |
| Ю | Ju | **Yu** | Julija → **Yulia** |
| Я | Ja | **Ya** | Politkowskaja → **Politkovskaya** |
| Ё | Jo | **Yo** | Fjodor → **Fyodor** |
| Ы | Y | **Y** | Same |
| Ь | (soft sign, often omitted) | **'** (apostrophe) or omitted | Lisch → **Lish'** |

## Common Endings

| Cyrillic ending | German | English |
|----------------|--------|---------|
| -ов | -ow | **-ov** |
| -ев | -ew | **-ev** |
| -ий | -ij | **-y** or **-iy** |
| -ая | -aja | **-aya** |
| -ский | -skij | **-sky** |

## Exceptions and Established Forms

Some names have established English forms that don't follow the rules:
- Tchaikovsky (not Chaykovsky)
- Dostoevsky (not Dostoyevsky)
- Tolstoy (not Tolstoi)
- Yeltsin (not Yeltsyn)

**Always check**: Is there an established English form? If yes, use it. The rules are for names without an established form.

## Practical Application

For mechanical preprocessing:
1. Build a lookup table of all names in the text (see `russian_names.md`)
2. Apply find-and-replace for each name
3. Check the index separately
4. Run a final search for common German patterns (tsch, sch, -ow, -ij) to catch any stragglers
