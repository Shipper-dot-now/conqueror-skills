# Conqueror Agent Skills

SEO workflows for Claude Code, Codex, and other AI agents that support `SKILL.md`.

Each skill hands your agent one repeatable job — find keywords worth targeting, map them to pages, study a competitor, rewrite a page to win a term — using live data from [Conqueror](https://conquerorapp.com).

## Set up

The skills say which workflow to run; the data comes from the Conqueror MCP server. You need a Conqueror account ([start free](https://conquerorapp.com)) and sign in to it in the browser the first time.

Follow the steps for your agent:

- [Claude Code](https://conquerorapp.com/ai-agents/claude-code/)
- [Codex](https://conquerorapp.com/ai-agents/codex/)
- [Gemini CLI](https://conquerorapp.com/ai-agents/gemini/)
- [GitHub Copilot](https://conquerorapp.com/ai-agents/github-copilot/)
- [VS Code](https://conquerorapp.com/ai-agents/vs-code/)
- [All other agents](https://conquerorapp.com/ai-agents/)

## The skills

Start here if you're new:

| Skill | What it does |
| --- | --- |
| `/conqueror-seo-project-setup` | Sets up a durable local workspace — working folder, site scope, goals, positioning, and Search Console intake — so your agent keeps context between sessions. |
| `/conqueror-seo-coach` | Explains what each workflow does and recommends the next step. Use it when you're not sure what to run. |

Research:

| Skill | What it does |
| --- | --- |
| `/conqueror-keyword-research` | Turns seed topics into a prioritized opportunity set, scored on volume, difficulty, intent, and SERP reality. |
| `/conqueror-keyword-clustering` | Groups keywords into page-level clusters, maps each to an existing or new page, and flags cannibalization. |
| `/conqueror-competitive-landscape` | Maps who wins a market, which content is working, and where the openings are. |
| `/conqueror-competitor-analysis` | Deep dive on one competitor — ranking keywords, content themes, backlinks, weaknesses. |

Act on it:

| Skill | What it does |
| --- | --- |
| `/conquer-keyword` | Rewrites your WordPress site's best-matching page for a target keyword and proposes it as a diff you review before anything goes live. Needs a WordPress connection. |
| `/conqueror-link-prospecting` | Finds link prospects from SERPs and competitor backlinks, digs out public contact paths, and drafts the outreach. |

## How they work

A skill is a markdown file. Your agent reads it when you run the matching slash command, then follows the workflow using the Conqueror MCP tools it describes. Nothing is compiled or executed — you can read every one of these files in a couple of minutes, and you should.

The skills never publish, apply, or spend on your behalf without asking. `/conquer-keyword` proposes a diff; applying it is your click in Conqueror.

To learn how skills work in your agent:

- [Claude Code skills documentation](https://docs.claude.com/en/docs/claude-code/skills)
- [OpenAI Skills documentation](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

## As a plugin

This repo is also a plugin. It adds the skills above and the Conqueror MCP server together.

## What it connects to

The plugin talks to one endpoint, the Conqueror MCP server at https://winwith.conquerorapp.com/mcp. You sign in to your Conqueror account in the browser. The plugin runs no code on your computer and reads no keys from it.

Bing Webmaster Tools, Ahrefs, Semrush and Moz are optional. You connect them with your own key on the Project settings page in Conqueror, which stores the key and uses it to call that service for you. The skills never ask for a key in chat.

## License

MIT — see [LICENSE](LICENSE).
