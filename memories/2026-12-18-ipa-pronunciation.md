# 2026-12-18 — IPA pronunciation for dictionary words

## Data backfill
- wordnet_entries.pronunciation was empty for ~155k/155,287 words (only 35 had IPA).
- New script `scripts/import-ipa.sh`: downloads en_US IPA dict from open-dict-data/ipa-dict (125,927 lines, `word<TAB>/ipa/`, matches existing `/.../` format), streams into a temp table via psql `\copy FROM STDIN`, and UPDATEs wordnet_entries where pronunciation is empty (42,009 rows updated → 42,044/155,287 covered; e.g. rescue = /ˈɹɛskju/).

## UI
- Rich dictionary details: new prominent "Phiên âm (IPA)" section with large monospace `.ipa-big` `/…/`; summary keeps small `.ipa-inline`.
- Vocab lists (dbWordList + progress view): IPA shown as warm-colored monospace `.ipa-inline` span next to pos/translation.

## Verify
- psql: rescue → /ˈɹɛskju/; counts before 35 → after 42,044. vite build green.
