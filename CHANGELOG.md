## 0.1.5

- Added Ukrainian support
- Fixed hyphenation of hard-hyphenated compound words (e.g. "Familien-Rezepte") passed to `hyphenateWord`/`hyphenateWordToList`: each sub-word is now hyphenated independently around the hard hyphen, instead of treating the whole compound as one token

## 0.1.4

- Fixed typo in Italian

## 0.1.3

- Added multiple languages
- Now we consider soft hyphenations when hyphenating

## 0.1.2

- Added Danish support

## 0.1.1

- Fixed an incorrect resource path causing a crash

## 0.1.0

- Migrated to null safety

## 0.0.3

- Fix 'Unable to load asset: packages/hyphenate_patterns/hyph-de-1996.tex'

## 0.0.2

- Fix 'Unable to load asset: hyphenate_patterns/hyph-de-1996.tex'

## 0.0.1

- Initial
