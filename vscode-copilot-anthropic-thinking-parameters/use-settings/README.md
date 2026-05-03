# `use-settings/` — Repo-level Copilot reasoning lock-in

Worked example for **enforcing a specific Anthropic reasoning depth** on every
contributor in a repository, instead of leaving it up to each developer's
personal VS Code preferences.

## Why repo-level?

Personal VS Code settings live in `~/Library/Application Support/Code/User/settings.json`
(or the OS equivalent) and are invisible to the rest of the team. If your
codebase is a complex polyglot monorepo where shallow reasoning produces wrong
or unsafe edits, you want to **force** high effort the moment someone clones
the repo — not hope they remember to flip it.

VS Code workspace settings (`.vscode/settings.json` checked into git) override
the user's personal settings for that workspace, so they're the right layer
for this kind of policy.

## Steps

1. **Find the exact Setting ID.** In VS Code, open Settings (`Cmd+,`), search
   for the Copilot reasoning / thinking option you want to lock down, change
   it once, then click the gear icon next to it → **Copy Setting ID**. That
   gives you the canonical JSON key (e.g. `github.copilot.chat.reasoningEffort`).
   Don't guess the key — Copilot ships new IDs frequently.

2. **Create `.vscode/settings.json`** at the repo root with that key set to
   the value you want enforced. See [`./.vscode/settings.json`](./.vscode/settings.json)
   in this directory for a worked example covering:
   - chat reasoning effort
   - preferred Claude model (so the effort setting is actually honored)
   - extended-thinking budget + trace visibility
   - inline / Next Edit suggestion effort

3. **Commit it.** `.vscode/settings.json` is intentionally **not** in the
   default `.gitignore` for this repo — it should be tracked. Anyone who opens
   the repo in VS Code with the Copilot extension installed will inherit
   these values automatically.

4. **(Optional) Pair with `.github/copilot-instructions.md`** for prose-level
   guidance the model should follow. The reasoning-effort setting controls
   *how hard* it thinks; the instructions file controls *what* it thinks
   about.

## Trade-offs to know before merging

- **Cost.** Higher reasoning effort and larger thinking budgets use more
  tokens per request. On a busy team, the bill goes up linearly.
- **Latency.** `"high"` effort + a 16k thinking budget can add several
  seconds to each chat turn. If your team relies on Copilot for fast
  back-and-forth, prefer `"medium"`.
- **Model coupling.** Pinning `preferredModel` means contributors can't
  silently fall back to a cheaper model that doesn't support extended
  thinking. That's the goal here — but flag it in your CONTRIBUTING doc
  so it doesn't surprise anyone.

## Inspecting what actually got applied

Inside VS Code, run **"Preferences: Open Workspace Settings (JSON)"** from
the command palette to confirm the file is being read. The settings UI
shows a small "Modified in: Workspace" badge next to any key that's being
overridden by `.vscode/settings.json`.
