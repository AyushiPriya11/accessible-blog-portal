# Accessibility Audit & Remediation Report: DevInsight Blog & Information Portal

**Project:** DevInsight — Web Engineering & UX Information Portal  
**Standard Target:** W3C WCAG 2.1 Level AA & WAI-ARIA 1.2  
**Deliverables:** `index.html`, `css/styles.css`, `js/main.js`, `before/` baseline, and this report  

---

## 1. Executive Summary

This report documents the accessibility audit and full remediation of **DevInsight**, a typical technology blog and information portal. The baseline interface (`before/index.html` and `before/styles.css`) exhibited common front-end accessibility barriers: non-semantic `<div>` layout containers, missing `lang` attribute, skipped heading levels (`h1` to `h4`), insufficient color contrast, global removal of keyboard focus outlines (`outline: none`), unlabeled form controls, and clickable `<div>` elements inaccessible to keyboard and screen-reader users.

By reworking the markup, styling, and client-side JavaScript (`index.html`, `css/styles.css`, `js/main.js`), the portal now conforms to **WCAG 2.1 Level AA** and **WAI-ARIA** best practices—supporting full keyboard operability, clear `:focus-visible` indicators, high-contrast color palettes (including a user-controlled High Contrast mode), and live assistive-technology announcements.

---

## 2. Audit Methodology (Lighthouse & WAVE Criteria)

The baseline portal (`before/index.html` + `before/styles.css`) was evaluated against automated and manual inspection criteria modeled on **Google Lighthouse Accessibility** and **WebAIM WAVE**:

1. **Document Structure & Semantics (WAVE Structure / Lighthouse ARIA & Landmarks)**
   - Checked for `<html lang>`, `<main>`, `<header>`, `<nav>`, `<aside>`, `<footer>`, skip links, and sequential heading levels.
2. **Color & Contrast (WAVE Contrast / Lighthouse `color-contrast`)**
   - Evaluated foreground-to-background luminance ratios against WCAG 1.4.3 (minimum **4.5:1** for normal text, **3:1** for large text/UI components).
3. **Forms & Interactive Controls (WAVE Errors / Lighthouse `label` & `button-name`)**
   - Verified programmatic `<label>` associations, native `<button>`/`<a>` usage, and accessible error/status feedback.
4. **Keyboard Navigation & Focus Visibility (Manual Tab/Shift+Tab/Enter/Esc Audit)**
   - Tested reaching and activating every control without a mouse, checking focus order and visible focus rings.

---

## 3. Baseline Audit Findings & Remediations

| # | Audit Category | Baseline Issue (`before/`) | WCAG / ARIA Criterion | Remediation (`index.html`, `css/`, `js/`) |
|---|---|---|---|---|
| 1 | Language & Bypass | Missing `lang` on `<html>`; no skip-to-content link. | WCAG 3.1.1 (A), 2.4.1 (A) | Added `<html lang="en">` and `.skip-link` targeting `#main-content`. |
| 2 | Landmarks | Entire layout built with generic `<div>` tags (`.top-bar`, `.content-wrapper`, `.sidebar`, `.footer`). | WCAG 1.3.1 (A), 2.4.1 (A) | Replaced with `<header role="banner">`, `<nav aria-label="Primary navigation">`, `<main id="main-content">`, `<section>`, `<article>`, `<aside>`, and `<footer role="contentinfo">`. |
| 3 | Heading Hierarchy | `<h1>` jumped directly to `<h4>` in main column and sidebar. | WCAG 1.3.1 (A), 2.4.6 (AA) | Restored strict sequential outline: `<h1>` (Hero) &rarr; `<h2>` (Section headings) &rarr; `<h3>` (Article titles) &rarr; `<h4>` (Key Takeaways). |
| 4 | Color Contrast | Nav links `#94a3b8` on `#ffffff` (~2.6:1), meta text `#9ca3af` on `#ffffff` (~2.5:1), buttons `#ffffff` on `#38bdf8` (~2.2:1). | WCAG 1.4.3 (AA) | Updated text to `#0f172a` (17.9:1) and `#475569` (7.5:1); primary buttons to `#1d4ed8` with `#ffffff` (6.7:1); added user-toggled High Contrast mode. |
| 5 | Focus Indicators | `*:focus { outline: none; }` hid all keyboard focus rings. | WCAG 2.4.7 (AA) | Removed global suppression; added `3px solid` `:focus-visible` outlines with `3px` offset (`#1d4ed8` on light, `#93c5fd` on dark). |
| 6 | Non-Semantic Clickables | Clickable `<div>` elements for logo, search button, hero CTA, cards, filter pills, and subscribe button. | WCAG 2.1.1 (A), 4.1.2 (A) | Converted to native `<a href>` links and `<button type="button/submit">` controls with &ge;44&times;44px hit targets. |
| 7 | Images & Media | `<img>` tags lacked `alt` attributes. | WCAG 1.1.1 (A) | Replaced with crisp inline `<svg role="img" aria-labelledby="...">` diagrams containing descriptive `<title>` elements. |
| 8 | Form Labeling & Errors | Search and newsletter inputs relied solely on `placeholder`; used `alert()` on submit. | WCAG 1.3.1 (A), 3.3.1 (A), 3.3.2 (A) | Added explicit `<label for>`, `aria-required="true"`, `aria-describedby`, `aria-invalid`, and inline `role="status"` feedback. |
| 9 | Link Purpose | Multiple identical "Read more" links with no context for screen readers. | WCAG 2.4.4 (A) | Added descriptive `aria-label="Read full article: [Article Title]"` on every card link. |
| 10 | Dynamic State & Live Regions | Filter pills and menus lacked state attributes or screen-reader announcements. | WCAG 4.1.2 (A), 4.1.3 (AA) | Implemented `aria-pressed`, `aria-expanded`, `aria-controls`, `Escape` key closing, and `#live-announcer` (`aria-live="polite"`). |

