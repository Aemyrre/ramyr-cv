# ramyr-cv ? Learning and Migration Log

## Current direction ? 2026-12-13
- Rebuild the real portfolio on v.2.0; developer owns implementation and mentor provides focused guidance and reviews.
- Keep the original worktree as a read-only reference.
- Use a JSON content source, TypeScript contracts, semantic React components, and plain CSS.
- Keep presentation and section anchor IDs in code. Stable content IDs can support React keys.
- Proposed folders are guidance, not a requirement to create every component immediately.
- No source migration or assignment completion is claimed by this documentation transfer.

## Learning continuity
The prior conversation covered typed props, list keys, component composition, optional properties, conditional rendering, immutable array updates, reusable helpers, controlled search inputs, callback props, derived data, local versus lifted state, mounting/unmounting, disclosure accessibility, result status messages, and useRef for focus. These are learning history, not verification of the new repository.

## Next small step
Agree the first JSON content shape and inspect the target build setup before the developer implements the React shell and first section. Sorting was proposed in the learning project but not reviewed as completed.

## Historical learning log
The record below is copied unchanged from the learning repository. Its assignment statuses and next actions are historical, not the active rebuild roadmap.

---

# React Portfolio — Learning Log

> Purpose: Track learning progress, implementation reviews, decisions, and next steps. This is not proof that repository code currently satisfies an assignment; verify against the actual files.

## Project context
- Stack: React, TypeScript, Vite, ESLint, plain CSS.
- Scope: Frontend-only single-page developer portfolio.
- Learning approach: Developer implements assignments; Codex mentors and reviews before marking them complete.
- Explanations should favor vanilla JavaScript comparisons and define unfamiliar terms.

## Milestone tracker

| Milestone | Status | Evidence / notes |
| --- | --- | --- |
| 1. React foundations | Discussed | Vite structure, JSX, `StrictMode`, `useState`, state snapshots, batching, updater functions, closures. |
| 2. Developer introduction | Reviewed and accepted | Typed `DeveloperIntroduction` props: `name`, `title`, `description`. |
| 3. Navigation fundamentals | Reviewed and accepted | Typed navigation items, `.map()`, stable `key={href}`, anchor IDs versus React keys. |
| 4. Semantic page structure | **In progress — not yet reviewed** | Build header/nav, main with introduction and section placeholders, footer, working anchor targets, minimal CSS. |
| 5. CSS layout and responsiveness | Planned | Flexbox, Grid, responsive layout, CSS organization. |
| 6. Portfolio content and component reuse | Planned | Typed data, composition, appropriately reusable components. |
| 7. Interactivity | Planned | Events, state, conditional rendering, accessibility. |
| 8. Quality and deployment | Planned | Testing, refactoring, build, hosting, Git workflow. |
| 9. Backend | Deferred | Only with a concrete need and explicit approval. |

## Current assignment: Semantic page structure

### Acceptance criteria
- [ ] Page header contains navigation with a `<nav>` landmark.
- [ ] One `<main>` contains the introduction and About, Skills, Projects, and Contact sections.
- [ ] Each navigation `href="#..."` has a matching unique section `id`.
- [ ] Headings follow a sensible hierarchy.
- [ ] Footer exists.
- [ ] CSS provides basic readability and spacing without premature polish.
- [ ] `Navigation` and `DeveloperIntroduction` remain separate components.
- [ ] Developer can explain contextual `<header>` semantics and whether a separate layout component is warranted.
- [ ] Reviewer has inspected the current repository and accepted the implementation.

### Questions to explore
1. Should `DeveloperIntroduction` contain a contextual `<header>` even if the page already has a site-level `<header>`?
2. Is `PortfolioLayout.tsx` useful at the current complexity, or premature abstraction?
3. Why must navigation fragments (`#about`) match DOM IDs rather than React `key` props?

## Review history

### Earlier reviews (from mentorship discussion)
- **DeveloperIntroduction:** Accepted after refactoring to receive typed props instead of relying on a local developer object.
- **Navigation:** Accepted after implementing a typed list mapped to anchor elements with stable keys. Noted that section IDs still need to match the navigation targets.

### Current review
- **Status:** Awaiting submission of updated `App.tsx`, `Navigation.tsx`, and CSS.
- **Do not infer completion from this log.** Inspect code before checking off acceptance criteria.

## Decisions
- Use plain CSS; no styling framework for now.
- No React Router for same-page anchor navigation.
- No backend, API, authentication, or database until justified.
- Avoid extracting placeholder sections into separate components prematurely.
- Learning assignments remain developer-owned; Codex should not implement them without explicit authorization.

## Next action
Developer implements Assignment 3. Codex reviews for blocking issues, non-blocking improvements, reasoning, and verification. Update this log **only after review and with explicit permission**.

## Log maintenance protocol
When explicitly authorized to update this file:
1. Inspect the relevant repository changes and any validation results.
2. Record the date, milestone, files reviewed, findings, and outcome.
3. Mark an assignment completed only after acceptance, not after code generation.
4. Keep unresolved issues visible and update the next action.
5. Avoid rewriting historical entries or inventing completed work.
