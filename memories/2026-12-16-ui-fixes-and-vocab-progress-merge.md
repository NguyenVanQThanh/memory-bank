# 2026-12-16 — Exercise Engine v2, Lazy Learn UI v3, SVG Icon Fixes & Unified Vocabulary/Progress

## 1. Context (Exercise Engine v2 & Lazy Learn UI v3)
- Added migrations `0004_exercise_engine.sql` and `0005_review_fixes.sql` for SRS `vocab_progress` (levels L1–L5, points, correct/wrong counts, `last_reviewed`), scheduled exercise batch generation, and IELTS band target configuration (`5.0`–`8.0`).
- Implemented multi-question exercise & IELTS session flows (`guide → question → feedback → results`) with AI hints/explanations, VI→EN auto-detection in `popup.html` and `#translate`, `save_screenshot_cmd` (`html2canvas` → PNG), and `En`/`Vi` language toggle.

## 2. UI Fixes (2026-12-16)
- **Inline SVG Icons for Non-Subset Symbols (`src/data.js`, `index.html`, `src/styles.css`)**:
  - `src/styles.css` embeds a static 4.6 KB `"Material Symbols Rounded"` subset (~17 ligatures). Icons outside that subset (`menu_open`/`menu`, `delete`, `trending_up`, `lightbulb`, `psychology`, `schedule`, `timer`, `quiz`, `play_arrow`, `replay`, `photo_camera`, `check_circle`, `percent`, `emoji_events`, `auto_awesome`) previously rendered as clipped fallback letters (`M`, `D`, etc.).
  - Added `SVG_ICONS` (`24x24` `currentColor` stroke SVGs) in `src/data.js`, updated `icon()` to render `<svg class="icon">` when matched, updated `#sidebar-toggle` in `index.html` + `src/styles.css` (`panel_close` / `panel_open` without inline style overrides), and added `svg.icon` sizing rules.
- **Delete Icon Button & Async Confirm Dialog (`src/app.js`, `src/data.js`, `src/styles.css`)**:
  - Replaced `delete` with `trash` SVG icon button using `.danger-ghost` hover styling.
  - Removed the broken synchronous `window.confirm` override (which returned a truthy `Promise`) and switched `delete-vocab` and `delete-topic` handlers to `await confirmDialog(...)`.
- **IELTS "Band mục tiêu" Alignment (`src/app.js`, `src/styles.css`)**:
  - Added `.row.align-end` with `44px` height controls so `Band IELTS`, `Kỹ năng`, and `Tạo đề mới ở band này` align flush on the bottom baseline, and hid empty `#ielts-gen-msg` / `#exercise-config-msg` / `#exercise-feedback` elements.

## 3. Unified Vocabulary & SRS Progress Module (`src/app.js`, `src/data.js`)
- Merged the standalone `progress` route into `vocabulary` ("Từ vựng & Tiến trình").
- Added the 3-card SRS summary strip (`Tổng số từ`, `Cấp trung bình`, `Số từ theo cấp` L1–L5), level filter pills (`Tất cả`, `L1`–`L5`), sort pills (`Mới lưu`, `Cấp độ`, `Điểm`), and per-word review metadata (`Đúng / Sai / Lần ôn cuối`) inside `dbWordList`.
- Removed `progress` from `routes`, `views`, and sidebar navigation; added `#progress` → `vocabulary` hash redirect.

## 4. Verification
- `npm run build` (`vite build`): passed (355ms).
- `cargo test --workspace`: 12/12 passed (8 unit + 4 smoke).
- `cargo build --release -p translation-app`: built cleanly and launched persistently (`translation-app.exe`).
