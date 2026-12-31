# Fork notes

`sieener/poteto-pstack` packages the 60 skills from [`cursor/plugins`](https://github.com/cursor/plugins/tree/main/pstack) (`pstack/skills`) for [`agent-setup`](https://github.com/jasonsie/agent-setup).

- **Upstream**: `github:cursor/plugins`, path `pstack/`
- **Upstream version**: `0.15.51`
- **Upstream commit**: `af458a9b16b38f5777f6961c27cd628910380dfa`
- **Licence**: MIT (`Copyright (c) 2026 Lauren Tan`), copied verbatim to `LICENSE`.

## What changed from upstream

1. **Subtree extracted.** Only `pstack/skills/`, `pstack/LICENSE`, and `pstack/README.md` are kept so `agent-setup` can fetch skills at a tagged release without pulling the rest of the `cursor/plugins` monorepo.
2. **Prefixes.** `poteto-mode` and `poteto-help` keep their names; the other 58 skill folders and their `SKILL.md` frontmatter `name:` fields are prefixed with `poteto-` (e.g. `architect` → `poteto-architect`, `tdd` → `poteto-tdd`).
3. **Internal references.** Slash-command references (`/<skill>` → `/poteto-<skill>`) and relative links (`../<skill>/SKILL.md` → `../poteto-<skill>/SKILL.md`) inside markdown files are updated to match the prefixed names. Scripts and test fixtures under `skills/*/scripts/` are untouched.
4. **Manifest.** Added `.claude-plugin/plugin.json` pointing to this fork (`version`: `0.15.51-sieener.1`).
