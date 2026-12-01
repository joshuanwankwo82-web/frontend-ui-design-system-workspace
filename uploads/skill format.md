---
name: 

description: 

---

# 


## Overview



## When to Use

- 

## Verify With What the Project Has



## Component Architecture

### File Structure



### Component Patterns

**Prefer composition over configuration:**

```tsx
// Good: Composable


// Avoid: Over-configured

```

**Keep components focused:**

```tsx
// Good: Does one thing

```

**Separate data fetching from presentation:**

```tsx
// Container: handles data


// Presentation: handles rendering

```

## State Management

**Choose the simplest approach that works:**

```

```

**Avoid prop drilling deeper than 3 levels.** 

## Design System Adherence

### Reference-led UI quality



### Avoid the AI Aesthetic



### Spacing and Layout

Use a consistent spacing scale. Don't invent values:

```css
/* Use the scale: 0.25rem increments (or whatever the project uses) */
/* Good */        /* 16px */
/* Good */         /* 12px */
/* Bad */         /* Not on any scale */
/* Bad */    /* Not on any scale */
```

### Typography



### Color



## Accessibility (WCAG 2.1 AA)

Every component must meet these standards:



### Keyboard Navigation

```tsx

```

### ARIA Labels

```tsx
// Label interactive elements that lack visible text


// Label form inputs


// Or use aria-label when no visible label exists

```

### Focus Management

```tsx
// Move focus when content changes


  // Trap focus inside dialog when open

```

### Meaningful Empty and Error States

```tsx
// Don't show blank screens

```

## Responsive Design

Design for mobile first, then expand:

```tsx
// Tailwind: mobile-first responsive

```

Test at these breakpoints: 320px, 768px, 1024px, 1440px.

## Loading and Transitions

```tsx
// Skeleton loading (not spinners for content)


// Optimistic updates for perceived speed

```

## See Also

For detailed accessibility requirements and testing tools, see 

## Common Rationalizations

| Rationalization | Reality |


## Red Flags

- 

## Verification

After building UI, check what you can with the project's own tooling, and review the rest against this list. Don't add dependencies or install toolchains only to verify; say which checks you couldn't run.

- [ ] Component renders without console errors
- [ ] All interactive elements are keyboard accessible (Tab through the page)
- [ ] Screen reader can convey the page's content and structure
- [ ] Responsive: works at 320px, 768px, 1024px, 1440px
- [ ] Loading, empty, error, success, and permission states handled when applicable
- [ ] Follows the project's design system (spacing, colors, typography)
- [ ] The rendered result passes a final UI-specific finish-gate review
- [ ] No accessibility warnings in dev tools or axe-core
