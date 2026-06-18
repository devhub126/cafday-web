# Clarify Site Positioning via Hero Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Rewrite the global `Hero` component so every non-blog page communicates "咖啡日 is a small studio doing micro-SaaS, efficiency tools, and creative experiments" via three centered lines (name + one-line positioning + tagline).

**Architecture:** Add one `site.subtitle` field to `src/config/config.json` and replace the contents of `src/components/Hero.astro` to render three lines from config. The Hero is rendered by `Base.astro` on all non-blog pages (`{!blogpost && <Hero />}`), so a single component change covers `/`, `/products`, `/about`, `/contact`.

**Tech Stack:** Astro 5, Tailwind CSS, TypeScript, JSON config.

**No test framework is installed in this project.** Verification is done via `npm run build` (catches TypeScript and Astro template errors) and `grep` against the generated `dist/index.html` (catches missing/misrendered text). Both are reproducible and don't require a dev server.

---

## File Structure

| File | Change | Responsibility |
|------|--------|----------------|
| `src/config/config.json` | Modify | Add `site.subtitle` field |
| `src/components/Hero.astro` | Replace | Render three lines from config |

No other files change.

---

## Task 1: Add `site.subtitle` to config.json

**Files:**
- Modify: `src/config/config.json`

- [ ] **Step 1: Read the current config to confirm field placement**

Open `src/config/config.json` and locate the `site` object. The new field goes inside `site`, immediately after `"tagline_en"`, before `"base_url"`. The current top of the file looks like:

```json
{
  "site": {
    "title": "咖啡日",
    "title_en": "Cafday",
    "tagline": "日拱一卒，慢慢成器。",
    "tagline_en": "One step a day, one cup at a time.",
    "base_url": "https://cafday.com",
```

- [ ] **Step 2: Add the new field**

Insert one line after `"tagline_en"` (and before `"base_url"`) so the block becomes:

```json
  "site": {
    "title": "咖啡日",
    "title_en": "Cafday",
    "tagline": "日拱一卒，慢慢成器。",
    "tagline_en": "One step a day, one cup at a time.",
    "subtitle": "一间小工作室，做微 SaaS、效率工具和创作实验。",
    "base_url": "https://cafday.com",
```

Watch the trailing comma on the inserted line — the next line (`"base_url"`) already starts with `"`, so the comma after the new value is required. No other lines change.

- [ ] **Step 3: Verify the JSON is valid**

Run from the project root:

```bash
node -e "JSON.parse(require('fs').readFileSync('src/config/config.json','utf-8')); console.log('ok')"
```

Expected: prints `ok` and exits 0. If it throws a parse error, the comma or quoting is wrong — re-check the inserted line and the surrounding lines.

- [ ] **Step 4: Verify the new field is reachable via the import path used by Hero**

Run:

```bash
node -e "const c=require('./src/config/config.json'); console.log(c.site.subtitle)"
```

Expected: prints `一间小工作室，做微 SaaS、效率工具和创作实验。`

- [ ] **Step 5: Commit**

```bash
git add src/config/config.json
git commit -m "feat(config): add site.subtitle for Hero positioning line"
```

---

## Task 2: Rewrite Hero.astro

**Files:**
- Modify: `src/components/Hero.astro` (replace full contents)

- [ ] **Step 1: Replace the contents of `src/components/Hero.astro`**

Overwrite the file with the following exact contents. Do not add or remove lines.

```astro
---
import config from '@config/config.json';
---

<section class="bg-zinc-50 dark:bg-zinc-900">
  <div class="mx-auto max-w-screen-lg px-4 py-12 sm:px-6 sm:py-20 lg:px-8">
    <div class="mx-auto max-w-3xl text-center">
      <h1 class="text-3xl font-bold tracking-wide text-zinc-900 dark:text-white md:text-5xl">
        {config.site.title}
      </h1>
      <p class="mt-4 text-base text-zinc-700 dark:text-zinc-300 md:text-lg">
        {config.site.subtitle}
      </p>
      <p class="mt-6 text-sm italic text-zinc-500 dark:text-zinc-400 md:text-base">
        — {config.site.tagline}
      </p>
    </div>
  </div>
</section>
```

