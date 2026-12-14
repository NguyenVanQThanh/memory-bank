# Second Memory Brain (remote)

Private GitHub repo acting as the remote brain for agent projects.
**Default branch: `init-memory`** — a blank template. Clone this repo and
branch off `init-memory` to start memory for a new repo.

## Branch-per-repo convention

- **Each branch = one specific repo's memory.** Branch name = repo slug,
  e.g. `bazi-main`, `ace-core-service`, `translation-app-customize`.
- **`init-memory` is the default/template branch** (this one). It holds the
  blank skeleton only — never commit real memories to it.
- **Creating memory for a new repo:**
  ```bash
  git clone https://github.com/<you>/memory-bank.git && cd memory-bank
  git checkout -b <new-repo-slug> init-memory   # 1 new branch = 1 new repo
  # fill sketches/<topic>.md, add memories/, update INDEX.md
  git add -A && git commit -m "init memory: <new-repo-slug>"
  git push -u origin <new-repo-slug>
  ```
- **Working on an existing repo's memory:**
  ```bash
  git checkout <repo-slug> && git pull --ff-only
  # ... edits ...
  git add -A && git commit -m "memory sync <repo-slug> $(date -u +%Y-%m-%dT%H:%M:%SZ)"
  git push
  ```

## Layout (per branch)
```
<repo-slug>/            # branch root
├── sketches/           # one <topic>.md per area: structure, purpose, decisions
├── memories/           # dated entries: YYYY-MM-DD-<topic>.md
├── INDEX.md            # index of sketches + memories (SHA-256 tracked)
└── README.md           # this file (from init-memory)
```

## Sync protocol (from the agent project side)
- Pull before starting work on repo X: `scripts/memory-pull.sh` with
  `MEMORY_BRAIN_REPO` set and `MEMORY_BRAIN_BRANCH=<repo-slug>`.
- Push after checkpointing: `scripts/memory-push.sh` (same env vars).
- Integrity: SHA-256 fingerprint of `INDEX.md` is stored in the project's
  `.vibe/harness/memory-security.toml` (`index_sha256`). Pull verifies the
  fingerprint before merging; push updates it.
- Auth: git credential helper / PAT for the private repo — never committed.
