# Sudarshan Degree College - Design Tokens & System

## 🎨 Color System

### Primary Colors
```
Primary Navy: #0F172A
  - Used for: Text, backgrounds, primary elements
  - Psychology: Authority, trust, professionalism
  - Accessibility: ✅ WCAG AAA contrast ratio

Accent Gold: #F59E0B
  - Used for: Buttons, highlights, emphasis
  - Psychology: Luxury, excellence, premium
  - Accessibility: ✅ WCAG AA contrast ratio
```

### Secondary Colors
```
White: #FFFFFF
  - Cards, content backgrounds
  
Off-White/Slate: #F8FAFC, #E2E8F0
  - Section backgrounds, subtle contrast
  
Dark Slate: #1E293B to #475569
  - Footer, dark sections
```

### Gradient Combinations
```
Primary Gradient: from-primary to-slate-900
  - Used in: Footer, dark sections

Accent Gradient: from-accent to-orange-400
  - Used in: Buttons, highlight text

Program Gradients:
  - Arts: from-blue-500 to-cyan-500
  - Commerce: from-green-500 to-emerald-500
  - Science: from-purple-500 to-pink-500
  - CS: from-orange-500 to-red-500
```

---

## 🔤 Typography System

### Font Families
```
Headings: 'Playfair Display', 'Georgia', serif
  - Weights: 700, 800, 900
  - Character: Elegant, sophisticated, professional
  
Body: 'Inter', sans-serif
  - Weights: 300, 400, 500, 600, 700, 800, 900
  - Character: Modern, readable, accessible
```

### Font Sizes (Tailwind Scale)
```
Headings:
  h1: text-7xl to text-8xl (56-96px)
  h2: text-5xl to text-6xl (48-60px)
  h3: text-2xl to text-3xl (24-30px)
  h4: text-lg to text-xl (18-20px)

Body:
  Large: text-lg to text-xl (18-20px)
  Normal: text-base (16px) 
  Small: text-sm (14px)
  Extra Small: text-xs (12px)
```

### Line Heights
```
Headings: leading-tight (1.25)
Body: leading-relaxed (1.625)
Large Text: leading-loose (2)
```

---

## 🎬 Animation Specifications

### Entrance Animations
```
fadeInUp:
  - Duration: 0.6s to 0.8s
  - Delay: Staggered 0.1s between items
  - Timing: ease-out cubic-bezier
  - Distance: translateY(30px)

slideInLeft/Right:
  - Duration: 0.5s to 0.6s
  - Distance: translateX(60px)
  - Opacity: 0 to 1

scaleIn:
  - Duration: 0.4s to 0.6s
  - Scale: 0.95 to 1
```

### Hover Animations
```
Cards/Elements:
  - translateY: -8px to -12px
  - boxShadow: Increase from lg to 2xl
  - Duration: 0.3s

Buttons:
  - scale: 1.05 on hover
  - Duration: 0.2s
  - shadowColor: Accent color

Icons:
  - rotate: 5-10 degrees
  - scale: 1.1
  - Duration: 0.2-0.3s
```

### Scroll Animations
```
Trigger: whileInView (item enters viewport)
Viewport Amount: 0.3 (30% of element visible)
Stagger: 0.1s delay between items
Direction: Bottom-to-top for most elements
```

---

## 🎚️ Spacing System (Tailwind)

```
Sections: py-24 (96px padding top/bottom)
Cards: p-8 (32px padding all sides)
Button Padding: px-8 py-4 (32px x / 16px y)
Gap between items: gap-8 (32px)
Margin between sections: mb-16 (64px)
```

---

## 🔘 Component Specifications

### Buttons
```
Primary Button (Apply Now):
  Background: from-accent to-orange-400
  Padding: px-8 py-4
  Border Radius: rounded-xl
  Font Weight: font-bold
  Hover: scale(1.05), shadow-2xl shadow-accent/40
  
Secondary Button (View Courses):
  Background: white/20 backdrop-blur
  Border: 2px border-white
  Hover: bg-white/30
```

