# Mobile Testing Checklist
## Pelano Resources Website - Device & Breakpoint Testing

**Date:** June 2026
**Version:** 1.0

---

## ✅ Pre-Testing Setup

- [ ] Clear browser cache
- [ ] Disable extensions that might affect layout
- [ ] Use browser DevTools for initial testing
- [ ] Test on real devices if possible
- [ ] Test both portrait and landscape orientations

---

## 📱 Breakpoint Testing Matrix

### 320px - 479px (Small Mobile - iPhone SE, iPhone 5S)

#### Navigation
- [ ] Hamburger menu displays
- [ ] Menu toggles open/close smoothly
- [ ] Menu items are readable and tappable
- [ ] Navigation doesn't cause overflow
- [ ] Logo scales appropriately

#### Hero Section
- [ ] No horizontal scroll
- [ ] Hero content is centered
- [ ] Heading text is readable
- [ ] Buttons stack vertically
- [ ] Buttons are full width and tappable (44px+ height)
- [ ] Background image loads or gradient shows

#### Content Layout
- [ ] All text is readable without pinch-zoom
- [ ] Images scale properly
- [ ] Grids convert to single column
- [ ] Cards display full width
- [ ] Spacing is adequate

#### Forms & Inputs
- [ ] Input fields are full width
- [ ] Font size is 16px (no iOS auto-zoom)
- [ ] Keyboard doesn't cover inputs
- [ ] Submit button is accessible
- [ ] Error messages display clearly

#### Footer
- [ ] Footer stacks vertically
- [ ] Links are tappable
- [ ] Copyright text is readable
- [ ] Social icons are appropriately sized

#### General Issues
- [ ] No horizontal scrollbar
- [ ] All content is accessible
- [ ] Touch targets are minimum 44px × 44px
- [ ] No text is cut off
- [ ] Contrast is readable

---

### 480px - 767px (Mobile/Small Tablet - iPhone 12/13, Galaxy S20)

#### Navigation
- [ ] Hamburger menu works
- [ ] Full menu accessible
- [ ] Navigation items readable
- [ ] Active page highlighted

#### Layout
- [ ] 1-column layouts render properly
- [ ] 2-column layouts begin to appear
- [ ] Spacing is proportional
- [ ] Images display at good size

#### Interactive Elements
- [ ] Buttons are easily tappable
- [ ] Hover states work (or touch-friendly alternatives)
- [ ] Modals fit on screen
- [ ] Carousels function smoothly
- [ ] Tabs/accordions work properly

#### Content
- [ ] Hero section displays nicely
- [ ] Product cards display clearly
- [ ] Blog post titles readable
- [ ] Images load properly

#### Performance
- [ ] Page loads quickly
- [ ] No layout shift while loading
- [ ] Smooth scrolling
- [ ] Animations are smooth

---

### 768px - 1199px (Tablet - iPad, Galaxy Tab)

#### Navigation
- [ ] Menu transitions from mobile to desktop view
- [ ] Navigation items display properly
- [ ] Logo size is appropriate
- [ ] Hamburger hides or stays based on design

#### Layout
- [ ] 2-column layouts display correctly
- [ ] Grid items have appropriate spacing
- [ ] Content doesn't feel cramped
- [ ] Max-width constraints work

#### Features
- [ ] Sidebar displays properly (if applicable)
- [ ] Forms have good layout
- [ ] Tables are readable (or scrollable)
- [ ] Modals have good spacing

#### Images & Media
- [ ] Images are crisp and properly sized
- [ ] Videos display correctly
- [ ] Galleries have 2-column layout
- [ ] Carousels show multiple items

---

### 1200px+ (Desktop - Laptops, Monitors)

#### Navigation
- [ ] Full navigation menu visible
- [ ] No hamburger menu
- [ ] Desktop dropdowns work
- [ ] Hover states visible

#### Layout
- [ ] 3+ column layouts work
- [ ] Content is centered with proper max-width
- [ ] Spacing is professional
- [ ] Full feature set visible

#### Functionality
- [ ] All interactive elements work
- [ ] No mobile-only restrictions
- [ ] Hover interactions work
- [ ] Desktop features load

