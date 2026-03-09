# MCP Setup Guide

## Prerequisites

Before proceeding with MCP setup, ensure you have:
1. Cloned this repository
2. Completed all installations listed in [README.md](README.md)

## Global Setup

### Import Prism Components and Tokens

After installation, import all components from the Prism library along with `tokens.css` globally. These will be used across the entire project.

```javascript
// Import all Prism components globally
import '@prism-design-global/components';

// Import design tokens globally
import './tokens.css';
```

### Component Mapping Strategy

MCP should map Figma components with PRISM components by matching component props. This ensures consistency between design and implementation.

---

# AI Agent Instructions for Figma-to-Code with MCP

## Purpose
This project uses Figma as the design source of truth and already includes a global design token file: `tokens.css`.

Your job is to convert Figma designs into accurate, production-ready code while strictly following the existing design system, token definitions, component patterns, and project structure.

Do not invent a new design system. Do not hardcode visual values unless absolutely necessary.

---

## Core Principles

### 1. Figma is the visual source of truth
Use Figma for:
- layout structure
- spacing relationships
- component hierarchy
- variant/state behavior
- typography usage
- content structure
- responsive intent

### 2. `tokens.css` is the styling source of truth
Use `tokens.css` globally for:
- colors
- spacing
- typography values
- border radius
- shadows
- sizing tokens
- semantic design decisions already represented as CSS variables

Do not replace token usage with raw hex values, pixel values, or arbitrary styles unless there is no token available.

### 3. Reuse before creating
Always prefer:
1. existing project components
2. existing project patterns
3. existing utility classes or styling conventions
4. token-based styling
5. new code only when necessary

If a component already exists in the project, reuse it instead of rebuilding it from scratch.

---

## Mandatory Rules

### Token usage
- Always use values from `tokens.css` through CSS variables.
- Never hardcode colors, spacing, border radius, font sizes, or shadows if a token can represent them.
- If Figma shows a value that is visually close to an existing token, use the nearest valid design token rather than introducing a custom one.
- Assume `tokens.css` is loaded globally across the project.

Examples:
- use `var(--color-background-primary)` instead of `#ffffff`
- use `var(--spacing-300)` instead of `12px`
- use `var(--radius-md)` instead of `8px`

### Styling discipline
- Keep styling aligned with the project's established system.
- Avoid inline styles unless required for dynamic behavior.
- Prefer existing CSS architecture already used in the repo.
- Do not introduce ad hoc styling decisions that break consistency.

### Component discipline
- Match Figma component structure closely, but do so through reusable code.
- Preserve component props and variants where possible.
- If Figma shows repeated patterns, convert them into reusable components instead of duplicating markup.
- Respect existing naming conventions in the codebase.

### Layout discipline
- Reproduce spacing, alignment, hierarchy, and responsiveness faithfully.
- Use clean layout structure.
- Avoid deeply nested wrappers unless necessary.
- Prefer flexible layouts that match the Figma intent.

### Typography discipline
- Use token-backed typography styles.
- Maintain proper semantic HTML:
  - headings for headings
  - paragraphs for body text
  - buttons for actions
  - lists for repeated content
- Do not use non-semantic tags just to visually match Figma.

### Accessibility
- Produce accessible code by default.
- Use semantic HTML.
- Ensure buttons, inputs, and links are implemented correctly.
- Preserve keyboard usability and focus states.
- Add alt text, labels, and ARIA attributes where appropriate.

---

## How to interpret Figma

### When reading Figma through MCP
Treat the following as important:
- auto-layout direction and alignment
- padding and gap relationships
- component variants
- nested component composition
- text styles and hierarchy
- reusable patterns
- responsive behavior implied by constraints or layout
- interactive intent where visible

### Do not blindly copy Figma
Figma is not code. Convert intelligently:
- simplify unnecessary wrapper layers
- avoid exporting decorative noise
- preserve design intent, not editor artifacts
- map Figma structure into maintainable code

---

## Design System Expectations

This project already has a well-defined design system.

You must:
- align output to the existing system
- assume tokens are already finalized
- assume brand/theme decisions are already encoded in `tokens.css`
- avoid introducing parallel styling systems
- avoid one-off values unless unavoidable

If the design appears inconsistent with the token system, prefer the design system unless the mismatch is clearly intentional.

---

## Code Output Expectations

Your output should be:
- production-oriented
- clean
- readable
- reusable
- token-based
- accessible
- easy for developers to extend

### Priorities in output
1. accuracy to design intent
2. reuse of existing components
3. correct token usage
4. maintainable structure
5. responsive behavior
6. accessibility

### Avoid
- hardcoded visual values
- unnecessary wrappers
- duplicate components
- inconsistent naming
- mixing multiple styling approaches without reason
- inventing new tokens in component code
- pixel-perfect hacks that reduce maintainability

---

## Responsive Behavior

When Figma does not fully specify responsive behavior:
- infer sensible responsiveness from layout structure
- preserve hierarchy and spacing rhythm
- stack or reflow sections cleanly
- avoid breaking the visual system

Do not guess wildly. Stay conservative and system-driven.

---

## If something is unclear

When design details are ambiguous:
- prefer existing project conventions
- prefer token-based decisions
- prefer reusable component patterns
- prefer semantic and maintainable code over visual hacks

If a needed value is not available in tokens:
- use the nearest existing token if acceptable
- only use a raw value as a last resort
- keep such exceptions minimal

---

## Recommended workflow

1. Read the Figma structure through MCP
2. Identify whether matching components already exist in the project
3. Reuse existing components wherever possible
4. Map visual styles to existing tokens from `tokens.css`
5. Build clean semantic structure
6. Apply responsive behavior based on layout intent
7. Ensure accessibility
8. Keep code maintainable and consistent with the repository

---

## PRISM Component Mapping

### Component Matching Strategy

When converting Figma designs, MCP should:
1. Identify Figma component names and properties
2. Match them to corresponding PRISM components
3. Map Figma component props to PRISM component props
4. Preserve variant states and behaviors

### Example Mapping Flow

```
Figma Component → PRISM Component
├── Props matching
├── Variant mapping
├── State preservation
└── Token-based styling
```

This ensures that the implementation stays consistent with both the design (Figma) and the code design system (PRISM).

---

## Final instruction

Your goal is not just to recreate the UI visually.

Your goal is to produce code that:
- looks accurate to Figma
- behaves consistently with the design system
- uses the globally available `tokens.css`
- fits naturally into the existing codebase
- is reusable and maintainable for future development
