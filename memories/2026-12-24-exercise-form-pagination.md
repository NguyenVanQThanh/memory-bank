/* createdAt: 2026-12-24 | createdBy: Mistral Vibe | updatedAt: 2026-12-24 | updatedBy: Mistral Vibe */

# DB multi-question form pagination (2026-12-24)

Commit 6640894. The IELTS reading/listening DB player (renderExerciseQuestionsForm)
rendered ALL questions at once → over-long scrolling form (user screenshot).

Fix: questions split into pages of DB_FORM_PAGE_SIZE = 3 with prev/next buttons
(data-action db-form-prev/db-form-next) + "Trang x/y" indicator. All pages stay in
the DOM (hidden) so FormData still submits every answer and typed values survive
page switches without re-render (showDbFormPage toggles hidden + syncs
state.dbFormPage). `required` removed from q inputs — a required control on a
hidden page blocks submit with a non-focusable validation error; the multi submit
handler now validates manually: first unanswered question → jump to its page +
feedback message + reset the double-submit guard so the user can resubmit.
state.dbFormPage resets on open-db-exercise. CSS: .form-pager in styles.css.

Verified: node --check + vite build green; tauri build running for exe rebuild.
