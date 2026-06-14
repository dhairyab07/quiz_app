## 2025-05-14 - Initial Accessibility Audit
**Learning:** The app has a strong visual identity but lacks basic accessibility features like ARIA labels for icon-only buttons and clear focus indicators for keyboard navigation.
**Action:** Implement ARIA labels, expanded states, and focus-visible styles to make the premium experience accessible to everyone.

## 2025-05-15 - Quiz Keyboard Navigation
**Learning:** Adding global keyboard shortcuts (like Enter for navigation) can cause double-triggering when focus is explicitly moved to a button that already handles that key natively.
**Action:** Use `e.preventDefault()` in global key listeners and handle actions explicitly, or rely solely on focus management if standard button behavior suffices.

## 2025-05-16 - ARIA Live Regions for Quiz Feedback
**Learning:** In fast-paced Single Page Applications like quizzes, screen reader users often miss state changes (new questions, correct/incorrect feedback) because focus management alone doesn't vocalize content updates. A central ARIA live region ensures these critical updates are narrated.
**Action:** Use a central `announce(message)` function that clears and resets the `textContent` of an `aria-live="polite"` element with a small delay to ensure reliable vocalization of consecutive or identical updates.
