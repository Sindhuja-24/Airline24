## 2025-05-15 - [Improving Form Usability & Accessibility]
**Learning:** In legacy JSP projects, nested interactive elements (like `<button>` inside `<a>`) are common but break accessibility and HTML semantics. Converting these to single, well-styled semantic elements improves screen reader compatibility and prevents unexpected behavior. Adding a simple password visibility toggle significantly enhances UX by reducing login/registration friction.
**Action:** Always check for nested interactive elements and replace them with single semantic ones. Use vanilla JS for simple UI enhancements in projects where modern framework-based solutions aren't available.

## 2026-07-01 - [Bridging Inspiration and Action with Search Shortcuts]
**Learning:** In search-centric applications, "Book Now" or "Explore" buttons on featured content should not just navigate to a general search page. Instead, they should act as "interaction bridges" by pre-filling destination inputs, scrolling the search form into view, and applying focus. This minimizes user effort and provides a seamless transition from browsing to intent.
**Action:** When designing landing pages for search-driven workflows, implement shortcuts that pre-populate search filters and direct user attention immediately to the primary call-to-action.
