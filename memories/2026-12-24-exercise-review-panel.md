/* createdAt: 2026-12-24 | createdBy: Mistral Vibe | updatedAt: 2026-12-24 | updatedBy: Mistral Vibe */

# Per-question review panel after exercise submit (2026-12-24)

Commit 1dd9b3a. User complaint: after submitting a multi-question DB form
(IELTS player) the app only showed a generic "Kết quả: x/y — AI: ..." line.

Fix: multi submit now renders a "Báo cáo — Xem lại từng câu" panel into
#db-exercise-finish (present in all 4 render branches) listing EVERY question
with: verdict (check icon / "Sai" badge), question text, "Bạn trả lời" vs
"Đáp án đúng", AI judge reason + grade badge (when AI re-graded), and the
static q.explanation. ielts_listening keeps transcript + replay below the
review. Feedback line is now just the score + pointer to the review; toast
shows score for all multi kinds.

Also fixed single-question feedback: appended static p.explanation and stopped
injecting gradeBadgeHtml HTML into textContent (raw tags were displayed).

Verified: node --check + vite build green. Exe rebuild still blocked while
translation-app.exe (PID 22976) runs — rebuild after user closes the app.
