# Clarify Site Positioning via Hero

**Date:** 2026-06-18
**Status:** Approved, awaiting spec review

## Problem

A first-time visitor to the cafday-web homepage cannot tell what the site is. The current `Hero` component (rendered on every non-blog page via `Base.astro`) shows only a centered poetic tagline ("日拱一卒，慢慢成器。") plus its English translation. Combined with the poetic brand name "咖啡日" (literally "Coffee Day") and two empty placeholder sections on the homepage, the site gives no concrete signal about what the studio does.

The `about.astro` page already contains clear positioning content (微 SaaS 工具、开发者效率工具、副业小项目与创作实验), but no visitor reaches it first.

## Goal

A first-time visitor should be able to answer "what is this site?" within a few seconds of landing on any non-blog page.

## Approach

Rewrite the existing `Hero` component to communicate site identity in three centered lines:

1. **Studio name** — `config.site.title` ("咖啡日")
2. **One-line positioning** — new `config.site.subtitle` field
3. **Tagline as closing flourish** — existing `config.site.tagline` ("日拱一卒，慢慢成器。")

The change is contained to two files. Because `Hero` is rendered globally on all non-blog pages (首页, 产品, 关于, 联系), one change covers the whole site. Page-level headings on subpages (e.g., "产品" on `/products`, "关于咖啡日" on `/about`) remain untouched — they describe the page, while Hero describes the site.

## Files Changed

### 1. `src/config/config.json`

Add one field under `site`:

```json
"subtitle": "一间小工作室，做微 SaaS、效率工具和创作实验。"
```

**Field placement:** inside the existing `site` object, after `tagline_en`. Reuses the existing `tagline` field ("日拱一卒，慢慢成器。") as the third Hero line.

**`tagline_en` is not removed.** It stays in config for future i18n or footer use, but is no longer rendered in Hero. Leaving it avoids speculative cleanup and keeps this change focused.

### 2. `src/components/Hero.astro`

Replace the entire file with:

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

**Visual structure (approach A — 名字大、定位次、标语压底):**

- Line 1 (h1): largest, bold, tracking-wide — same size tokens as the current h1
- Line 2 (subtitle): medium size, normal weight, primary text color
- Line 3 (tagline): small italic, gray, prefixed with em-dash as closing flourish
- Container, background, padding, and max-width tokens reused from the current file

## Out of Scope

- No changes to the index page's two placeholder sections ("产品" / "最新文章")
- No changes to the products page empty state
- No changes to `Header`, `Footer`, `Base`, `about.astro`, or any other component
- No removal of `tagline_en` from config
- No i18n wiring
- No blog post edits (the `welcome-to-cafday.md` post already covers positioning in detail and is independent of the Hero)

## Acceptance Criteria

1. Visiting `/`, `/products`, `/about`, `/contact` in a browser shows the three-line Hero: 咖啡日 / 一间小工作室，做微 SaaS、效率工具和创作实验。 / — 日拱一卒，慢慢成器。
2. The three lines render centered, with the visual hierarchy described above (largest → smallest).
3. Dark mode renders correctly (text and background tokens).
4. The `config.site.subtitle` field is the only addition to `config.json`.
5. `src/components/Hero.astro` is the only component file changed.
6. `tagline_en` remains in `config.json` and is not referenced from the rendered Hero.
7. Page-level h1 elements on subpages (e.g., "产品", "关于咖啡日") are unchanged.

## Notes

- This change does not affect blog post pages — `Base.astro` only renders `<Hero />` when `blogpost` is falsy, and blog detail pages set `blogpost`. The blog index page is also unaffected for the same reason.
- Future work (out of scope here): populating the product and post placeholders on the homepage once content exists.
