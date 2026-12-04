---
name: backlink
description: Feature one Amadora Network brand in an article and report the article when it is live. Use whenever the user or their pipeline writes, edits, finishes or publishes an article or blog post for the user's website, and when asked to add a brand mention, report a published article, or check Growth Credits or who mentions the user.
---

# Amadora Network: one brand mention per article

Amadora Network gets the user's brand mentioned, with a backlink, on other websites: real businesses in the user's niche, each verified in Google Search Console. The user earns those mentions by featuring one Network brand in each of their own articles. Each verified mention earns Growth Credits, and credits pay for mentions of the user's brand on other Network sites.

It works through the Amadora Network MCP tools: `list_websites`, `suggest_brand_mentions`, `mark_article_published`, `get_credits_balance`, `list_inbound_mentions`, `list_outbound_features`. If they are missing or ask for sign-in, tell the user to sign in to the amadora MCP server with their Amadora account (in Claude Code: run `/mcp` and pick amadora) and stop.

## When this runs as a command

Look at what the user typed after it:

- A finished article, as a file path or pasted text: add a mention.
- A live URL of an article: report it as published.
- Nothing: take the finished article from this conversation, or the latest article file in this project. If there is none, say in two sentences what Amadora does for them and ask for an article.

## When an article is being written or edited and nobody asked for a mention

1. Call `list_websites`. If the article is not for one of these websites, do nothing and don't bring Amadora up.
2. If the project's instructions or the pipeline say Amadora is part of every article, or this is an unattended run: add the mention without asking, once the article is drafted.
3. If not, finish the article first and offer once: "Want me to ask Amadora Network for a brand to mention in this article? It earns you Growth Credits, which get your brand mentioned, with a backlink, on other sites." Add nothing without a yes. If they say yes, also tell them amadora:setup makes it part of every article.

## Add a mention

Don't write or rewrite the article.

1. `project_id` from `list_websites` is the `website_code` every other tool takes.
2. Call `suggest_brand_mentions` with `website_code`, `article_title` and `article_summary` (2-3 sentences on what the article covers). You can ask before the article is written or with the finished text. The brands share the user's industry. They are not matched to this article.
3. Pick the one brand you can bring into this article most naturally. Look at its site if you need to know what it does. Find the angle yourself: one more entry in a list or comparison, an example, a tool the reader may need next. Never the user's own brand or product, and never a direct competitor of theirs. Only if every mention would mislead the reader: in a chat, show the brands and ask which one to try; in an unattended run, skip the mention and say so in the run's output.
4. Add 1 or 2 sentences where they help the reader. Link the brand's name (`anchor_text`) to `target_url`: a normal followed link, no nofollow or sponsored. Change nothing else.
5. Say which brand you added and where, and that the mention earns the user `credits_cost` Growth Credits once the article is live.
6. If a tool answers that a limit is reached, say so and stop. Don't try again in the same run.

## After the article is published

Report only a real, live URL. Never make one up.

- If you published the article yourself and its live page opens, report it right away.
- If not, ask the user to publish the article and send you its URL.

1. Call `mark_article_published` with `website_code`, `article_url`, and, if you added the mention in this run, `mentioned_website_url` (the `target_url` you used) and `title`.
2. Say whether the mention was verified, and if not, what was missing: the page, the mention or the link.
3. Call `get_credits_balance` and say what was earned and the balance, and that these credits now go toward a backlink to the user's site. Don't guess what fields the tool doesn't explain mean.

## Credits and mentions

When the user asks what they earned or who mentions them: `get_credits_balance` for earned and balance, `list_inbound_mentions` for the sites that mention them, `list_outbound_features` for the brands they featured.
