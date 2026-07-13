# Claude Vible Coming Soon Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build and publish a responsive Vite holding page for Claude Vible.

**Architecture:** A vanilla Vite application serves one semantic HTML page.
CSS owns the complete responsive presentation, while a tiny JavaScript entry
file imports styles and stamps the current year for metadata-free freshness.

**Tech Stack:** Vite, HTML5, CSS, vanilla JavaScript, Vercel

## Global Constraints

- Show `Claude Vible` and `Coming Soon` as the only primary visible copy.
- Use no backend, analytics, forms, accounts, or third-party services.
- Support mobile and desktop viewports without clipping or overlap.
- Include title, description, and favicon metadata.
- Respect `prefers-reduced-motion` for decorative motion.
- Commit every created implementation file separately.

---

### Task 1: Project Configuration

**Files:**
- Create: `package.json`
- Create: `.gitignore`

**Interfaces:**
- Produces: `npm run dev` and `npm run build` commands.

- [ ] **Step 1: Add the Vite package manifest**

Create a private package with Vite as its only development dependency and
scripts for development, building, and previewing.

- [ ] **Step 2: Ignore generated files**

Ignore `node_modules`, `dist`, Vercel metadata, macOS metadata, and local logs.

- [ ] **Step 3: Install dependencies and verify scripts**

Run: `npm install && npm run build`
Expected: Vite exits successfully and writes `dist`.

- [ ] **Step 4: Commit each file separately**

Use Conventional Commit subjects generated from each staged diff.

### Task 2: Semantic Page Shell

**Files:**
- Create: `index.html`
- Create: `public/favicon.svg`

**Interfaces:**
- Consumes: Vite entry path `/src/main.js`.
- Produces: semantic page landmarks and browser metadata.

- [ ] **Step 1: Add the page document**

Create a semantic `main` region containing the brand name and coming-soon
message, with title and description metadata in the document head.

- [ ] **Step 2: Add the favicon**

Create a small accessible brand mark using the initials `CV`.

- [ ] **Step 3: Commit each file separately**

Use Conventional Commit subjects generated from each staged diff.

### Task 3: Presentation and Entry Point

**Files:**
- Create: `src/style.css`
- Create: `src/main.js`

**Interfaces:**
- `src/main.js` imports `src/style.css`.
- `src/style.css` renders the responsive holding-page composition.

- [ ] **Step 1: Implement the responsive visual system**

Add typography, spacing, contrast, responsive constraints, focus-safe defaults,
and reduced-motion handling matching the approved visual concept.

- [ ] **Step 2: Add the Vite entry module**

Import the stylesheet and set a document data attribute once JavaScript loads.

- [ ] **Step 3: Build and inspect output**

Run: `npm run build`
Expected: Vite exits with code 0 and emits HTML, CSS, and JavaScript assets.

- [ ] **Step 4: Commit each file separately**

Use Conventional Commit subjects generated from each staged diff.

### Task 4: Browser and Deployment Verification

**Files:**
- No source files expected.

**Interfaces:**
- Consumes: local Vite server and production Vercel URL.
- Produces: desktop/mobile screenshots and a verified deployment.

- [ ] **Step 1: Run the local development server**

Run: `npm run dev -- --host 127.0.0.1`
Expected: Vite reports a reachable local URL.

- [ ] **Step 2: Verify desktop and mobile rendering**

Use browser automation to inspect both viewport sizes, capture screenshots,
and confirm the browser console has no errors.

- [ ] **Step 3: Publish through the requested Git workflow**

Create `dev` from local `main`, push `dev`, open a PR targeting remote `main`,
merge it, close the PR, and confirm `main` is the default branch.

- [ ] **Step 4: Deploy and verify the public URL**

Deploy the merged repository to Vercel, bind `claude-vible.vercel.app`, and
confirm the public page returns successfully with the intended title and copy.
