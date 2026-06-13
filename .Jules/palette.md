## 2025-05-15 - [Improving Form Usability & Accessibility]
**Learning:** In legacy JSP projects, nested interactive elements (like `<button>` inside `<a>`) are common but break accessibility and HTML semantics. Converting these to single, well-styled semantic elements improves screen reader compatibility and prevents unexpected behavior. Adding a simple password visibility toggle significantly enhances UX by reducing login/registration friction.
**Action:** Always check for nested interactive elements and replace them with single semantic ones. Use vanilla JS for simple UI enhancements in projects where modern framework-based solutions aren't available.

## 2026-06-13 - [Dynamic JSTL Accessibility Patterns]
**Learning:** In JSTL loops (e.g., `<c:forEach>`), unique `id` and `for` attributes must be generated dynamically using the iteration variable (e.g., `id="firstName_${i}"`) to ensure accessible label-input associations. Playwright's `get_by_label` is a robust way to verify these associations in flattened JSP-to-HTML test files.
**Action:** Use loop indices for unique field IDs in dynamic JSP forms and verify with label-based selectors in tests.
