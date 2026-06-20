## 2025-05-15 - [Improving Form Usability & Accessibility]
**Learning:** In legacy JSP projects, nested interactive elements (like `<button>` inside `<a>`) are common but break accessibility and HTML semantics. Converting these to single, well-styled semantic elements improves screen reader compatibility and prevents unexpected behavior. Adding a simple password visibility toggle significantly enhances UX by reducing login/registration friction.
**Action:** Always check for nested interactive elements and replace them with single semantic ones. Use vanilla JS for simple UI enhancements in projects where modern framework-based solutions aren't available.

## 2026-06-20 - [Dynamic Form Accessibility in JSTL Loops]
**Learning:** When using JSTL loops (`<c:forEach>`) to generate form fields, it's critical to use the loop index (e.g., `${i}`) to create unique `id` and `for` attributes for every input/label pair. This ensures that screen readers can correctly associate each label with its specific input field, fulfilling basic accessibility requirements.
**Action:** Always utilize loop iteration variables to generate unique identifiers for dynamically created form elements.
