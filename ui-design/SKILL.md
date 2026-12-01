---
name: ui-design-research
description: Use when designing or building a UI, page or component where visual quality matters. Researches real websites first, writes a DESIGN.md, then implements and reviews the result in a browser.
---

# UI Design Research and Implementation

Produce distinctive, high-quality UI by studying real websites before designing, fixing a visual direction before coding, and checking the result by looking at it.

## Core principle

Real websites are inspiration, not templates. Work out why a reference is effective and apply that reasoning to this product. Never reproduce a reference's layout wholesale, and never reuse its logos, copy, images or brand assets.

Do the steps in order. Do not write UI code before `DESIGN.md` exists and the user has chosen a direction.

## Before you start

Confirm what you are building. You need:

- The product, its purpose and its audience.
- The scope: which pages, components or journeys.
- The tech stack and any existing design system, brand assets or constraints.
- Any reference URLs the user already has in mind.

If the project already has a `DESIGN.md` or design tokens, read them first. Extend what exists rather than replacing it, unless the user asks for a redesign.

Ask only for what you cannot find in the request or the codebase.

## 1. Research

**Gather references.**

- If the user gave URLs, use those.
- If not, find 3 to 5 relevant references. Search design libraries such as Awwwards, Mobbin and Subframe, plus well-regarded products in the same category. Prefer references that match the product type (for example a B2B dashboard, not a portfolio site, when building a dashboard).
- Tell the user which references you picked and why, in one line each.

**Inspect each reference with browser tools.** Use whatever is available: Playwright, a browser MCP, or a built-in browser. For each one:

- Open the pages and components relevant to the scope. Skip the rest.
- Take screenshots at desktop (about 1440px wide) and mobile (about 390px wide).
- Inspect computed styles for real values: font families, sizes, weights, line heights, colours, spacing, radii, shadows.
- Interact with the page. Hover, scroll, open menus and resize, so you see states, transitions and responsive behaviour.
- Walk through the relevant user journey, not just the landing page.

Save screenshots to `design/references/` with clear names, for example `stripe-pricing-desktop.png`.

If no browser tool is available, say so. Fall back to fetching the pages and reading their HTML and CSS, and note in `DESIGN.md` that the research was not visual.

## 2. Analyse

For each reference, record what you observed and why it works.

- **Typography:** families, scale, weights, line height, how hierarchy is created.
- **Colour:** palette, how accent colour is rationed, contrast, light and dark handling.
- **Spacing:** base unit, rhythm, density.
- **Layout:** grid, composition, alignment, use of white space, visual hierarchy.
- **Components:** buttons, forms, cards, navigation, tables, empty states.
- **Interaction:** hover and focus states, feedback, patterns for key tasks.
- **Motion:** what animates, duration, easing, and what purpose it serves.
- **Responsive behaviour:** breakpoints, what collapses, what is dropped on mobile.

For every notable choice, write the reason it is effective. "Large type" is an observation. "One oversized headline with everything else small, so the eye has a single entry point" is a principle you can reuse.

Then note what the references share, where they differ, and what does not suit this product.

## 3. Write DESIGN.md

Create `DESIGN.md` at the project root (or update the existing one). Keep it specific enough that someone could build from it without seeing the references.

```markdown
# Design: <project name>

## Visual direction
Two or three sentences on the intended look and feel, and who it is for.

## Principles
3 to 6 principles, each with a one-line reason.

## Tokens
- Colour: named roles with values (background, surface, text, muted, accent, border, states)
- Typography: families, type scale, weights, line heights
- Spacing: base unit and scale
- Radius, shadow, border
- Motion: durations and easings
- Breakpoints

## Components
Guidelines for each component in scope: structure, variants, states, do and don't.

## Patterns to follow
Specific, with the reference each came from.

## Patterns to avoid
Specific, with the reason.

## References
URL, what was taken from it, and the screenshot paths.
```

Fill the Tokens section in at step 4, once a direction is chosen. Express tokens in the project's own format where one exists (CSS variables, Tailwind theme, theme file).

## 4. Explore design directions

Propose 2 or 3 clearly different directions. They should differ in character, not just colour. For each one give:

- A short name and a one-sentence summary.
- Typography, colour and layout approach.
- Which references and principles it draws on.
- Why it fits this product and audience, and its main trade-off.

Recommend one. Then stop and let the user choose before going further. If the user is not available, pick the recommended direction and state that at the top of your work.

Once a direction is chosen, complete the tokens and component guidelines in `DESIGN.md`.

## 5. Implement

Build the UI from `DESIGN.md`.

- If a design or front-end skill is available (for example Impeccable or a frontend-design skill), load it and use it alongside this one. `DESIGN.md` remains the source of truth.
- Define tokens once and use them everywhere. No one-off hex values or magic spacing numbers.
- Follow the project's existing stack, component library and conventions.
- Build all states: hover, focus, active, disabled, loading, empty and error.
- Build responsive behaviour from the start, not as a later pass.
- Meet accessibility basics: contrast, visible focus, keyboard use, semantic HTML, reduced-motion support.

**Avoid generic AI design patterns**, unless `DESIGN.md` deliberately calls for one:

- Purple or blue gradients on white as the default look.
- The same default font stack and centred hero used everywhere.
- Every section as a grid of identical rounded cards with an icon on top.
- Glassmorphism, glows and heavy shadows used as decoration.
- Emoji as icons.
- Animation that serves no purpose.

**Avoid unnecessary complexity.** Every element should earn its place. If removing something does not hurt the page, remove it.

## 6. Review and iterate

Do not judge the work from the code alone. Look at it.

1. Run the UI and open it in a browser.
2. Take screenshots at desktop (about 1440px) and mobile (about 390px). Add tablet if the layout changes there.
3. Compare them side by side with the reference screenshots and with `DESIGN.md`.
4. Check:
   - Does it match the chosen direction and tokens?
   - Is the hierarchy clear at a glance?
   - Are spacing and alignment consistent?
   - Do all states and interactions work?
   - Does anything overflow, wrap badly or break on mobile?
   - Is it usable: readable text, clear actions, adequate tap targets and contrast?
   - Does it look distinctive, or does it look like a generic template?
   - Has it drifted too close to copying any single reference?
5. List the issues, fix them, and screenshot again.

Repeat until no significant issues remain. Two or three rounds is normal. If you are still finding the same issues after that, stop and tell the user what is unresolved.

If a decision changed during the build, update `DESIGN.md` so it matches what was shipped.

## Finishing

Give the user:

- The final screenshots (desktop and mobile).
- The location of `DESIGN.md`.
- A short note on the direction taken and any known gaps.
