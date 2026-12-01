# Audit report template

Use this format to summarize findings after running an audit.

---

## Performance audit

### Fixed
- Added `defer` to X render-blocking scripts
- Switched font preloads from OTF to WOFF2 (saved XXX KB)
- Excluded X unused font weights from build (saved X.X MB)
- Added `loading="lazy"` to X below-fold images
- Added `width`/`height` to X images

### Manual review needed
- Hero image is X.X MB — consider compression or WebP
- Third-party script (analytics/chat/etc.) adds XXX ms to TTI
- Consider lazy loading below-fold components

---

## Accessibility audit

### Fixed
- Replaced global `outline: none` with `:focus-visible` styles
- Added skip link to main layout
- Converted X `<div onclick>` to `<button>` elements
- Added `aria-label` to X icon-only buttons
- Added keyboard handlers to custom interactive elements

### Manual review needed
- Color contrast on `.class-name` (currently X.XX:1, needs 4.5:1)
- X images need descriptive alt text (list paths)
- Heading hierarchy: h1 → h3 skip on `/page-name`

---

## SEO audit

### Fixed
- Removed duplicate `<title>` tag from template
- Added meta descriptions to X pages
- Created `robots.txt` with sitemap reference
- Added canonical URLs

### Manual review needed
- X pages missing meta descriptions
- Title on `/page-name` exceeds 60 characters

---

## Best practices audit

### Fixed
- Corrected MIME types on font preloads
- Removed X `console.log` statements
- Fixed mixed content (HTTP → HTTPS)

### Manual review needed
- Safari animation bug potential in `/path/to/file.js`
- Review third-party scripts for security

---

## Core Web Vitals

| Metric | Before | After | Target |
|--------|--------|-------|--------|
| LCP | X.Xs | X.Xs | < 2.5s |
| CLS | X.XX | X.XX | < 0.1 |
| INP | — | — | < 200ms |

**Notes**:
- INP requires real user data (lab tests measure TBT instead)
- Field data available at [PageSpeed Insights](https://pagespeed.web.dev)

---

## Summary

| Category | Before | After |
|----------|--------|-------|
| Performance | XX | XX |
| Accessibility | XX | XX |
| Best practices | XX | XX |
| SEO | XX | XX |

### Key wins
1.
2.
3.

### Remaining work
1.
2.
