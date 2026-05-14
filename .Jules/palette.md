## 2025-05-15 - ARIA Announcer for SPAs
**Learning:** In Single Page Applications where UI state is managed by toggling visibility (e.g., 'hidden' class), screen readers often miss context changes; implement a central ARIA live region that clears and resets content to ensure dynamic state changes are vocalized.
**Action:** Use a visually hidden `#aria-announcer` with `aria-live="polite"` and a small delay in the update function to ensure screen readers register identical consecutive messages.
