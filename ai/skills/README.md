# Skills

Shared [Agent Skills](https://code.claude.com/docs/en/skills) for every coding
agent. Each skill is one subdirectory containing a `SKILL.md` (with `name` +
`description` frontmatter) and any optional `references/`, `scripts/`, or
`assets/`.

`scripts/sync.sh` symlinks each skill subdirectory into every provider's skills
directory, so there's a single source of truth here:

| Provider | Skills directory |
|----------|------------------|
| Claude Code | `~/.claude/skills/<name>` |
| Codex | `~/.codex/skills/<name>` |
| Amp | `~/.config/agents/skills/<name>` |
| Conductor | *(inherits — it runs Claude/Codex, which see the links above)* |

## Adding a skill

Run it interactively — it prompts for the name, description, then the
instructions (type the body and press Ctrl-D when done):

```bash
make skill
```

Or pass everything up front:

```bash
make skill name=my-skill desc="Use when ..."
# or, directly, with an option to open it in $EDITOR afterwards:
./ai/new-skill.sh --edit my-skill "Use when ..."
```

Either way it creates `ai/skills/my-skill/SKILL.md` with the frontmatter filled in
and runs `scripts/sync.sh` to symlink it into every provider.

To do it by hand instead: create `ai/skills/<name>/SKILL.md` with `name` +
`description` frontmatter and run `make sync`.

To remove a skill, delete its `ai/skills/<name>/` directory and re-run `make sync`
— sync prunes the now-dangling `<provider>/skills/<name>` symlinks automatically.

This `README.md` is not a skill (no `SKILL.md`), so `scripts/sync.sh` skips it.

## Vendored skills

The `remotion-*` and `mediabunny` skills are a vendored mirror of
[`remotion-dev/remotion`](https://github.com/remotion-dev/remotion/tree/main/packages/skills/skills)
(`packages/skills/skills`), copied as-is — including the relative cross-link
symlinks inside `remotion-best-practices/`, which resolve because every skill is
linked as a sibling in each provider's skills dir. `remotion-best-practices` is
the router; start there. To refresh, re-copy that upstream directory over these,
or run the `remotion-upgrade` skill.

The UI / motion skills (`animate`, `animate-expo`, `animation-performance`,
`animation-vocabulary`, `apple-design`, `ask-proton`, `ask-sonner`, `break-ui`,
`choreograph`, `emil-design-eng`, `find-animation-opportunities`, `gestures`,
`improve-animations`, `learn-taste`, `mobile-native`, `pick-ui-library`,
`prototype`, `remove-animations`, `review-animations`, `write-swift`) are a
vendored mirror of [`emilkowalski/skills`](https://github.com/emilkowalski/skills)
(`skills/`, MIT, upstream `cdc447a`), copied as-is. They cross-link each other via
`../<skill>/SKILL.md`, which resolves because every skill is linked as a sibling.
`ask-proton` is the router and is user-invoked only (`/ask-proton`); it's
upstream's `ask-emil`, renamed locally (folder, `name:`, and heading). To refresh,
re-clone upstream and copy `skills/*` over these, but copy `ask-emil` onto
`ask-proton` and re-apply the rename, then `make sync`.
