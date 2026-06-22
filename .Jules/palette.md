## 2025-05-15 - [Improving Form Usability & Accessibility]
**Learning:** In legacy JSP projects, nested interactive elements (like `<button>` inside `<a>`) are common but break accessibility and HTML semantics. Converting these to single, well-styled semantic elements improves screen reader compatibility and prevents unexpected behavior. Adding a simple password visibility toggle significantly enhances UX by reducing login/registration friction.
**Action:** Always check for nested interactive elements and replace them with single semantic ones. Use vanilla JS for simple UI enhancements in projects where modern framework-based solutions aren't available.

## 2026-06-22 - [Real-time Input Masking with Cursor Preservation]
**Learning:** A robust vanilla JS implementation for input masking (like credit card or date formatting) must account for cursor position (selectionStart) to prevent the cursor from jumping to the end of the field on every input event. Calculating the length difference (delta) before and after formatting allows for precise cursor repositioning.
**Action:** When implementing real-time input formatting, always calculate the delta between the old and new value lengths and use `setSelectionRange` to restore the cursor's relative position.
