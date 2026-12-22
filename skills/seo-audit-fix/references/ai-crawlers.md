# AI crawlers: what each one does

Checked against each company's own page on 22 December 2026. Names change, so reread the source before telling an owner that something is blocked or safe to block.

| robots.txt name | Company | Job | Blocking it means |
|---|---|---|---|
| `OAI-SearchBot` | OpenAI | ChatGPT search | Not shown in ChatGPT search answers, except as a plain link |
| `ChatGPT-User` | OpenAI | Opens a page when a user asks | robots.txt may not apply to it |
| `GPTBot` | OpenAI | Model training | Opts out of training. Not the search bot |
| `Claude-SearchBot` | Anthropic | Search results in Claude | May be seen less in Claude's search |
| `Claude-User` | Anthropic | Opens a page when a user asks | May be seen less in answers |
| `ClaudeBot` | Anthropic | Model training | Opts out of training. Not the search bot |
| `PerplexityBot` | Perplexity | Perplexity search results | May not be listed or linked there |
| `Perplexity-User` | Perplexity | Opens a page when a user asks | Generally ignores robots.txt |
| `Googlebot` | Google | Search, including AI Overviews | Gone from Google Search |
| `Google-Extended` | Google | A setting for Gemini and training, not a crawler | No effect on Google Search, its ranking or AI Overviews |
| `Bingbot` | Microsoft | Bing and Copilot | Out of Bing and out of Copilot's sources |

Sources: https://developers.openai.com/api/docs/bots , https://support.claude.com/en/articles/8896518 , https://docs.perplexity.ai/docs/resources/perplexity-crawlers , https://developers.google.com/crawling/docs/google-extended , https://www.bing.com/webmasters/help/webmaster-guidelines-30fba23a

## Switches outside robots.txt

- **Google:** Search Console, Settings, "Search generative AI" decides whether the site can appear in AI Overviews and AI Mode. It is on by default and does not affect normal ranking. You cannot see it from outside, so ask the owner to look if they never appear there.
- **Page tags:** `nosnippet` keeps a page out of Google's AI answers. `noarchive` keeps it out of Copilot's answers, and `nocache` limits Copilot to the title, address and snippet. The crawl reports these as "ask first".
- **Firewall or CDN:** Cloudflare and others have their own switches for AI bots, which can block a bot that robots.txt allows. The crawl cannot see this. The owner can look at the firewall events and AI bot settings.

## How to talk about it

- **Answer bots and training bots are different.** Blocking `GPTBot`, `ClaudeBot` or `Google-Extended` is a normal choice about training. Report it as information, never as an error, and never suggest it hides the site from ChatGPT search.
- **A blocked answer bot is a "Needs you" item.** Someone may have done it on purpose. Show the exact lines, say who is shut out, and give the change ready to apply.
- **No rule means allowed.** Do not add `Allow` lines for bots that are already allowed.
- **robots.txt may not come from the repo.** Cloudflare can add its own block at the top, and WordPress makes one with no file. If the live file and the repo file differ, say so and do not "fix" the repo file.
- **llms.txt is optional.** Google says Search ignores it. Do not report a missing one as a problem. If one exists, check that its links work.
