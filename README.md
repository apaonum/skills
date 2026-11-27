# skills

Personal agent skills for cleaning up code and writing. Each skill lives in `skills/<name>/SKILL.md`.

| Skill | What it does | Run it |
|---|---|---|
| [`nfc`](skills/nfc/SKILL.md) | No freaking comments: a reviewer subagent deletes comments and flags unclear symbols; the agent refactors the flags and encodes claimed constraints. Leaves one reviewable diff. | `/nfc [paths\|diff]` |
| [`no-useeffect-november`](skills/no-useeffect-november/SKILL.md) | A subagent hunts unnecessary React `useEffect`s; the agent fixes the mechanical kills and writes the rest to `NO-USEEFFECT-NOVEMBER.md` for a human. | `/no-useeffect-november [paths\|diff]` |
| [`unsloppable`](skills/unsloppable/SKILL.md) | Cuts AI tells from any writing: comments, docs, PR bodies, commit messages, chat replies. | `/unsloppable [file\|glob\|text]` |

All three are **user-invoked only**: the agent never starts them on its own, so you type the command. With no arguments, `nfc` and `no-useeffect-november` cover every tracked source file, and `unsloppable` rewrites the agent's previous reply.

`nfc` and `no-useeffect-november` read their writing rules from `unsloppable`, so install all three together.

## Install

### Any agent (Claude Code, Cursor, Codex, Copilot, ...) via the skills CLI

```bash
npx skills add Apaonum/skills
```

### Claude Code plugin

```
/plugin marketplace add Apaonum/skills
/plugin install skills@skills
```

Commands are namespaced as a plugin: `/skills:nfc`, `/skills:no-useeffect-november`, `/skills:unsloppable`. To pick up new versions, run `/plugin marketplace update skills`.

### Manual

```bash
git clone https://github.com/Apaonum/skills
for s in skills/skills/*/; do ln -s "$PWD/$s" ~/.claude/skills/"$(basename "$s")"; done
```

## License

MIT
