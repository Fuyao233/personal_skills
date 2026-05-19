# Codex Skills Sync Repository

This repository stores portable user-authored Codex assets only.

Sync only these items into the target `~/.codex` directory:

- `AGENTS.md`
- `skills/`

Do not treat this repository as a full `.codex` backup.

## Instructions For Codex On A New Device

When asked to install or sync from this repository:

1. Clone the repository to any local path.
2. Identify the target Codex home directory, defaulting to `~/.codex`.
3. Inspect the target before changing files.
4. If target `AGENTS.md` already exists, back it up before overwrite.
5. If a target custom skill already exists with the same name, back up or rename it before overwrite.
6. Copy this repository's `AGENTS.md` to the target `~/.codex/AGENTS.md`.
7. Merge this repository's `skills/` directory into the target `~/.codex/skills/`.
8. Never overwrite or delete `skills/.system/`, `superpowers/`, `auth.json`, `history.jsonl`, `cache/`, `log/`, `sessions/`, `tmp/`, or `*.sqlite*` runtime files.
9. Verify that the target `AGENTS.md` exists and that the copied custom skills are present under `~/.codex/skills/`.

## Contents

- `AGENTS.md`: global Codex agent instructions placeholder
- `skills/`: user-authored custom skills
