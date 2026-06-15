## 2025-05-15 - [Improving Form Usability & Accessibility]
**Learning:** In legacy JSP projects, nested interactive elements (like `<button>` inside `<a>`) are common but break accessibility and HTML semantics. Converting these to single, well-styled semantic elements improves screen reader compatibility and prevents unexpected behavior. Adding a simple password visibility toggle significantly enhances UX by reducing login/registration friction.
**Action:** Always check for nested interactive elements and replace them with single semantic ones. Use vanilla JS for simple UI enhancements in projects where modern framework-based solutions aren't available.

## 2026-06-15 - [Input Masking and Feedback UX]
**Learning:** Real-time input masking (e.g., for card numbers) significantly improves the perceived quality of a form. Providing immediate visual feedback (disabling button and 'Processing...' state) after submission reduces user anxiety and prevents duplicate actions.
**Action:** Implement lightweight vanilla JS masking for standard data formats (Card, Date, Phone) and always provide a loading state for form submissions.
