# Accessibility deep dive

Accessibility isn't charity. It's good engineering. Accessible sites are more usable for everyone.

## Focus states: the keyboard user's lifeline

**The problem**: Designers remove focus outlines because they're "ugly." Keyboard users can't see where they are.

**Find the anti-pattern**:
```bash
grep -r "outline.*none" --include="*.css"
```

**The fix**:
```css
/* Delete this */
/* *:focus { outline: none; } */

/* Add this */
:focus-visible {
  outline: 2px solid #3b82f6;
  outline-offset: 2px;
}

/* Optional: explicitly remove for mouse users */
:focus:not(:focus-visible) {
  outline: none;
}
```

**Why `:focus-visible`?** It only shows for keyboard navigation, not mouse clicks.

---

## Skip links: respect your users' time

Imagine tabbing through a 50-item navigation on every page.

**The fix**:
```html
<body>
  <a href="#main-content" class="skip-link">Skip to main content</a>
  <header><!-- nav items --></header>
  <main id="main-content">...</main>
</body>
```

```css
.skip-link {
  position: absolute;
  top: -100%;
  left: 16px;
  padding: 8px 16px;
  background: #000;
  color: #fff;
  z-index: 9999;
}
.skip-link:focus { top: 16px; }
```

---

## Semantic HTML: divs are not buttons

**The problem**: `<div onclick="...">` looks like a button but isn't one. Screen readers don't announce it. Keyboard users can't reach it.

**Find offenders**:
```bash
grep -r "div.*onclick\|span.*onclick" --include="*.html" --include="*.jsx"
grep -r 'role="button"' --include="*.html"
```

**The fix**:
```html
<!-- Before -->
<div class="btn" onclick="submit()">Submit</div>

<!-- After -->
<button type="button" onclick="submit()">Submit</button>
```

| Don't | Do |
|-------|-----|
| `<div>` with click handler | `<button>` |
| `<div>` for navigation | `<nav>` |
| `<div>` for main content | `<main>` |
| `<span>` for links | `<a href="...">` |

---

## ARIA: the last resort

ARIA is for when HTML semantics aren't enough. Native elements are always better.

**Icon-only buttons need labels**:
```html
<!-- Bad: screen reader hears "button" -->
<button><svg><!-- X icon --></svg></button>

<!-- Good: screen reader hears "Close dialog, button" -->
<button aria-label="Close dialog"><svg><!-- X icon --></svg></button>
```

**Dynamic content needs live regions**:
```html
<div aria-live="polite" aria-atomic="true">
  <span class="count">5 reactions</span>
</div>
```

---

## Keyboard navigation

**Test manually**: Tab through your entire page. Can you reach everything? Can you activate it?

**Custom elements need keyboard handlers**:
```javascript
element.addEventListener('keydown', (e) => {
  if (e.key === 'Enter' || e.key === ' ') {
    e.preventDefault();
    handleClick();
  }
});
```

---

## Focus traps for modals

When a modal opens, Tab should cycle within it.

```javascript
function trapFocus(modal) {
  const focusable = modal.querySelectorAll(
    'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
  );
  const first = focusable[0];
  const last = focusable[focusable.length - 1];

  modal.addEventListener('keydown', (e) => {
    if (e.key === 'Tab') {
      if (e.shiftKey && document.activeElement === first) {
        e.preventDefault();
        last.focus();
      } else if (!e.shiftKey && document.activeElement === last) {
        e.preventDefault();
        first.focus();
      }
    }
    if (e.key === 'Escape') closeModal();
  });

  first.focus();
}

let previousFocus;
function openModal() {
  previousFocus = document.activeElement;
  modal.hidden = false;
  trapFocus(modal);
}
function closeModal() {
  modal.hidden = true;
  previousFocus?.focus();
}
```

---

## Headings: the screen reader's table of contents

Screen reader users navigate by headings. Skipping levels is like a book with missing chapters.

**Rules**:
- One `<h1>` per page
- Never skip levels (h1 → h3 is wrong)
- Use headings for structure, not styling

```html
<!-- Correct -->
<h1>Article title</h1>
  <h2>Section</h2>
    <h3>Subsection</h3>

<!-- Wrong -->
<h1>Article title</h1>
  <h3>Section</h3>
```

---

## Color contrast

WCAG AA requires:
- **4.5:1** for normal text
- **3:1** for large text (18px+ or 14px+ bold)
- **3:1** for UI components

**Common failures**:
- Placeholder text (`#999` on white = 2.85:1)
- Muted text (`#868e96` on white = 3.32:1)

Use browser DevTools color picker or [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/).
