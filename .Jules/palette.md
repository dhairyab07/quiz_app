## 2025-05-14 - Initial Accessibility Audit
**Learning:** The app has a strong visual identity but lacks basic accessibility features like ARIA labels for icon-only buttons and clear focus indicators for keyboard navigation.
**Action:** Implement ARIA labels, expanded states, and focus-visible styles to make the premium experience accessible to everyone.

## 2025-05-15 - Quiz Keyboard Navigation
**Learning:** Adding global keyboard shortcuts (like Enter for navigation) can cause double-triggering when focus is explicitly moved to a button that already handles that key natively.
**Action:** Use `e.preventDefault()` in global key listeners and handle actions explicitly, or rely solely on focus management if standard button behavior suffices.

## 2025-05-16 - ARIA Announcer for Quiz Flow
**Learning:** In highly visual single-page applications, sighted users get immediate feedback from animations and color changes, but screen reader users are often left in the dark. An ARIA live region ("announcer") is essential for communicating state changes like new questions, correctness feedback, and final results. Using a `setTimeout` to clear and then set the announcer text ensures that even identical consecutive messages (like "Correct!") are reliably re-announced.
**Action:** Always implement a central `announce()` helper and an `aria-live` region when building interactive, dynamic UIs to ensure parity for assistive technology users.
