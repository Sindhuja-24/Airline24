## 2025-05-15 - [Improving Form Usability & Accessibility]
**Learning:** In legacy JSP projects, nested interactive elements (like `<button>` inside `<a>`) are common but break accessibility and HTML semantics. Converting these to single, well-styled semantic elements improves screen reader compatibility and prevents unexpected behavior. Adding a simple password visibility toggle significantly enhances UX by reducing login/registration friction.
**Action:** Always check for nested interactive elements and replace them with single semantic ones. Use vanilla JS for simple UI enhancements in projects where modern framework-based solutions aren't available.

## 2024-06-16 - [Enhancing Payment Form UX with Input Masking]
**Learning:** Real-time input masking for credit card numbers and expiry dates significantly reduces user error and improves perceived quality. In vanilla JS, this requires careful management of the cursor position (`selectionStart`) to avoid jumping when separators are added.
**Action:** Implement compact input masking logic in payment forms. Always pair with `aria-hidden` decorative icons and proper `<label>` associations for a complete micro-UX package.
