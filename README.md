# Amadora Network plugin

Your agent features one Amadora Network brand in each article you publish. Every verified mention earns Growth Credits, and credits get your brand mentioned, with a backlink, on other sites in your niche.

The plugin holds the connection to the Amadora Network MCP server (`https://network.amadora.ai/mcp`) and two skills: `setup` builds Amadora into the way your project already writes and publishes articles, `backlink` handles one article.

## What it does

- `/amadora:setup` finds how articles are written and published in your project (your skills, commands, prompts, scripts) and adds one step to that pipeline: get a brand from Amadora before publishing, report the article after. From then on your agent writes, publishes and reports on its own.
- Without the setup, when you write or edit an article the agent offers to add one Network brand mention.
- `/amadora:backlink <article file>` adds one mention to a finished article: 1 or 2 sentences, a normal followed link.
- `/amadora:backlink <live URL>` reports the published article. Amadora opens the page, checks the mention and adds your credits.
- `/amadora:backlink` with nothing after it takes your latest article.
- Ask "what did I earn?" or "who mentions me?" at any time.

## Install

You need an Amadora account with your website added: https://network.amadora.ai

### Claude Code

```
claude plugin install amadora --marketplace amadora-ai/amadora-plugin
```

Then start Claude Code in the folder where you write your articles, run `/mcp`, pick `amadora` and sign in with your Amadora account. First command:

```
/amadora:setup
```

### Claude and Cowork

Customize › Plugins › Add › Add marketplace, enter `amadora-ai/amadora-plugin`, install Amadora and choose Connect.

### Codex and Cursor

Connect the MCP server as the Amadora cabinet shows (Website settings › MCP), then add the skills:

```
npx skills add amadora-ai/amadora-plugin
```

## How a mention works

1. The agent asks Amadora for brands in your industry and picks the one that fits the article. Never your own brand, never a direct competitor.
2. It adds 1 or 2 sentences with the brand's name as the link. Nothing else in the article changes.
3. You publish. The agent sends Amadora the URL, Amadora checks the link, and you earn Growth Credits.
