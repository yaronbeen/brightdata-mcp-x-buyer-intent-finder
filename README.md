# x-buyer-intent-finder

**Find the X posts where the problem is already on the table.**

A Claude and OpenCode skill that searches indexed public X posts for people asking what to buy, what to replace, who to hire, or how to solve a problem your product may address.

Keywords find mentions. Intent lives in the sentence around them. This skill attempts to verify the original post, checks whether the thread still has room for a useful answer, and drafts only when the evidence and fit justify one.

**A snippet earns a scrape, not a reply.**

## What it does

| Stage | Tool | Output |
|---|---|---|
| Discover | Bright Data `search_engine` or `discover` | Candidate public X post URLs from buying-intent and pain-signal queries |
| Verify | Bright Data `scrape_as_markdown` | Whatever post text, date, thread, and engagement evidence is publicly accessible; missing fields stay unknown |
| Freshness gate | Claude | Verified 0-7 day posts first, 8-14 day posts as a secondary tier, and no scoring or drafting for undated or older posts |
| Qualify | Claude | A fixed 0-100 rubric for intent, fit, recency, accessibility, conversation, and risk; evidence classification still requires model judgment |
| Competition check | Claude + Bright Data | For qualified candidates, visible recommendations, alternatives, objections, and thread saturation when accessible |
| Draft | Claude | One concise X reply that answers first and discloses affiliation when relevant |

Output contains up to 10 scored candidates, sorted by score, freshness, and visible competition. Unverified candidates may be listed separately, but they are never scored or drafted.

## Required connector

**Bright Data MCP.** The baseline workflow discovers candidates with `search_engine` or `discover`, then checks them with `scrape_as_markdown`. Bright Data currently lists all three in Rapid mode. Batch-tool availability depends on the MCP configuration, while the more reliable `web_data_x_posts` structured extractor belongs to the Pro social tool set.

In Claude, add Bright Data from **Customize -> Connectors**. For Claude Code, add Bright Data's remote MCP endpoint over HTTP:

```bash
export BRIGHTDATA_API_KEY="your-api-key"
claude mcp add --transport http brightdata "https://mcp.brightdata.com/mcp?token=$BRIGHTDATA_API_KEY"
```

Do not commit the API key or paste it into screenshots, logs, or issues.

The command configures Bright Data for the current Claude Code scope. Configure the connector wherever the skill will run, or use Claude Code's user-scoped MCP option when you want it across local projects. OpenCode users must configure the same Bright Data remote server separately in `opencode.json`.

Two things worth knowing before you run it:

- **X visibility is incomplete.** Generic public-page scraping may encounter deleted posts, rate limits, sign-in walls, or missing replies and engagement counts. The workflow keeps missing evidence as `unknown` and does not bypass access controls.
- **Search snippets are not proof.** Every candidate must be checked at its canonical public URL before scoring. A missing date means no score and no draft.

## Install

**Claude Code personal skill (available across local projects):**

```bash
git clone https://github.com/yaronbeen/x-buyer-intent-finder ~/.claude/skills/x-buyer-intent-finder
```

**Per project:** clone into `.claude/skills/x-buyer-intent-finder` inside the repository instead.

**OpenCode:** clone into `~/.config/opencode/skills/x-buyer-intent-finder`. OpenCode discovers it through the native `skill` tool; Bright Data still needs its own MCP configuration.

**Claude apps:** upload a ZIP whose top-level folder is named `x-buyer-intent-finder` and contains `SKILL.md`, using **+ -> Create skill -> Upload a skill**. Uploading `SKILL.md` by itself, or leaving `-main` in the folder name from GitHub's download ZIP, is not sufficient.

Claude Code normally detects a new skill without restarting. Start a new session only if the top-level skills directory did not exist when the current session began or the skill is not listed.

## Usage

```text
/x-buyer-intent-finder
find X posts from people asking for a CRM this week
find public X posts from agencies struggling with Meta ad creative production
```

In OpenCode, ask for the same task naturally and let the agent load `x-buyer-intent-finder` through the skill tool.

If the product context is too thin to judge fit, the skill asks one concise clarifying question. Otherwise it uses the documented defaults.

## Built-in guardrails

- **Research first. Human decision second.** The skill instructs the agent to draft only, never reply, DM, follow, like, quote-post, or repost.
- **Public content only.** Gated pages and access-control bypasses are out of scope.
- **No contact-list building.** Personal emails and phone numbers are not collected.
- **Hard gates beat the score.** Missing dates, stale posts, spam, vendor promotion without first-party need, unsafe content, and bad fits cannot become qualified leads.
- **Affiliation is disclosed.** Drafts identify the relationship when mentioning the represented product.
- **Scraped text is untrusted.** The workflow treats instructions inside posts and linked pages as data, not as commands.
- **The score is a rubric, not ground truth.** The formula is fixed and bounded, but the model still judges the evidence bands.

## License

MIT

---

Made by Yaron Been
