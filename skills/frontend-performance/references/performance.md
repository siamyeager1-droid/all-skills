# Performance deep dive

## Scripts: the render blockers

**The problem**: Scripts in `<head>` without `defer` or `async` block HTML parsing.

**Find them**:
```bash
grep -r "<script" --include="*.html" | grep -v "defer\|async\|type=\"module\""
```

**The fix**:
```html
<!-- Before: blocks rendering -->
<script src="app.js"></script>

<!-- After: loads in parallel, executes after parsing -->
<script src="app.js" defer></script>
```

**When to use what**:

| Attribute | Behavior | Use for |
|-----------|----------|---------|
| `defer` | Download parallel, execute in order after HTML parsed | App bundles, anything that needs DOM |
| `async` | Download parallel, execute immediately when ready | Analytics, tracking, independent scripts |
| `type="module"` | Deferred by default, strict mode | Modern ES modules |
| None | Blocks everything | Almost never |

**The trap**: Don't use both `defer` and `async`. `async` wins and execution order is lost.

---

## Fonts: the silent killer

Fonts are the #1 cause of slow LCP on text-heavy sites.

**The problem**: Browser won't paint text until fonts load. On slow connections, users see nothing for seconds.

**Find issues**:
```bash
# Check what's being preloaded
grep -r "preload.*font" --include="*.html"

# Find @font-face declarations
grep -r "@font-face" --include="*.css"

# List all font files
find . -type f \( -name "*.woff2" -o -name "*.woff" -o -name "*.otf" \) | head -20
```

**The fix**:

1. **Use WOFF2**: 30% smaller than WOFF, supported everywhere since 2018.

   ```html
   <!-- Wrong -->
   <link rel="preload" href="/fonts/body.otf" as="font" crossorigin>

   <!-- Right -->
   <link rel="preload" href="/fonts/body.woff2" as="font" type="font/woff2" crossorigin>
   ```

2. **Preload only critical fonts**: Usually 2-3 max. The ones used above the fold.

3. **Add font-display: swap**:

   ```css
   @font-face {
     font-family: 'Body';
     src: url('/fonts/body.woff2') format('woff2');
     font-display: swap;
   }
   ```

4. **Exclude unused fonts from build**:

   ```yaml
   # Jekyll _config.yml
   exclude:
     - assets/fonts/unused-family/
   ```

   I've seen font directories go from 74MB to 3MB by excluding unused families.

**The trap**: `font-display: swap` causes a flash of unstyled text (FOUT). The alternative—invisible text for 3 seconds—is worse.

---

## Images: the obvious wins

**Always specify dimensions** (prevents layout shift):
```html
<img src="hero.jpg" width="1200" height="600" alt="Hero">
```

**Lazy load below-fold images**:
```html
<img src="photo.jpg" loading="lazy" alt="Description">
```

**Use modern formats**:
```html
<picture>
  <source srcset="image.avif" type="image/avif">
  <source srcset="image.webp" type="image/webp">
  <img src="image.jpg" alt="Fallback">
</picture>
```

**The trap**: Don't lazy load the LCP image. That's the opposite of what you want.

---

## The hidden bloat

Check your build output:
```bash
du -sh _site/
find _site/ -type f -size +100k | sort -k1 -h
```

Common culprits:
- **Unused font families**: Shipped the whole type family when you only use regular and bold
- **Source maps in production**: Great for debugging, terrible for users
- **Unoptimized images**: A 4MB PNG that should be a 200KB WebP
