## 2025-05-15 - [Improving Form Usability & Accessibility]
**Learning:** In legacy JSP projects, nested interactive elements (like `<button>` inside `<a>`) are common but break accessibility and HTML semantics. Converting these to single, well-styled semantic elements improves screen reader compatibility and prevents unexpected behavior. Adding a simple password visibility toggle significantly enhances UX by reducing login/registration friction.
**Action:** Always check for nested interactive elements and replace them with single semantic ones. Use vanilla JS for simple UI enhancements in projects where modern framework-based solutions aren't available.

## 2026-06-29 - [Handling Form Submissions in Legacy JSP]
**Learning:** In legacy JSP environments, using `event.preventDefault()` in form submission listeners to show loading states can accidentally break existing server-side processing logic if a client-side redirect is hardcoded. It's safer to allow the natural form submission to proceed while providing immediate visual feedback. Additionally, nested interactive elements (like a button inside an anchor) should always be flattened to a single semantic element for accessibility.
**Action:** Provide visual feedback on form submission without preventing the default event unless an AJAX flow is explicitly required. Always audit and fix nested interactive elements.
