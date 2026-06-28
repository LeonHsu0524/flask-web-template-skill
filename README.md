# flask-web-template-skill

An **AI knowledge skill** for the [Flask Web-Server Template](https://github.com/LeonHsu0524/flask-web-template).

Point any AI assistant at this repo and it can understand the template and help you
turn it into your own product — scaffold & rebrand, choose the database, toggle
registration fields, wire the `/api/v1` account API and ECPay, add features the
template's way, and deploy.

The skill is **self-contained**: everything lives in [`SKILL.md`](./SKILL.md). An AI
only needs to read this repo; it clones the template repo only to read/edit real code.
This skill **tracks the template's `main`** branch.

## How each AI tool consumes it

| Tool | How |
|------|-----|
| **Claude Code** | Clone this repo into `~/.claude/skills/flask-web-template/`. The skill loads automatically from `SKILL.md`'s frontmatter; trigger it with e.g. "explain the flask template" or "scaffold a new app from the flask template". |
| **Cursor / Copilot / Gemini CLI / Codex** | Clone or open this repo and have the assistant read `SKILL.md` (the per-tool files `AGENTS.md`, `GEMINI.md`, `.github/copilot-instructions.md`, `CLAUDE.md` just point there). |
| **Any other LLM** | Paste or attach `SKILL.md` — it stands alone. |

### Install for Claude Code
```bash
git clone https://github.com/<you>/flask-web-template-skill ~/.claude/skills/flask-web-template
```

## What's inside
- `SKILL.md` — the complete, self-contained guide (the only file you really need).
- `AGENTS.md`, `GEMINI.md`, `CLAUDE.md`, `.github/copilot-instructions.md` — thin
  per-platform pointers to `SKILL.md`.

## License
MIT — see [`LICENSE`](./LICENSE).
