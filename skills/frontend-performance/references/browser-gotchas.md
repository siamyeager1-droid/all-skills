# Browser gotchas

Real bugs from production that will waste your time if you don't know about them.

## Safari: CSS variables in @keyframes

**The bug**: CSS custom properties don't work in `@keyframes` in Safari. It silently fails.

```css
/* This silently fails in Safari */
@keyframes fly {
  to { transform: translate(var(--end-x), var(--end-y)); }
}
```

**The fix**: Use Web Animations API instead:

```javascript
element.animate([
  { transform: 'translateY(0)' },
  { transform: `translateY(${endY}px)` }
], {
  duration: 500,
  easing: 'ease-out',
  fill: 'forwards'
});
```

---

## CSS minifiers breaking calc()

**The bug**: Some minifiers remove spaces in `calc()` expressions with custom properties, breaking them.

```css
/* Before minification */
padding: calc(var(--spacing) * 2);

/* After aggressive minification (broken) */
padding: calc(var(--spacing)*2);
```

**The fix**: Test your production build, not just dev. Or configure your minifier to preserve spaces in calc().

---

## MIME type mismatches

**The bug**: You declare a font as WOFF2 but the file is actually OTF. Browser gets confused, sometimes fails silently.

```html
<!-- Wrong: file is OTF, type says WOFF2 -->
<link rel="preload" href="/fonts/body.otf" as="font" type="font/woff2" crossorigin>

<!-- Correct: match type to actual file -->
<link rel="preload" href="/fonts/body.woff2" as="font" type="font/woff2" crossorigin>
```

---

## Mixed content warnings

**The bug**: HTTPS page loads HTTP resource. Browser may block it or show warnings.

**Find it**:
```bash
grep -r "http://" --include="*.html" --include="*.css" --include="*.js" | grep -v localhost
```

**The fix**: Change all URLs to `https://` or use protocol-relative `//`.

---

## Preload without crossorigin

**The bug**: Font preload without `crossorigin` attribute won't match the actual font request, causing a double download.

```html
<!-- Wrong: will download font twice -->
<link rel="preload" href="/fonts/body.woff2" as="font" type="font/woff2">

<!-- Correct: add crossorigin even for same-origin fonts -->
<link rel="preload" href="/fonts/body.woff2" as="font" type="font/woff2" crossorigin>
```

---

## Layout shift from web fonts

**The bug**: Text renders with fallback font, then shifts when custom font loads. This counts against CLS.

**The fix**:

1. Use `font-display: swap` (accepts the shift but shows text immediately)
2. Match fallback font metrics to custom font using [Font Style Matcher](https://meowni.ca/font-style-matcher/)
3. Or use `font-display: optional` (may not load custom font on slow connections)

---

## iOS Safari 100vh bug

**The bug**: `100vh` includes the address bar height on iOS Safari, causing content to be cut off.

**The fix**:
```css
/* Old way */
height: 100vh;

/* New way - respects actual viewport */
height: 100dvh;

/* Fallback for older browsers */
height: 100vh;
height: 100dvh;
```

---

## Debugging tips

1. **Test on real devices**: Simulators don't catch everything
2. **Test on slow connections**: Chrome DevTools → Network → Slow 3G
3. **Test production builds**: Dev mode often hides issues
4. **Check console for silent failures**: Especially font loading and CORS errors
