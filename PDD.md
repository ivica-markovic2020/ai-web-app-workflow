# PDD v1.1 — AI Web App Workflow Guide (Sample)

## Goal
Single-page reference hosted on GitHub Pages teaching a repeatable AI web app workflow, built using that exact workflow.

## Stack & Design
- Single `index.html` via Tailwind CSS Play CDN + vanilla JS (zero build step).
- `shadcn/ui` Zinc aesthetic: `1px` borders, high-contrast type, Light/Dark toggle (`localStorage`), one-click Copy buttons.
- Mobile-first responsive layout (375px+ screens, stacked mobile grids, comfortable touch targets, no horizontal scroll).

## Sections
1. **Header:** Title, workflow badge, "View Source" repo link, Light/Dark toggle.
2. **Section 1 — The 4-Step AI Build & Iteration Flow:**
   - **Step 1:** Iterative MVP PDD chat + copyable starter prompt.
   - **Step 2:** Strict PDD build + copyable guardrail prompt.
   - **Step 3:** Ship `v1` to GitHub `main`, nesting **GitHub Account & Free Hosting Setup** as a sub-step (account creation + `Copy github.com`, email privacy + CLI push block toggles, public repo + GitHub Pages deploy, public-repo secret warning against MYOB/CRM/AI API keys, and Optional AI Sync for ChatGPT/Codex + embedded YouTube walkthrough).
   - **Step 4:** Branch iteration (one small change per branch/commit) + GitHub rollback/diff safety net + copyable `v1.1` Branch Iteration Prompt.
3. **Section 2 — The UI Stack:** Note that this page uses this exact stack (`Tailwind CSS` Play CDN for lightweight single-file apps + `shadcn/ui`), why each is used, and copyable URLs + mobile-ready UI styling prompt.
4. **Footer:** Version label updated to `v1.1`.

## Changelog (v1.1)
- Moved "GitHub Account & Free Hosting Setup" inside Step 3 as a sub-step and renumbered top-level sections (`1` → `2`).
- Added copyable `v1.1` Branch Iteration Prompt to Step 4.

## Non-Goals
No frameworks/bundlers (`npm`, React), multi-page routing, or tracking scripts.