Notes:
- The em-dash on line 13 is `—` (U+2014), not a hyphen.
- The `—` and `{config.site.tagline}` are separated by a single space inside the same `{}` expression: `— {config.site.tagline}`. No curly braces around the dash.
- All Tailwind classes match the project's existing token set (`text-3xl`, `text-zinc-900`, `dark:text-white`, etc.).

- [ ] **Step 2: Run the build to catch template/import errors**

Run from the project root:

```bash
npm run build
```

Expected: build completes without errors. The Astro build step will fail loudly on:
- A typo in the import path
- A missing field in the imported config (e.g., if `subtitle` wasn't added in Task 1)
- An unclosed Astro/JSX tag

If the build fails, read the error, fix the file, and re-run. Do not proceed to the next step until the build succeeds.

- [ ] **Step 3: Verify the three expected text strings appear in the built homepage**

Run:

```bash
grep -c "咖啡日" dist/index.html
grep -c "一间小工作室，做微 SaaS、效率工具和创作实验。" dist/index.html
grep -c "日拱一卒，慢慢成器。" dist/index.html
```

Expected: each command prints a number greater than 0. The first two should print 1 (one occurrence in the body) or 2 (if also in `<title>`/meta). The third should print at least 1.

Note: the em-dash in the rendered output is part of the visible text, but `grep` for the tagline string above does not include the em-dash, so it matches the tagline line specifically.

- [ ] **Step 4: Verify the Hero is rendered on at least one subpage**

Run:

```bash
grep -c "一间小工作室" dist/products/index.html
grep -c "一间小工作室" dist/about/index.html
grep -c "一间小工作室" dist/contact/index.html
```

Expected: each command prints a number greater than 0. This proves the global Hero is propagating to subpages.

- [ ] **Step 5: Confirm `tagline_en` is not in the rendered Hero on the homepage**

Run:

```bash
grep -c "One step a day, one cup at a time" dist/index.html
```

Expected: prints `0`. (The string may exist elsewhere in the page — e.g., in the manifest or footer — but it must not appear on the homepage. If it does, check the Hero template; the line `<p class="mt-4 text-sm italic text-zinc-500 dark:text-zinc-400 md:text-base">{config.site.tagline_en}</p>` should not be present.)

- [ ] **Step 6: Commit**

```bash
git add src/components/Hero.astro
git commit -m "feat(hero): render three-line site positioning (title + subtitle + tagline)"
```

---

## Self-Review

**1. Spec coverage:**
- AC1 (visit `/`, `/products`, `/about`, `/contact` shows three-line Hero) — Task 2 Step 3 covers `/`, Step 4 covers the other three. ✓
- AC2 (centered, visual hierarchy) — Tailwind classes in Task 2 Step 1 carry `text-center`, `text-3xl`/`md:text-5xl` for h1, smaller sizes below. The build doesn't enforce visual hierarchy, so the engineer should briefly skim the rendered HTML in Task 2 Step 3 to confirm `text-center` is present. ✓
- AC3 (dark mode) — Tailwind `dark:` variants preserved from the original. Engineer should confirm by reading the file; the build does not visually verify dark mode, but a manual `astro dev` check is sufficient (not part of this plan to avoid scope creep). ✓
- AC4 (`subtitle` is the only addition to config.json) — Task 1 Step 2 only adds that line; Step 3 confirms parse. ✓
- AC5 (only `src/components/Hero.astro` is the component file changed) — Task 2 Step 1 is the only component modification. ✓
- AC6 (`tagline_en` remains in config and is not rendered) — Task 1 leaves `tagline_en` untouched; Task 2 Step 5 grep-confirms it doesn't appear in the homepage. ✓
- AC7 (page-level h1s on subpages unchanged) — Out of scope of this plan; no plan step touches them. The engineer should not be tempted to "fix" them as part of this work. ✓

**2. Placeholder scan:** No TBD / TODO / "implement later" / "fill in details" anywhere. All code blocks are complete. All commands have expected output.

**3. Type consistency:** `config.site.subtitle` referenced in Task 1 Step 2 (definition) and Task 2 Step 1 (consumption). Same name throughout. `config.site.title` and `config.site.tagline` referenced in Task 2 Step 1 — both already exist in config. No mismatch.

**4. No gaps found.**
