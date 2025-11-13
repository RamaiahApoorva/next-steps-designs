# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Next.js 16 design playground showcasing the **NextStep UI** component library - a cross-compatible design system with a distinctive visual identity featuring a purple and neon green color scheme.

The project serves as both a component showcase and a reusable UI library with pre-built, production-ready components that follow exact Figma specifications.

## Development Commands

All commands should be run from the `next/` directory:

```bash
cd next

# Development
npm run dev          # Start dev server at http://localhost:3000

# Production
npm run build        # Build for production
npm start            # Start production server

# Code Quality
npm run lint         # Run ESLint
```

## Architecture & Structure

### Directory Layout

```
next/
├── app/                    # Next.js App Router
│   ├── layout.tsx         # Root layout with font configuration
│   ├── page.tsx           # Homepage - component showcase/demo
│   └── globals.css        # Design system tokens and global styles
├── components/
│   ├── ui/                # Reusable UI components (barrel exported)
│   │   ├── Button.tsx
│   │   ├── LayeredButton.tsx  # Signature 3D button
│   │   ├── ToggleSwitch.tsx
│   │   ├── Input.tsx
│   │   ├── TextArea.tsx
│   │   ├── Select.tsx
│   │   ├── FormField.tsx
│   │   ├── IconButton.tsx
│   │   └── index.ts       # Barrel export
│   └── Navigation.tsx
└── lib/
    ├── utils.ts           # cn() utility for class merging
    └── types.ts           # Shared TypeScript types
```

### Key Architectural Patterns

**Component Organization**
- All UI components live in `components/ui/` and are barrel-exported through `index.ts`
- Import UI components using: `import { Button, Input } from '@/components/ui'`
- Components use TypeScript with React.forwardRef for ref forwarding
- Props extend native HTML element types for full compatibility

**Design System Foundation**
- Design tokens defined as CSS variables in `app/globals.css`
- Tailwind CSS v4 with inline theme configuration
- Two font families: Questrial (headers) and General Sans (body)
- 12-step grayscale system (gray-1 through gray-12)
- Brand colors: purple (#462299), neon-green (#d0e11e), almost-black (#050505)

**Styling Approach**
- Tailwind utility classes for most styling
- `cn()` utility (clsx + tailwind-merge) for conditional class merging
- Inline styles for exact pixel-perfect specifications
- Component-specific styles use template literals for maintainability

**TypeScript Configuration**
- Path alias `@/*` maps to project root
- React JSX uses `react-jsx` transform (Next.js 16 compatible)
- Strict mode enabled

## Design System Reference

### Color Palette

**Brand Colors:**
- Purple: `#462299` (primary brand, buttons, accents)
- Neon Green: `#d0e11e` (CTA, highlights, accent)
- Almost Black: `#050505` (dark text, shadows)

**Grayscale (12-step):**
- Light background: gray-1 (`#E0E0E0`)
- Dark text: gray-12 (`#2B2B2B`)
- Use gray-9 for secondary text, gray-6 for borders

### Typography

**Fonts:**
- Headers: Questrial (400 weight, -0.02em letter-spacing)
- Body: General Sans (400-700 weights available)

**Font Scales:**
- Hero: clamp(3.75rem, 10vw, 6.875rem)
- Display: clamp(2.5rem, 8vw, 6.532rem)
- Base: 1rem (16px)

### Component Specifications

**LayeredButton (Signature Component):**
- Dimensions: 272×71px
- Border radius: 35px
- 3D effect with shadow layer offset
- Press animation reduces shadow
- Default: neon green with black text

**Button:**
- Height: 42px, Border radius: 21px
- 4 variants: primary, secondary, outline, ghost
- Supports loading states, icons (left/right)
- 3 sizes: sm, md, lg

**Form Components:**
- Input/Select: 399×32px, Border radius: 16px, 1px border #9b9b9b
- TextArea: Same styling, supports auto-resize
- FormField: Wrapper for label + helper text + error states

**OAuth Buttons:**
- Size: 162×34px, Border radius: 17px
- Pre-styled for Apple, Google, LinkedIn

**ToggleSwitch:**
- Size: 50.56×23.54px
- Smooth animation on toggle

### Responsive Behavior

- Mobile breakpoint (640px): Base font size reduces to 14px
- Headings scale down on mobile
- Components use relative units for fluid scaling
- Dark mode support via `prefers-color-scheme`

## Component Development Guidelines

**When Creating New Components:**

1. **Location & Exports:**
   - Place in `components/ui/` directory
   - Add to barrel export in `components/ui/index.ts`
   - Use React.forwardRef for ref support

2. **Props & Types:**
   - Extend native HTML element props (e.g., `ButtonHTMLAttributes`)
   - Define custom props in `lib/types.ts` if shared
   - Use JSDoc comments for prop documentation

3. **Styling:**
   - Use design tokens from globals.css (--color-purple, --gray-X, etc.)
   - Apply Tailwind utilities via `cn()` for conditional classes
   - Inline styles for exact Figma specs (dimensions, letter-spacing)
   - Follow established patterns: transition-all, focus-visible rings, hover states

4. **Accessibility:**
   - Include aria-labels for icon-only buttons
   - Ensure keyboard navigation works (focus-visible styles)
   - Add disabled states with proper opacity
   - Use semantic HTML (button, input, etc.)

5. **Animations:**
   - Use transition-all with 200ms duration (--transition-base)
   - Hover: -translate-y-0.5 for lift effect
   - Active: scale-95 or translate-y-0 for press
   - Loading: animate-spin class available

**Example Component Pattern:**

```tsx
'use client' // If using hooks

import React from 'react'
import { cn } from '@/lib/utils'

interface MyComponentProps extends React.HTMLAttributes<HTMLDivElement> {
  variant?: 'default' | 'alternate'
  // ... custom props
}

export const MyComponent = React.forwardRef<HTMLDivElement, MyComponentProps>(
  ({ variant = 'default', className, ...props }, ref) => {
    return (
      <div
        ref={ref}
        className={cn(
          'base-classes',
          variant === 'alternate' && 'alternate-classes',
          className
        )}
        {...props}
      />
    )
  }
)

MyComponent.displayName = 'MyComponent'
```

## Working with the Showcase Page

`app/page.tsx` is a comprehensive demo of all components. When adding new components:

1. Add a new section following the existing structure
2. Include section header with border-b border-gray-4
3. Add component name (h3), description, and usage examples
4. Use consistent spacing (mb-16 for component groups, mb-8 for headers)
5. Match typography styles (font-header, letter-spacing values)

## Common Development Tasks

**Adding a New UI Component:**

1. Create component file in `components/ui/ComponentName.tsx`
2. Export from `components/ui/index.ts`
3. Add type definitions to `lib/types.ts` if needed
4. Add showcase section to `app/page.tsx`
5. Test responsive behavior and accessibility

**Modifying Design Tokens:**

Edit `app/globals.css`:
- CSS variables in `:root` block
- Tailwind theme in `@theme inline` block
- Update both locations for consistency

**Testing Locally:**

```bash
cd next
npm run dev
# Visit http://localhost:3000
# Page hot-reloads on file changes
```

## Important Notes

- Project uses Next.js 16 with React 19
- Tailwind CSS v4 (note: config is in globals.css, not tailwind.config.js)
- All components are client-side by default (add 'use client' if using hooks)
- Path alias `@/` resolves to `next/` directory root
- Font imports: Questrial via next/font, General Sans via Fontshare CDN
- Dark mode is automatic based on system preference