---

## 4. Detailed Implementation Highlights

### 4.1 Semantic HTML5 & Document Structure
- **Landmark Regions:** Screen reader users can jump directly between Banner (`<header>`), Navigation (`<nav>`), Main (`<main>`), Complementary (`<aside>`), and Contentinfo (`<footer>`).
- **Time & Lists:** Article publication dates use `<time datetime="YYYY-MM-DD">`, navigation links use `<ul>`/`<li>`, and the compliance summary uses a proper `<table>` with `<caption>`, `<thead>`, and `<th scope="col|row">`.

### 4.2 WAI-ARIA Attributes for Dynamic Components (`js/main.js`)
- **Mobile Navigation Drawer:** `#menu-toggle` updates `aria-expanded` (`true`/`false`) and `aria-label`. Pressing `Escape` closes the drawer and returns focus to `#menu-toggle`.
- **Topic Filter Pills & Live Search:** Filter buttons use `aria-pressed` inside a `role="group"` container. Both filtering and live search update `#result-count` (`aria-live="polite"`) and trigger `#live-announcer` so assistive technology announces the updated article count.
- **Expandable Key Takeaways:** Each `.summary-toggle` button manages `aria-expanded` and `aria-controls` linked to its `.takeaways-panel` (`hidden` attribute).
- **Bookmark & High Contrast Toggles:** Both use `aria-pressed` and announce state changes via `#live-announcer`.
- **Newsletter Validation:** Invalid submissions set `aria-invalid="true"`, move focus back to `#newsletter-email`, and display an accessible error message in `#newsletter-feedback` (`role="status"`).

### 4.3 Keyboard Navigation & Motion Preferences
- **Tab Order:** Follows visual reading order: Skip Link &rarr; Brand &rarr; Nav Links &rarr; Search &rarr; High Contrast Toggle &rarr; Hero CTAs &rarr; Filter Pills &rarr; Article Cards &rarr; Sidebar Topics &rarr; Newsletter &rarr; Footer Back-to-Top.
- **Reduced Motion:** `@media (prefers-reduced-motion: reduce)` disables smooth scrolling and CSS transitions for users with vestibular disorders (WCAG 2.3.3).

---

## 5. Verification Checklist

- [x] **Keyboard-Only Navigation:** All interactive elements reachable via `Tab`/`Shift+Tab`, activated via `Enter`/`Space`, and mobile menu dismissible via `Escape`.
- [x] **Color Contrast:** All body text &ge; 7.5:1, interactive buttons &ge; 6.7:1, and focus rings clearly visible on both light and dark surfaces.
- [x] **Semantic Structure:** Valid HTML5 landmarks, single `<h1>`, no skipped heading levels, and descriptive link labels.
- [x] **Dynamic ARIA States:** Verified `aria-expanded`, `aria-pressed`, `aria-invalid`, and `aria-live` updates in `js/main.js`.
