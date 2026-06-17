## 2025-05-15 - [Improving Form Usability & Accessibility]
**Learning:** In legacy JSP projects, nested interactive elements (like `<button>` inside `<a>`) are common but break accessibility and HTML semantics. Converting these to single, well-styled semantic elements improves screen reader compatibility and prevents unexpected behavior. Adding a simple password visibility toggle significantly enhances UX by reducing login/registration friction.
**Action:** Always check for nested interactive elements and replace them with single semantic ones. Use vanilla JS for simple UI enhancements in projects where modern framework-based solutions aren't available.

## 2026-06-17 - [Enhancing Search Experience & Cross-Page State]
**Learning:** Seamlessly transitioning users from marketing sections (like Featured Destinations) to functional search pages by pre-filling query parameters significantly reduces cognitive load. Standardizing element IDs (kebab-case) across pages ensures more maintainable and robust JavaScript logic. Providing immediate visual feedback (e.g., "Searching... ✈️") on search submission manages user expectations during potential network delays.
**Action:** Use URL parameters to pass simple state between pages in legacy applications. Always standardize naming conventions for shared fields across different views to prevent integration bugs.
