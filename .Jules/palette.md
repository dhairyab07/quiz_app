## 2025-05-14 - ARIA Announcer for Dynamic Quiz Feedback
**Learning:** In single-page quiz applications, screen readers often miss context changes like new questions or correctness feedback because the focus remains within the same container. A visually hidden ARIA announcer (`aria-live="polite"`) provides a reliable way to communicate these transitions.
**Action:** Always implement a central ARIA announcer for dynamic state changes that aren't automatically captured by focus management.

## 2025-05-14 - Critical Utility Class: .sr-only
**Learning:** The `.sr-only` utility is essential for accessibility (hiding elements visually while keeping them for screen readers) but is not always included in custom CSS frameworks or minimal setups. Its absence can lead to "ghost" elements being visible to sighted users.
**Action:** Explicitly verify the existence of `.sr-only` (or equivalent) when implementing accessibility features that require visually hidden elements.

## 2025-05-14 - Syncing JS Animations with CSS
**Learning:** Relying on JavaScript to add/remove CSS classes for animations (like `.shake` for errors) fails silently if the corresponding animation is not defined in the CSS.
**Action:** Audit JavaScript class manipulations against the stylesheet to ensure all referenced animations and states are visually represented.
