# ai-memory-vault (Kofi's config)

Personal backup of my AI Memory Vault setup — Obsidian used as persistent, external memory for Claude, primed with the right notes before each task.

This is based on [jaredrhod/ai-memory-vault](https://github.com/jaredrhod/ai-memory-vault), used here under the [CC BY-NC-SA 4.0 license](https://creativecommons.org/licenses/by-nc-sa/4.0/) (attribution required, noncommercial, share-alike). All credit for the original system design goes to Jared Rhodenizer — see his repo for the full write-up, the build walkthrough, and AI Priming concept.

## Structure

- **`templates/`** — the original, unfilled starter templates from jaredrhod's repo, kept for reference/attribution.
- **`vault-config/`** — my filled-in, ready-to-deploy versions:
  - `CLAUDE.md` → goes in the working directory I run Claude Code from (`/home/ngmensah/projects/ai-compliance-scanner`)
  - `VAULT-INDEX.md` → goes at the root of my Obsidian vault (`/home/ngmensah/vault`)
  - `MEMORY.md` → goes in Claude Code's own project memory folder (`~/.claude/projects/<encoded-working-dir>/`)

The actual vault contents (daily notes, project notes, etc.) live only on my laptop, not in this repo.
