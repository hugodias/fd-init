# fd-init

A Claude Code plugin that initializes a lightweight Feature Design (FD) tracking system in any project.

Running `/fd-init:init` sets up:
- `docs/features/` — FD files and archive
- `docs/features/FEATURE_INDEX.md` — feature index
- `docs/features/TEMPLATE.md` — FD template
- `CHANGELOG.md` — Keep a Changelog format (optional)
- `.claude/commands/` — project-local slash commands (`/fd-new`, `/fd-status`, `/fd-close`, `/fd-explore`, `/fd-deep`, `/fd-verify`)
- `CLAUDE.md` — FD lifecycle conventions appended

## Installation

### Option A: Plugin (recommended)

Install the plugin by pointing Claude Code at this repo:

```bash
claude /plugin install hugodias/fd-init
```

Then invoke the skill with:

```
/fd-init:init
```

### Option B: Standalone personal skill

Copy the skill to your personal skills directory so it's available in all projects as `/fd-init`:

```bash
mkdir -p ~/.claude/skills/fd-init
curl -fsSL https://raw.githubusercontent.com/hugodias/fd-init/main/skills/init/SKILL.md \
  -o ~/.claude/skills/fd-init/SKILL.md
```

Then invoke with:

```
/fd-init
```

### Option C: Local dev / test

```bash
git clone https://github.com/hugodias/fd-init.git
claude --plugin-dir ./fd-init
```

## Usage

```
/fd-init:init
```

Optional: pass a short project description or notes as an argument:

```
/fd-init:init REST API for managing user accounts
```

Once initialized, use the project-local commands:

| Command | Purpose |
|---------|---------|
| `/fd-new` | Create a new feature design |
| `/fd-status` | Show active FDs with grooming |
| `/fd-close` | Complete/close an FD and archive it |
| `/fd-explore` | Project overview + FD history + recent activity |
| `/fd-deep` | Deep parallel analysis (4 agents + synthesize) |
| `/fd-verify` | Post-implementation commit + proofread + verify |

## Credits

This project is based on [fd-init.md](https://gist.github.com/manuelschipper/149ebf6b2d150ccaccc84ee9a9df560f) by [Manuel Schipper](https://gist.github.com/manuelschipper) — a Gist that defines the Feature Design (FD) tracking system and conventions. Since the original was published as a Gist without a skill package, this repo was created to make it easy to install and use directly in Claude Code, Codex, and similar tools.

## License

MIT
