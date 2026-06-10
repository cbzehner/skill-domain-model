> **Moved:** this skill now lives in [cbzehner/skills](https://github.com/cbzehner/skills) under `skills/domain-model/`. This repo is archived and read-only.

# Domain Model

Keep a repo's language aligned across docs, code, and plans. The skill helps with glossaries, bounded contexts, ADRs, and places where terms have started to drift.

## Use It For

- Naming concepts before a larger change
- Auditing docs and code for vocabulary drift
- Writing `CONTEXT.md`, `CONTEXT-MAP.md`, or ADR notes

## Install

Clone the repo and run the installer:

```bash
git clone https://github.com/cbzehner/skill-domain-model.git
cd skill-domain-model
./install.sh all
```

Install targets:

- `./install.sh claude` installs to `~/.claude/skills/domain-model`
- `./install.sh codex` installs to `~/.codex/skills/domain-model`
- `./install.sh agents` installs to `~/.agents/skills/domain-model`
- `./install.sh opencode` installs to `~/.config/opencode/skills/domain-model`
- `./install.sh all --copy` copies files instead of symlinking

Manual install works too: symlink or copy `skills/domain-model` into your agent's skills directory.

## Agent Support

This repo uses the plain `skills/domain-model/SKILL.md` layout. Claude Code and Codex also get small plugin manifests at `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json`.

Other agents can read the same `SKILL.md` file. If a host does not support a frontmatter field or tool name, ignore that field and follow the workflow text.

## Layout

```text
.claude-plugin/plugin.json
.codex-plugin/plugin.json
install.sh
skills/domain-model/SKILL.md
README.md
LICENSE
```

## Public Notes

These repos are public. Keep private repo names, secrets, customer data, raw logs, cookies, and absolute filesystem paths out of examples.

## Credits

- The opinionated canonical-term rule (`_Avoid:_` aliases, promote only settled terms) is adapted from the glossary format in Matt Pocock's [`teach`](https://github.com/mattpocock/skills/tree/main/skills/productivity/teach) skill.

## License

MIT