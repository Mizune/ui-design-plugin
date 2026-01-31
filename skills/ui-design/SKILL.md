---
name: ui-design
description: >
  AI-driven iterative UI design workflow. Use when the user wants to design a UI,
  create a mockup, prototype a screen layout, or iterate on visual design.
  Triggers: "UIデザイン", "画面設計", "モック作って", "デザイン考えて",
  "UI design", "mockup", "prototype", "wireframe", "screen layout".
---

# UI Design Workflow

Iterative UI design: research → feedback → mockup → preview → refine.

## Phase 1: Requirements

Gather from user (keep brief, 3-5 questions max):
- What screen/feature? (e.g., "event list page", "settings modal")
- Target platform? (mobile / desktop / responsive)
- Vibe or style keywords? (minimal, playful, corporate, dark mode, etc.)
- Any existing design system or brand colors?
- Reference apps or sites they like?

## Phase 2: Reference Research

1. Use `web_search` to find UI inspiration:
   - Query: `"{screen type}" UI design {style keywords} dribbble OR behance`
   - Query: `"{app type}" mobile app UI {platform}` 
   - Aim for 5-10 diverse results
2. Present image URLs to user with brief descriptions
3. Ask: "Which direction do you like? Any specific elements to keep/drop?"

If web_search unavailable, ask user to share screenshots or describe references.

## Phase 3: Generate Mockup

1. Read `assets/template.html` for the base template
2. Generate a single HTML file using:
   - **Tailwind CSS** (CDN) for styling
   - **Inline SVG or Heroicons** for icons (no external icon deps)
   - **Realistic placeholder content** (not "Lorem ipsum" — use domain-appropriate text)
   - **Mobile-first** if target is mobile/responsive
3. Write to workspace: `ui-mockups/{feature-name}/v{N}.html`

### Design Quality Checklist
- [ ] Consistent spacing (use Tailwind spacing scale)
- [ ] Clear visual hierarchy (headings, contrast, whitespace)
- [ ] Interactive states shown (hover, active, disabled) where relevant
- [ ] Accessible contrast ratios (avoid light gray on white)
- [ ] Responsive if required (test at 375px and 1024px)

## Phase 4: Preview & Iterate

1. Display mockup using `canvas` (present action with file URL) or `browser` (navigate)
2. Take screenshot for self-review — check against quality checklist
3. Share with user and ask for feedback
4. On feedback:
   - Apply changes to HTML
   - Save as next version: `v{N+1}.html`
   - Re-preview and re-screenshot
5. Repeat until user approves

### Iteration Tips
- Keep all versions (don't overwrite) so user can compare
- Small incremental changes > big rewrites
- If user says "もうちょっと○○" — make a subtle adjustment, not a redesign

## Phase 5: Output

Once approved, offer these deliverables:
1. **Final HTML mockup** — the approved version
2. **Design spec** — colors, fonts, spacing, component list (Markdown)
3. **Implementation code** — if requested, convert to target framework:
   - Jetpack Compose (`@Composable` functions)
   - Vue/Nuxt (SFC components)
   - React (JSX components)
   - SwiftUI views

## File Organization

```
ui-mockups/
└── {feature-name}/
    ├── v1.html
    ├── v2.html
    ├── ...
    ├── final.html
    └── spec.md
```
