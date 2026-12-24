/* createdAt: 2026-12-24 | createdBy: Mistral Vibe | updatedAt: 2026-12-24 | updatedBy: Mistral Vibe */

# Vocab save guard false-positive fix (2026-12-24)

Commit 9934569. `saveVocabIfNew` (src/app.js) used `lookup_word` to detect duplicates —
but `lookup_word` is the dictionary/translation lookup and returns `result_text` for ANY
known word, so the guard always false-positive: app always showed "Từ này đã có trong danh
sách từ vựng" and never saved new words (popup + all save flows sharing the guard).

Fix: check `search_vocab_cmd` (personal `vocab` table) with exact headword match, same
pattern as `recordAnswerForWord`. Other `lookup_word` uses (lines ~4408, ~3084 rich card)
are display-only and correct. Build green.

Lesson: when adding a "does this exist?" guard, verify WHICH command/table it queries —
a dictionary lookup command is not a study-list existence check.
