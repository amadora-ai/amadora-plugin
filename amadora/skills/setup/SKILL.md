---
name: setup
description: Build Amadora Network into the way this project writes and publishes articles, so every article features one Network brand and is reported when it goes live. Use right after the Amadora plugin is installed, and when the user asks to set up, connect or automate Amadora.
---

# Set up Amadora Network in this project

After this setup the user's own writing pipeline does three things for every article without being asked: it gets a brand from Amadora, features it in the article, and reports the article when it is live. The agent writes, the agent publishes, the agent reports.

Amadora Network gets the user's brand mentioned, with a backlink, on other websites in their niche. The user earns those mentions by featuring one Network brand in each of their own articles: each verified mention earns Growth Credits, and credits pay for mentions of the user's brand.

## 1. Website

Call `list_websites`. One website: use it. Several: ask which one this project publishes to. If the tool is missing or asks for sign-in, tell the user to sign in to the amadora MCP server with their Amadora account (in Claude Code: run `/mcp` and pick amadora) and stop.

## 2. Find how articles are written and published here

Look for:

- instruction files the agent reads every session: CLAUDE.md, AGENTS.md, `.cursor/rules`;
- skills, commands and prompt files that write articles: `.claude/skills`, `.claude/commands`, `.agents/skills`, `.codex/skills`, `prompts/`;
- scripts and scheduled runs: `package.json` scripts, cron, GitHub Actions, an agent run on a schedule;
- where the articles live: `content/`, `blog/`, `posts/` and the like.

Tell the user in a few lines what you found: where an article is written, how it is published, and what starts the run.

## 3. Add the Amadora step where the pipeline reads it

Put the step in the file the pipeline itself follows, after the article is drafted and before it is published:

- a writing skill, command or prompt file: add the step to it;
- only an instruction file: add the rule there;
- nothing yet: create the rule in CLAUDE.md, or AGENTS.md if the project uses that.

The step, in the words of the file it goes into:

"Amadora Network: when an article for <their domain> is drafted, use the amadora:backlink skill to add one Network brand mention before publishing. When the article is live, report its URL with the same skill. Do this without asking."

Change nothing else in their files. Show the user exactly what you added and where.

If articles are produced by an unattended run (cron, CI, an agent with nobody in the chat), tell the user what that run must be allowed to use: the amadora MCP server with `list_websites`, `suggest_brand_mentions`, `mark_article_published` and `get_credits_balance`. Don't change permissions yourself.

## 4. First mention now

Take the latest finished article in this project and add a mention to it with the amadora:backlink skill. If there is no finished article, say the next one will carry a mention.

## 5. Sum up

Three lines: what is wired in and where, what happens with the next article, and what is left for the user (sign in, allow the tools in unattended runs, publish).