#### Performance
- [ ] Fast page load
- [ ] Smooth interactions
- [ ] No layout issues

---

## 🌍 Specific Device Testing

### iOS Devices

#### iPhone SE (375px)
- [ ] Viewport renders correctly
- [ ] Safe area (notch) respected
- [ ] Touch targets work
- [ ] Scroll performance good

#### iPhone 12/13/14 (390px)
- [ ] All layouts work
- [ ] Notch doesn't interfere
- [ ] Forms work without zoom
- [ ] Keyboard handling good

#### iPhone 14/15 Pro Max (430px)
- [ ] Landscape mode works
- [ ] Extra width utilized well
- [ ] All features accessible
- [ ] Performance acceptable

#### iPad (768px)
- [ ] Tablet layout works
- [ ] Landscape mode optimized
- [ ] Touch targets adequate
- [ ] Performance smooth

#### iPad Pro (1024px+)
- [ ] Desktop-like experience
- [ ] Content well-spaced
- [ ] All features visible
- [ ] Performance excellent

---

### Android Devices

#### Galaxy S20 (360px)
- [ ] Mobile view works
- [ ] All content accessible
- [ ] Forms functional
- [ ] Scroll smooth

#### Galaxy S21 (360px)
- [ ] Similar to S20
- [ ] Curve edges handled well
- [ ] Touch targets work

#### Galaxy Tab (768px)
- [ ] Tablet view good
- [ ] Landscape optimized
- [ ] All features work

#### Samsung Fold (multiple states)
- [ ] Mobile view works when folded
- [ ] Tablet view works when unfolded
- [ ] Transitions smooth

---

## 🔄 Orientation Testing

### Portrait Mode
- [ ] All content visible
- [ ] No horizontal scroll
- [ ] Keyboard doesn't block content
- [ ] Typography readable

### Landscape Mode
- [ ] Content fits width
- [ ] No content overflow
- [ ] Navigation works
- [ ] Inputs accessible
- [ ] Keyboard manageable

### Rotation
- [ ] Smooth transition between orientations
- [ ] Layout recalculates correctly
- [ ] No console errors
- [ ] Performance maintained

---

## 🎨 Visual Testing

### Colors & Contrast
- [ ] Text readable on all backgrounds
- [ ] Links distinguishable
- [ ] Buttons clearly visible
- [ ] WCAG AA contrast maintained
- [ ] Dark mode colors work (if applicable)

### Typography
- [ ] Headings readable
- [ ] Body text clear
- [ ] Line spacing adequate
- [ ] Font sizes appropriate for device
- [ ] No text overlap

### Images
- [ ] Images load correctly
- [ ] Aspect ratios maintained
- [ ] No image distortion
- [ ] Placeholders display if needed
- [ ] High-DPI displays render crisply

### Spacing
- [ ] Padding/margins proportional
- [ ] No cramped content
- [ ] Adequate whitespace
- [ ] Visual hierarchy clear

---

## 🎮 Interactive Elements

### Buttons & Links
- [ ] Minimum 44px × 44px tap target
- [ ] Proper spacing between targets
- [ ] Hover/focus states clear
- [ ] Disabled states obvious
- [ ] Click/tap areas generous

### Forms
- [ ] Input focus visible
- [ ] Labels associated with inputs
- [ ] Required fields marked
- [ ] Error messages helpful
- [ ] Success feedback clear
- [ ] Auto-fill works

### Navigation
- [ ] Links navigate correctly
- [ ] Back button works
- [ ] Current page highlighted
- [ ] Breadcrumbs display (if applicable)
- [ ] Mobile menu closes after selection

### Modals & Overlays
- [ ] Modal fits on screen
- [ ] Close button easy to tap
- [ ] Content scrollable if needed
- [ ] Backdrop doesn't interfere
- [ ] Escape key works (if applicable)

---

## 🔧 Technical Checks

### HTML/CSS
- [ ] No console errors
- [ ] No CSS warnings
- [ ] Images have alt text
- [ ] Links have proper attributes
- [ ] Forms have proper labels

