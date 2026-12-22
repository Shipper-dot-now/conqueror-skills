# How to fix each thing, per stack

## Where the tags live

| Stack | Titles, descriptions, canonical | Schema | robots and sitemap | Check it with |
|---|---|---|---|---|
| Next.js App Router | `metadata` or `generateMetadata` in `layout` / `page` | a `<script type="application/ld+json">` in the page component | `app/robots.ts`, `app/sitemap.ts`, or files in `public/` (never both) | `next build && next start` |
| Next.js Pages Router | `next/head` or the project's SEO component | same component | `public/` or `next-sitemap` | `next build && next start` |
| Astro, Nuxt, SvelteKit, Remix | shared layout or head helper | shared layout | `public/` or a plugin | the project's build and preview |
| Plain HTML | each file's `<head>` | same | files at the web root | any static server |
| WordPress | **first find the SEO plugin** (Yoast, Rank Math, AIOSEO, SEOPress print a comment or a `yoast-schema-graph` class in the HTML). If there is one, titles, descriptions and schema belong to it, in wp-admin | the plugin | the plugin or WordPress core | a local WordPress (no Docker needed: WordPress, the official SQLite plugin and `php -S`, kept outside the repo), or `php -l` only and say "not verified" |
| Shopify | `layout/theme.liquid`, `{{ page_title }}`; text in the admin | `snippets/` or theme app blocks | `robots.txt.liquid`; sitemap is automatic | a development theme |
| Built with a visual tool (Webflow, Framer, Wix, Lovable) | the tool's page settings, unless it syncs to a repo | custom code box | tool settings | the tool's preview |

Next.js facts worth remembering: a child page's `openGraph` or `alternates` object **replaces** the parent's, it does not merge. A canonical set in the root layout with a fixed URL makes every page claim to be the homepage. `metadata` cannot be exported from a `"use client"` file: put it in a server `layout` beside it. With a `title.template`, child titles must not repeat the brand.

WordPress facts: a theme should call `wp_head()` and `add_theme_support('title-tag')`, not print its own `<title>`. Escape with `esc_attr()`, `esc_url()` and `wp_json_encode()`. Never add a second meta description or canonical beside a plugin's.

## Fix now

- **Title missing or shared:** write it from the page's own H1 and product name. Most specific words first, brand last. Around 60 characters shows in full.
- **Title and page disagree:** ask. The title is a choice the owner made.
- **Description missing or shared:** 1 or 2 sentences assembled from what the page already says, around 150 characters. Google often writes its own, so this is polish.
- **Canonical missing:** add a self-reference, absolute, with the site's real host and trailing slash habit. **Canonical points somewhere else:** ask.
- **Broken internal link:** find where the page moved. 1 obvious target: fix it. No obvious target: ask. Do not delete the link text.
- **Internal link that redirects:** point it at the final address, unless the redirect does a job (tracking, language, login).
- **Page nothing links to:** add a link where a reader would want it, from a related page or an existing list or footer group. Skip thank-you pages, landing pages for ads, and legal drafts.
- **Weak link text ("read more", "click here"):** change the words or add an `aria-label` that contains the visible words, only where the design allows.
- **Sitemap lists a dead, redirecting or noindex page:** fix the generator, not the output.
- **No sitemap:** add one with the framework's own feature. List only real, indexable pages. Leave out `lastmod` if you do not know the true date.
- **Missing alt on an image that carries meaning:** describe what you can see. Decoration takes `alt=""`. If you cannot see the image, do not guess from the file name.
- **Wrong or doubled `lang` on `<html>`:** common when a template prints a fixed `lang="en"` and the framework or translation plugin prints the right one after it. The browser keeps the first. Remove the fixed one. Say what it helps: screen readers, browser translation and Bing. Google works the language out from the text, so do not promise ranking from it.
- **Missing `lang`, viewport, `og:` tags:** reuse the page's title and description. Only point `og:image` at an image that exists.

## Schema

Add the smallest set that is true. Read the existing blocks first and extend those: never print 2 competing Organization blocks.

| Page | Type | Take the values from |
|---|---|---|
| Homepage | `Organization` (or the right `LocalBusiness` kind if there is a public address) and `WebSite` | name, URL, real logo file, social links already on the site |
| Software product | `SoftwareApplication` | visible name, description, category; `offers` only if the price is on the page |
| Article | `Article` or `BlogPosting` | visible headline, author and dates |
| Physical product | `Product` with `offers` | visible price, currency, stock |
| Questions with visible answers | `FAQPage` | the exact visible questions and answers |
| Deep pages with a visible trail | `BreadcrumbList` | the trail |

- No `aggregateRating` or `review` unless genuine reviews are visible on that page. A business cannot mark up its own collected reviews of itself for stars.
- FAQ markup no longer gives anything extra in Google's results (removed in May 2026), and Google says schema is not needed for its AI answers. It describes the page to machines. Never promise stars, space or citations from it.
- A page with no schema is not an error. Say "could add", and add it only when all values are there.
- Build the JSON from data with a serializer, not by joining strings, and escape `<` as `\u003c` inside the script tag.
- Validate: the crawl parses it. For rich results, the owner can use Google's Rich Results Test.

## Answer-first copy (always "ask first")

Offer the change as before and after. Move the owner's own sentence up if there is one. If you must write one: `[Product] is a [category] for [who] that [does what].` with facts already on the page, no adjectives you cannot prove, and no question-and-answer padding added just for machines. Hidden text is never acceptable.

## Never

Keyword lists in copy, text only bots can see, bulk near-identical pages, links hidden in the footer, schema for things not on the page, or a changed `lastmod` with no real change.
