# PDD v1.0 — AI Web App Workflow Guide (Sample)

## Goal
Single-page reference hosted on GitHub Pages teaching a repeatable AI web app workflow, built using that exact workflow.

## Stack & Design
- Single `index.html` via Tailwind CSS Play CDN + vanilla JS (zero build step).
- `shadcn/ui` Zinc aesthetic: `1px` borders, high-contrast type, Light/Dark toggle (`localStorage`), one-click Copy buttons.
- Mobile-first responsive layout (375px+ screens, stacked mobile grids, comfortable touch targets, no horizontal scroll).

## Sections
1. **Header:** Title, workflow badge, "View Source" repo link, Light/Dark toggle.
2. **GitHub & ChatGPT Setup:** Account creation, email privacy + CLI push block toggles, public repo + GitHub Pages deploy, public-repo secret warning (e.g., never commit MYOB/CRM API keys), connecting ChatGPT/Codex to GitHub, and embedded YouTube walkthrough.
3. **4-Step AI Flow:** (1) Iterative MVP PDD chat + starter prompt, (2) Strict PDD build + guardrail prompt, (3) Ship `v1` to `main`, (4) Branch iteration (one small change per branch/commit) + GitHub rollback/diff safety net.
4. **UI Stack:** Note that this page uses this exact stack (`Tailwind CSS` Play CDN for lightweight single-file apps + `shadcn/ui`), why each is used, and copyable URLs + mobile-ready UI styling prompt.

## Non-Goals
No frameworks/bundlers (`npm`, React), multi-page routing, or tracking scripts.
