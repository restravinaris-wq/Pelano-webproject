# Mobile Responsive Design - Quick Reference
## Pelano Resources Website

**Updated:** June 2026

---

## 📱 Breakpoint Reference

```css
/* Small Mobile (320px - 479px) */
@media (max-width: 479px) { }

/* Mobile (480px - 767px) */
@media (max-width: 767px) { }

/* Tablet (768px - 1199px) */
@media (min-width: 768px) and (max-width: 1199px) { }

/* Desktop (1200px+) */
/* Default styles here */
```

---

## 🎯 Common Responsive Patterns

### Full-Width Container
```css
.container {
    width: 100%;
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}

@media (max-width: 767px) {
    .container {
        padding: 0 12px;
    }
}

@media (max-width: 479px) {
    .container {
        padding: 0 10px;
    }
}
```

### Grid to Single Column
```css
.grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

@media (max-width: 767px) {
    .grid {
        grid-template-columns: 1fr;
    }
}
```

### Flex Stack
```css
.flex-row {
    display: flex;
    gap: 20px;
}

@media (max-width: 767px) {
    .flex-row {
        flex-direction: column;
    }
}
```

### Responsive Typography
```css
h1 {
    font-size: clamp(1.5rem, 5vw, 3rem);
    line-height: 1.2;
}

@media (max-width: 479px) {
    h1 { font-size: 1.4rem; }
}
```

### Button Full Width on Mobile
```css
.btn {
    padding: 14px 35px;
    min-height: 44px;
}

@media (max-width: 767px) {
    .btn {
        width: 100%;
        padding: 14px 16px;
        min-height: 48px;
    }
}
```

### Hide/Show Elements
```css
.desktop-only {
    display: none;
}

@media (min-width: 768px) {
    .desktop-only { display: block; }
    .mobile-only { display: none; }
}
```

---

## ✅ Mobile Checklist

Before deploying any changes:

- [ ] No horizontal scrolling on mobile
- [ ] All buttons are 44px × 44px minimum
- [ ] Text is readable without zoom
- [ ] Forms work on mobile keyboard
- [ ] Images scale properly
- [ ] Navigation menu works
- [ ] Touch targets have proper spacing
- [ ] Tested on real device (not just DevTools)

---

## 🔧 Quick Fixes

### Horizontal Scroll Issue
```css
body, html {
    overflow-x: hidden;
    max-width: 100%;
}
```

### Text Too Small
```css
@media (max-width: 479px) {
    body { font-size: 14px; }
}
```

### Images Not Scaling
```css
img {
    max-width: 100%;
    height: auto;
    display: block;
}
```

### Button Not Tappable
```css
.btn {
    min-height: 44px;
    min-width: 44px;
    padding: 12px 20px;
}
```

### Form Too Cramped
```css
input, textarea, select {
    width: 100%;
    padding: 12px;
    font-size: 16px; /* Prevent iOS zoom */
}
```

---

## 📱 Device Sizes

| Device | Width | Height |
|--------|-------|--------|
| iPhone SE | 375px | 667px |
| iPhone 12/13 | 390px | 844px |
| Galaxy S20 | 360px | 800px |
| iPad | 768px | 1024px |
| Desktop | 1920px | 1080px |

---

## 🚀 Testing Quick Commands

```bash
# Test different widths in browser DevTools:
# 1. Press F12 (or Cmd+Option+I on Mac)
# 2. Press Ctrl+Shift+M (or Cmd+Shift+M on Mac)
# 3. Select device or resize to:
#    - 375px (mobile)
#    - 768px (tablet)
#    - 1200px (desktop)

# Test on real device:
# 1. Get your computer IP: ipconfig (Windows) or ifconfig (Mac/Linux)
# 2. Visit http://[your-ip]:8000 on mobile
# 3. Test touch interactions
# 4. Check landscape mode
```

---

## 📖 Files to Reference

1. **MOBILE_RESPONSIVENESS_PROFESSIONAL_GUIDE.md** - Complete guide
2. **MOBILE_TESTING_CHECKLIST.md** - Testing checklist
3. **css/responsive-fix.css** - All responsive CSS
4. **css/variables.css** - CSS custom properties

---

## 💡 Pro Tips

1. **Use CSS variables** from `variables.css`
   ```css
   padding: var(--spacing-md);
   color: var(--primary-color);
   ```

2. **Test early and often**
   - Test while developing, not at the end

3. **Use DevTools for testing**
   - It's faster than refreshing real devices constantly

4. **Remember touch targets**
   - Minimum 44px × 44px for fingers
   - Minimum 16px spacing between targets

5. **Use clamp() for typography**
   ```css
   h1 { font-size: clamp(1.5rem, 5vw, 3rem); }
   ```

6. **Test on real devices**
   - DevTools is a good start, but real devices are essential
   - Try at least iPhone and Android phone

---

## ⚡ Performance Tips

```css
/* ✅ DO: Mobile-first, simple media queries */
.card { width: 100%; }
@media (min-width: 768px) { .card { width: 48%; } }

/* ❌ DON'T: Desktop-first, complex media queries */
.card { width: 30%; }
@media (max-width: 1024px) {
    .card { width: 48%; }
}
@media (max-width: 768px) {
    .card { width: 100%; }
}

/* ✅ DO: Use max-width: 100% for responsive images */
img { max-width: 100%; height: auto; }

/* ❌ DON'T: Fixed widths */
img { width: 300px; height: 200px; }

/* ✅ DO: Adequate button padding */
button { min-height: 44px; padding: 12px 20px; }

/* ❌ DON'T: Too small buttons */
button { padding: 4px 8px; }
```

---

## 🎨 Color & Contrast

- **Minimum contrast ratio:** 4.5:1 (WCAG AA)
- **Button minimum height:** 44px
- **Touch spacing:** 16px minimum between targets
- **Font size:** Never below 12px

---

## 📞 Common Questions

**Q: Why is my mobile view broken?**
A: Check if responsive-fix.css is linked in <head>

**Q: How do I add a new responsive section?**
A: Follow the pattern in css/responsive-fix.css with clear breakpoints

**Q: Should I test in DevTools or on real devices?**
A: Both! DevTools for quick iteration, real devices for final verification

**Q: What's the best breakpoint?**
A: Use our standard: 479px, 767px, 1199px

**Q: How do I hide elements on mobile?**
A: Use `.mobile-only` or `.desktop-only` classes with media queries

---

## 🚀 Deployment Checklist

- [ ] Updated all HTML files with responsive-fix.css
- [ ] Tested at 320px, 480px, 768px, 1200px breakpoints
- [ ] Verified no horizontal scrolling
- [ ] Checked all form fields work on mobile
- [ ] Tested on at least 2 real devices
- [ ] Performance tested (Lighthouse > 85)
- [ ] Accessibility checked (no console errors)
- [ ] Dark mode verified on mobile
- [ ] Navigation menu works on mobile
- [ ] Images load and scale properly

---

**Last Updated:** June 2026
**Version:** 1.0
