# Practice page fixes (2026-12-17, commit d798649)

## Fixes
1. Native WebView2 autofill/recommend dropdown over the answer input — render() now sets autocomplete=off, autocapitalize=off, spellcheck=false on every input/textarea/form after each render.
2. Trashed exercises still visible under "Tất cả" tab — filter now excludes status='trash' from "all"; trash cards only under the trash tab. Verified live: trash tab shows exactly 1 card (the trashed IELTS cơ bản), "Tất cả" paginates 19 live cards.
3. Exercise grid had no pagination — now 9 cards/page (3x3) with pager ‹1 2 3› (state.practicePage, action practice-page), page resets on status/level filter change. Reports lists keep 5/page pagers from previous fix.

## UIA automation lessons
- HTML <button> in WebView2 exposes TogglePattern (not InvokePattern); anchors expose InvokePattern. Mouse_event clicks often don't reach the WebView unless the window is foreground (SetForegroundWindow first still flaky) — prefer Invoke/Toggle patterns.
- Verify state via nav-link active class / card counts, not MainWindowTitle (stale "Dashboard").
