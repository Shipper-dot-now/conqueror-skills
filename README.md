# SEO Skills for Claude Code, Codex and Cursor: Rank on Google and Get Cited by AI

Free skills that teach your coding agent to do SEO. Start with `seo-audit-fix`: it audits your site for Google and AI search, fixes what it finds in your own code, and opens the pull request once you say yes.

No account. No API key. Nothing to install but the skill. In your project folder, run:

```bash
npx skills add Shipper-dot-now/conqueror-skills --skill seo-audit-fix
```

Then ask your agent: "Audit my site and fix what you find." In Claude Code you can also type `/seo-audit-fix`.

Tested end to end in Claude Code. The same command installs it in Codex and Cursor (`--agent codex` or `--agent cursor`), where full runs are not tested yet.

You need the site's code on your computer and Node.js for the install command. It uses Python 3.8 or newer if you have it, and git plus the GitHub command line tool for the pull request. Without the code it still gives you the audit and suggested patches.

## What seo-audit-fix does

1. **Reads your site and your code.** It obeys robots.txt, reads 25 pages by default and works out where each tag comes from.
2. **Checks 6 things.** AI crawler access, titles and descriptions, schema, internal links, whether each page answers its question first, and which sites get cited for about 10 questions your buyers ask.
3. **Fixes the safe ones on a new branch.** 1 commit per kind of fix, so you can drop any of them.
4. **Proves it.** It builds the site before and after, crawls both and shows what is gone and that nothing new broke.
5. **Asks before it pushes.** You see the diff and the pull request text first.

It never invents reviews, prices or authors. It asks before it touches crawler rules, indexing, URLs or what you say about your product. The citation check is 1 sample from your agent's own web search, not a ranking, and the report says so.

## The other skills

These use live data from [Conqueror](https://conquerorapp.com) and need an account. Each one hands your agent 1 repeatable job: find keywords worth targeting, map them to pages, study a competitor, or rewrite a page to win a term.

### Set up

These skills say which workflow to run; the data comes from the Conqueror MCP server. You need a Conqueror account ([start free](https://conquerorapp.com)) and sign in to it in the browser the first time.

Follow the steps for your agent:

- [Claude Code](https://conquerorapp.com/ai-agents/claude-code/)
- [Codex](https://conquerorapp.com/ai-agents/codex/)
- [Gemini CLI](https://conquerorapp.com/ai-agents/gemini/)
- [GitHub Copilot](https://conquerorapp.com/ai-agents/github-copilot/)
- [VS Code](https://conquerorapp.com/ai-agents/vs-code/)
- [All other agents](https://conquerorapp.com/ai-agents/)

### What they do

Start here if you're new:

| Skill | What it does |
| --- | --- |
| `/conqueror-seo-project-setup` | Sets up a durable local workspace (working folder, site scope, goals, positioning, and Search Console intake) so your agent keeps context between sessions. |
| `/conqueror-seo-coach` | Explains what each workflow does and recommends the next step. Use it when you're not sure what to run. |

Research:

| Skill | What it does |
| --- | --- |
| `/conqueror-keyword-research` | Turns seed topics into a prioritized opportunity set, scored on volume, difficulty, intent, and SERP reality. |
| `/conqueror-keyword-clustering` | Groups keywords into page-level clusters, maps each to an existing or new page, and flags cannibalization. |
| `/conqueror-competitive-landscape` | Maps who wins a market, which content is working, and where the openings are. |
| `/conqueror-competitor-analysis` | Deep dive on one competitor: ranking keywords, content themes, backlinks, weaknesses. |

Act on it:

| Skill | What it does |
| --- | --- |
| `/conquer-keyword` | Rewrites your WordPress site's best-matching page for a target keyword and proposes it as a diff you review before anything goes live. Needs a WordPress connection. |
| `/conqueror-link-prospecting` | Finds link prospects from SERPs and competitor backlinks, digs out public contact paths, and drafts the outreach. |

## How they work

A skill is a markdown file. Your agent reads it when you run the matching slash command, then follows the workflow it describes. `seo-audit-fix` also has 1 small Python script that only reads your site. It needs no packages. You can read every one of these files before you run them, and you should.

The skills never publish, apply, or spend on your behalf without asking. `/conquer-keyword` proposes a diff; applying it is your click in Conqueror.

To learn how skills work in your agent:

- [Claude Code skills documentation](https://docs.claude.com/en/docs/claude-code/skills)
- [OpenAI Skills documentation](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

## As a plugin

This repo is also a plugin. It adds the skills above and the Conqueror MCP server together, so it asks you to sign in. For `seo-audit-fix` alone, use the install command at the top.

## What it connects to

The plugin talks to one endpoint, the Conqueror MCP server at https://winwith.conquerorapp.com/mcp. You sign in to your Conqueror account in the browser. The Conqueror skills run no code on your computer. `seo-audit-fix` runs 1 read-only Python script against your own site. Neither reads your keys.

Bing Webmaster Tools, Ahrefs, Semrush and Moz are optional. You connect them with your own key on the Project settings page in Conqueror, which stores the key and uses it to call that service for you. The skills never ask for a key in chat.

## License

MIT, see [LICENSE](LICENSE).
