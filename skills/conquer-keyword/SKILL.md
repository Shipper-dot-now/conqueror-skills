---
name: conquer-keyword
description: "Conquer a keyword: rewrite the connected WordPress site's best-matching page for it — or write a new page when nothing covers it — and propose the change for human review. Use to turn a target keyword into an actual page edit. Requires a connected Conqueror MCP server and a WordPress connection."
---

# Conquer a Keyword

## Goal

Take one target keyword and improve the connected WordPress site's best-matching page for it — better title, excerpt, structure, and content, matched to search intent — then propose the rewrite for human review. When the site has no page worth improving for the keyword, write a new one instead. Proposing changes nothing on the site: the user reviews it in Conqueror and decides whether to apply it.

## Required inputs

- `projectId`
- The target keyword
- Optionally, a specific post/page to improve. Otherwise pick the best match.

If `projectId` is missing, use `list_projects` first. If the project has no WordPress connection, stop and tell the user to connect one in the project's settings page (Site URL + application password).

## Conqueror MCP tools

- `list_wordpress_posts`: find candidate posts and pages (search by keyword). Includes drafts, and covers both content types — which is also how you confirm a gap before proposing a new page.
- `get_wordpress_post`: read the current title, excerpt, and body of the target post. The body is **raw editor content** — it may contain Gutenberg block comments (`<!-- wp:… -->`) and shortcodes.
- `get_serp_results`: see what currently ranks for the keyword.
- `get_keyword_metrics`: optional: attach volume/difficulty/intent to the keyword when useful context. If the user connected their own Ahrefs, Semrush or Moz key, `ahrefs_keywords_overview`, `semrush_keywords_overview` or `moz_keywords_overview` gives their numbers instead (their own API units or Moz rows, never Conqueror credits; on a "not connected" reply, fall back without retrying). Say which source the numbers came from.
- `propose_wordpress_revision`: store the rewrite for review. Pass the post's `postId`; the current version is snapshotted so the user gets a diff and can roll back after applying.
- `list_wordpress_categories`: the site's post categories, most-used first. Call it before proposing a new **post** so it is filed under one that already exists. Posts only — pages have no categories, and you cannot create one.
- `propose_wordpress_page`: store a **new** post or page for review, for a topic nothing on the site covers. Nothing is created on the site — the user reviews it and chooses whether it is created as a draft or published.

- `bing_submit_urls`: only when Bing Webmaster is connected. Asks Bing to crawl a URL, which also feeds Copilot. Free, within the site's daily quota.

You cannot apply, publish, create, or roll back anything. Those are the user's clicks in Conqueror.

## Workflow

1. **Find the target page.** `list_wordpress_posts` with the keyword as search. If one post is clearly the best match, use it; otherwise show the top candidates and ask the user to pick. Read it with `get_wordpress_post`.
2. **Understand the competition.** `get_serp_results` for the keyword; read 2-3 top-ranking pages to see the depth, structure, and subtopics that win. Note the dominant search intent (informational, commercial, transactional).
3. **Rewrite for the keyword.**
   - Title: include the keyword naturally, match intent, stay compelling.
   - Excerpt: a meta-description-quality summary (~150 chars) with the keyword.
   - Content: clear heading hierarchy (keyword in the lead), cover the gaps competitors expose, keep the site's voice, preserve real links and images. Improve what exists — do not pad with fluff or invent facts, prices, or statistics.
   - Preserve any block comments and shortcodes that were in the original, or the post loses its structure when the change is applied.
4. **Show before/after.** A compact comparison of title, excerpt, and structure plus the key content changes, with a one-line rationale per change.
5. **Propose it.** `propose_wordpress_revision` with the post's `postId`. Give the user the returned review link, and say plainly that nothing on the live site has changed yet.

## When there is no page to improve

If step 1 turns up nothing that genuinely fits — a real gap, not a page you would rather not work with — write the page instead of stretching an unrelated one to fit. Do step 2's SERP research either way, then call `propose_wordpress_page`:

- **Type**: `page` for evergreen commercial or reference content, `post` for dated editorial.
- **Slug**: this is the URL. Choose it deliberately — re-proposing with the same slug replaces your earlier proposal, while a different slug is a second page the user could create by mistake.
- **Category** (posts only): call `list_wordpress_categories` and pass the closest match on topic as `categoryId`. Decide it yourself rather than asking, and leave it off only when nothing on the list fits — a forced match is worse than none. Passing one for a `page` is an error.
- **Content**: the full body, ideally as Gutenberg block markup so it stays editable as blocks.

Tell the user that nothing was created and that they choose draft or published when they create it. Don't warn them off it — a draft is private, and the review page can take the page down again into the WordPress trash — so mention removal only if they ask.

## Writing style

These rules govern every sentence of prose you write for the site: titles, excerpts, bodies, and rationales. (Kept in sync with `src/server/features/sam/writingStyle.ts` — edit both together.)

- Never use an em dash (—) or an en dash (–) as sentence punctuation. Use a comma, a period, a colon, or parentheses.
- Never use these words and phrases: delve, leverage, robust, seamless, elevate, unlock, harness, supercharge, game-changer, "navigate the landscape", "in today's world", "in today's fast-paced world", "it's important to note", "it's worth noting", "serves as", "stands as a testament".
- No formula structures: no binary contrasts ("Not X. Y."), no negative listings ("Not a X. Not a Y. A Z."), no self-posed rhetorical questions ("The result? ..."), no dramatic one-word fragments, no "whether you're a X or a Y" ranges.
- No throat-clearing: never open with a meta sentence about what the text will cover, and never restate a heading as the first sentence under it.
- Active voice with a real subject. Name the specific thing instead of writing a vague declarative.
- These rules change phrasing only. Target keywords, heading text and hierarchy, document structure, links, images, Gutenberg block comments, and shortcodes follow the content rules above, never the style rules: do not add, drop, or reword any of them to satisfy style.

## Output

- Before/after summary (title, excerpt, structure, key changes with rationale)
- The review link returned by the propose tool
- One-line next step: review it and either apply it to the original post, or create the new page as a draft
- If Bing Webmaster is connected: offer to submit the live URL with `bing_submit_urls` once the change is applied or published