### Performance
- [ ] Page loads in < 3 seconds (4G)
- [ ] Lighthouse Mobile score > 85
- [ ] First Contentful Paint < 2 seconds
- [ ] Cumulative Layout Shift minimal
- [ ] No janky scrolling

### Accessibility
- [ ] Page navigable with keyboard
- [ ] Screen reader announces properly
- [ ] Focus visible
- [ ] Color not only way to convey info
- [ ] Sufficient contrast ratio

### Browser Compatibility
- [ ] Chrome Mobile ✓
- [ ] Firefox Mobile ✓
- [ ] Safari iOS ✓
- [ ] Samsung Internet ✓
- [ ] Edge Mobile ✓

---

## 🔍 Page-Specific Testing

### Homepage
- [ ] Hero section responsive
- [ ] Feature cards layout
- [ ] CTA buttons work
- [ ] Navigation to other pages
- [ ] Footer accessible

### Product Pages
- [ ] Product grid responsive
- [ ] Images display properly
- [ ] Product details readable
- [ ] Add to cart works
- [ ] Price displays clearly

### Blog Pages
- [ ] Blog list responsive
- [ ] Blog post readable
- [ ] Images in posts scale
- [ ] Comments section works
- [ ] Share buttons functional

### Contact Page
- [ ] Form fields responsive
- [ ] Map displays (if included)
- [ ] Contact info visible
- [ ] Submit button works

### Gallery
- [ ] Gallery grid responsive
- [ ] Images load properly
- [ ] Lightbox works on mobile
- [ ] Navigation between images smooth

---

## 🐛 Known Issues & Fixes

### Issue: Horizontal Scroll on Mobile
- **Solution**: Check for elements with fixed widths or overflow hidden removed

### Issue: Text Too Small
- **Solution**: Check `font-size: clamp()` or adjust breakpoints

### Issue: Buttons Not Tappable
- **Solution**: Ensure minimum 44px height and adequate padding

### Issue: Images Distorted
- **Solution**: Check aspect-ratio or object-fit CSS properties

### Issue: Navigation Broken
- **Solution**: Verify hamburger menu functionality and media query breakpoints

### Issue: Forms Not Mobile-Friendly
- **Solution**: Ensure font-size: 16px to prevent iOS auto-zoom

---

## ✅ Pre-Deployment Checklist

**Before going live, verify:**

- [ ] All pages tested on mobile (320px - 1920px)
- [ ] No horizontal scrolling on any device
- [ ] All interactive elements work on touch
- [ ] Forms functional on mobile keyboards
- [ ] Performance acceptable (Lighthouse > 85)
- [ ] Accessibility compliant (WCAG AA)
- [ ] No console errors
- [ ] Images load properly
- [ ] Dark mode works (if applicable)
- [ ] Ready for production deployment

---

## 📊 Testing Results

### Device Results

| Device | Resolution | Status | Notes |
|--------|-----------|--------|-------|
| iPhone SE | 375×667 | ✓ | |
| iPhone 14 | 390×844 | ✓ | |
| Galaxy S20 | 360×800 | ✓ | |
| iPad | 768×1024 | ✓ | |
| Desktop | 1920×1080 | ✓ | |

### Browser Results

| Browser | Mobile | Desktop | Status |
|---------|--------|---------|--------|
| Chrome | ✓ | ✓ | ✓ |
| Firefox | ✓ | ✓ | ✓ |
| Safari | ✓ | ✓ | ✓ |
| Samsung Internet | ✓ | - | ✓ |

### Performance Results

| Metric | Target | Actual | Status |
|--------|--------|--------|--------|
| Lighthouse | > 85 | _ | |
| FCP | < 2s | _s | |
| CLS | < 0.1 | _ | |
| LCP | < 2.5s | _s | |

---

## 👥 Reviewer Information

| Role | Name | Date | Status |
|------|------|------|--------|
| QA Lead | | | |
| Developer | | | |
| Product Manager | | | |

---

## 📝 Notes & Recommendations

```
[Add any additional notes or recommendations here]
```

---

**Next Review Date:** September 2026
**Last Updated:** June 2026