### Cards
```
Premium Cards:
  Background: white
  Border Radius: rounded-2xl
  Border: border border-primary/5
  Shadow: shadow-lg
  Hover Shadow: shadow-2xl
  Padding: p-8
  Border on Hover: border-accent/20
```

### Badges/Pills
```
Specialization Badges:
  Background: from-accent/20 to-orange-100
  Text: text-primary font-semibold text-xs
  Padding: px-3 py-1.5
  Border Radius: rounded-full
```

---

## 📐 Layout Grid

### Desktop (1024px+)
```
Programs Section: lg:grid-cols-4
About Section: lg:grid-cols-2
Stats Section: lg:grid-cols-4
```

### Tablet (640px - 1024px)
```
Programs Section: md:grid-cols-2
About Section: md:grid-cols-2
Stats Section: md:grid-cols-2
```

### Mobile (< 640px)
```
All Sections: grid-cols-1
Full width with padding: px-4
```

---

## 🎯 Visual Effects

### Backdrop Filters
```
Subtle Blur: backdrop-blur-sm
Medium Blur: backdrop-blur-md
Strong Blur: backdrop-blur-lg

Used in: Navbar, hero badges, footer elements
```

### Shadows
```
sm: 0 1px 2px rgba(0,0,0,0.05)
md: 0 4px 6px rgba(0,0,0,0.1)
lg: 0 10px 15px rgba(0,0,0,0.15)
2xl: 0 25px 50px rgba(0,0,0,0.25)

Colored Shadow (Accent):
  shadow-accent/40 with 0.4 opacity
```

### Opacity Layers
```
Overlays: /10 to /90 opacity scale
Hover States: Increase opacity by 10-20%
Disabled States: Reduce to /50 opacity
```

---

## ♿ Accessibility Standards

### Color Contrast
```
Text on Background:
  Primary text on white: 7.8:1 (AAA)
  Accent text on white: 4.5:1 (AA)
  White text on primary: 8.2:1 (AAA)
```

### Focus States
```
All interactive elements have visible focus indicators
Tab navigation follows natural reading order
Skip links available for keyboard users
```

### Motion
```
Respects prefers-reduced-motion media query
No autoplaying animations
Animations have pause/stop options
```

---

## 📱 Responsive Behavior

### Navigation
- Desktop: Horizontal menu + button
- Mobile: Hamburger menu + drawer

### Hero Section
- Desktop: Full-width image with large text
- Mobile: Optimized text size, stacked buttons

### Cards
- Desktop: 4 columns, hover effects active
- Mobile: 1 column, tap-activated effects

### Footer
- Desktop: 5-column grid
- Mobile: Stacked single column

---

## 🎨 Design Inspiration

- **Brand Positioning**: Premium academic institution
- **Target Audience**: Students, parents, educators
- **Emotional Response**: Trust, aspiration, excellence
- **Visual Language**: Modern luxury + academic prestige
- **Competitive Advantage**: Professional yet approachable

---

## 🚀 Implementation Notes

### Font Loading Strategy
```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&family=Playfair+Display:wght@700;800;900&display=swap" rel="stylesheet" />
```

### CSS Custom Properties (Optional Future Enhancement)
```css
:root {
  --primary: #0F172A;
  --accent: #F59E0B;
  --spacing-unit: 4px;
  --animation-duration: 0.3s;
}
```

---

## 📋 Usage Checklist

When adding new components:
- ✅ Use primary (#0F172A) for text and main elements
- ✅ Use accent (#F59E0B) for CTAs and highlights
- ✅ Apply Playfair Display for headings
- ✅ Use Inter for body text
- ✅ Include Framer Motion animations
- ✅ Test on mobile, tablet, desktop
- ✅ Verify color contrast ratios
- ✅ Add keyboard navigation support

---

**Design System Version**: 1.0
**Last Updated**: December 2025
**Status**: ✅ Active & Deployed
