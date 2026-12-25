# Clair skills

Agent skills for [Clair](https://clair.im): live web data for AI agents and
workflows. They teach Claude Code, Cursor, Codex and other agents which Clair
endpoint answers a question, how to read the result, and how to keep the number
of paid calls down.

## Skills

| Skill | Use it to |
| --- | --- |
| [`clair`](skills/clair/SKILL.md) | Get data from Google, Amazon, LinkedIn, Instagram and more, or write code that calls the Clair API. Includes a reference for all 87 endpoints. |
| [`clair-lead-lists`](skills/clair-lead-lists/SKILL.md) | Build lists of businesses with phone numbers, websites and emails |
| [`clair-company-research`](skills/clair-company-research/SKILL.md) | Write a company brief or compare competitors |
| [`clair-amazon-research`](skills/clair-amazon-research/SKILL.md) | Compare products, prices, sellers and reviews |
| [`clair-social-research`](skills/clair-social-research/SKILL.md) | Find top posts, study creators, and mine comments |

## Install

### Claude Code

The plugin adds the skills and connects Clair's MCP server.

```text
/plugin marketplace add clair-im/skills
/plugin install clair@clair
```

Then run `/mcp`, choose Clair and sign in. There is no key to copy.

### Cursor, Codex and other agents

```bash
npx skills add clair-im/skills
```

Then connect the [MCP server](https://clair.im/docs/mcp-server), or create a key
on the [dashboard](https://clair.im/dashboard) and set it where your agent runs:

```bash
export CLAIR_API_KEY="your_key"
```

## Try it

- "Find 20 dentists in Denver with phone numbers and websites."
- "Compare Notion and Asana: size, hiring, customer reviews and recent news."
- "What do buyers complain about in the top 5 espresso machines on Amazon?"
- "Which of this channel's last 30 videos did far better than usual, and why?"

## What it costs

You need a Clair account. New accounts get $1 of free credit once, with no card.
After that you pay as you go from prepaid credit, with no subscription. See
[pricing](https://clair.im/pricing). The skills ask before starting a large job.

## Help

[Docs](https://clair.im/docs) · [hello@clair.im](mailto:hello@clair.im) ·
[Open an issue](https://github.com/clair-im/skills/issues)

The files in `skills/clair/references/` named `endpoints.md` and `apis/*.md` are
generated from Clair's API catalog, so please report a mistake there instead of
editing them.

## License

[MIT](LICENSE)
