## 2025-05-15 - [Improving Form Usability & Accessibility]
**Learning:** In legacy JSP projects, nested interactive elements (like `<button>` inside `<a>`) are common but break accessibility and HTML semantics. Converting these to single, well-styled semantic elements improves screen reader compatibility and prevents unexpected behavior. Adding a simple password visibility toggle significantly enhances UX by reducing login/registration friction.
**Action:** Always check for nested interactive elements and replace them with single semantic ones. Use vanilla JS for simple UI enhancements in projects where modern framework-based solutions aren't available.

## 2025-06-24 - [Balancing Micro-UX Scope and Line Limits]
**Learning:** High-impact micro-UX improvements like accessibility (labels/ARIA) and feedback (loading states) should be prioritized when working under strict line limits. Complex features like real-time input masking, while valuable, can quickly exceed these limits and complicate the PR.
**Action:** Evaluate the line-count impact of each proposed improvement. Implement accessibility and essential feedback first, then add "nice-to-have" polish like masking only if the diff remains clean and within constraints.
