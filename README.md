# claude-operator-skills

5 small, production Claude Code skills for founder-operators — business diagnosis, research wrappers, and content frameworks. Used daily in a B2B agency.

## Skills

| Skill | What it does |
|---|---|
| `bottleneck` | Diagnose the single biggest constraint holding back any business using Goldratt's Theory of Constraints (the *The Goal* methodology). Runs a 3-question Socratic interview, identifies ONE bottleneck, pressure-tests with throughput math, and outputs a diagnosis card with the 5 focusing steps plus a 7-day experiment. Works for solopreneurs, agencies, e-commerce, SaaS, and service businesses. |
| `company-research` | Company research using Exa search. Finds company info, competitors, news, financials, LinkedIn profiles, builds company lists. Use when researching companies, doing competitor analysis, market research, or building company lists. |
| `last7days` | Research any topic from the last 7 days on Reddit + X + Web, become an expert, and produce copy-paste-ready prompts for the user's target tool. |
| `people-research` | People research using Exa search. Finds LinkedIn profiles, professional backgrounds, experts, team members, and public bios across the web. Use when searching for people, finding experts, or looking up professional profiles. |
| `youtube-script` | Plan any YouTube video using the Proof / Promise / Path structure. Produces a complete outline — not a word-for-word script — that you can riff on naturally while filming. |

## Install

Prerequisite: [Claude Code](https://claude.com/claude-code) installed.

```bash
git clone https://github.com/mikulas-zach/claude-operator-skills.git
cp -R claude-operator-skills/skills/* ~/.claude/skills/
```

Open Claude Code. Call any skill directly:

```
/bottleneck
/company-research
/last7days
/people-research
/youtube-script
```

`company-research` and `people-research` require an Exa API key (set `EXA_API_KEY` in your environment).

## Why these specifically

I run a B2B agency and use these every day. They cover the gap I kept hitting with off-the-shelf Claude Code skills:

- **`bottleneck`** when I'm stuck and don't know what to fix.
- **`company-research` + `people-research`** for prospect work that's faster than opening Sales Nav + 5 tabs.
- **`last7days`** when I need to be the expert in a room by tomorrow.
- **`youtube-script`** for the actual content output.

Small library on purpose. If you want a broader pack, see "Related" below.

## Related — not included here

For broader coverage I recommend these third-party Claude Code skill packs:

- **SEO, Ads, and Blog suites** (40 skills total) — by [AgriciDaniel](https://github.com/AgriciDaniel)
- **AI Content System** (69 skills: hooks, scripts, transcripts, inspiration libraries, content pipelines, Instagram analytics) — [coopersimson96/ai-content-system](https://github.com/coopersimson96/ai-content-system)
- **Hyperframes** (9:16 short-form video composition) — [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)
- **last30days** (30-day topic research) — [mvanhorn](https://github.com/mvanhorn)
- **email-marketing-bible** — [CosmoBlk/email-marketing-bible](https://github.com/CosmoBlk/email-marketing-bible)
- **humanizer** — [blader/humanizer](https://github.com/blader/humanizer)

## Contributing

Issues and PRs welcome. If you build something in the operator/diagnosis lane, open an issue with a one-paragraph description.

## License

MIT — see [LICENSE](LICENSE).
