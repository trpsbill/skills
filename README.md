# skills

A personal collection of [Agent Skills](https://agentskills.io) for Claude —
folders of instructions, scripts, and resources that Claude loads dynamically to
perform specialized tasks.

Each skill is self-contained in its own folder under [`skills/`](./skills) with a
`SKILL.md` file holding the instructions and metadata Claude reads, plus any
supporting `scripts/` and a `LICENSE.txt`. The layout follows the convention used
by [anthropics/skills](https://github.com/anthropics/skills).

## Skills

| Skill | What it does |
| --- | --- |
| [`mytradeledger`](./skills/mytradeledger) | Access and manage [MyTradeLedger](https://mytradeledger.com) journaled crypto trades through its REST API — list/create/update/delete ledger entries, read account balances and realized P&L, bulk-import, export to CSV, manage the asset registry and metadata. |

## Using a skill in Claude Code

Skills placed in `~/.claude/skills/<name>` (a copy or a symlink) are picked up
automatically. For example:

```bash
git clone git@github.com:trpsbill/skills.git
ln -s "$PWD/skills/skills/mytradeledger" ~/.claude/skills/mytradeledger
```

Each skill reads its own configuration from a host-local `.env` file in the skill
directory (copied from the committed `.env.sample`). **`.env` files are
gitignored and must never be committed** — they hold secrets like API tokens.

## License

[MIT](./LICENSE) — see each skill's `LICENSE.txt` as well.
