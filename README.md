# buyer-voice-mining

Collects buyer quotes word for word and counts them by quote and by person.

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/buyer-voice-mining ~/.claude/skills/buyer-voice-mining
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Needs

- Python 3 (standard library only) for the quote counter.
- A browser that can read pages behind a login or a bot check (LinkedIn, review sites), so every quote is read on the live page.

## First run

```bash
cd ~/.claude/skills/buyer-voice-mining
python3 scripts/quote_tally.py examples/sample_quotes.csv
```

You should see "Counted: 6 buyer quotes from 4 people", a theme table ranked by distinct people with thin themes marked, and warnings for one unverified quote, one vendor row and one repost counted once. Then in Claude Code, say: "Mine what buyers say about <category>: why they hire, why they leave, how they want to pay, which numbers they trust."

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.
- `scripts/`: helper scripts. Run any of them with `--help` first.

- `examples/`: sample data to try the scripts on.

## Use with care

Read the rules in SKILL.md and check what Claude produces before you use it. Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).
