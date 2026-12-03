# claude-code-hue

Bash hooks that turn Philips Hue lamps into a Claude Code status light (working / needs input / idle / off), talking HTTP to a Hue Bridge. Pure bash + curl + python3 for JSON; no build. `README.md` is the user manual.

Dormant since 2026-05-07. Its hooks are not in the deflab `~/.claude/settings.json`.

## Commands

- No tests. Check by hand: `bash hue_hook.sh idle` (lamps go to snapshot/amber), `bash reset.sh` (kill daemon, wipe state).
- Install: `bash setup.sh` (bridge discovery, app key, writes gitignored `hue_config.sh`), then `bash install-hooks.sh` (merges into `~/.claude/settings.json` after confirmation, keeps a backup).

## Gotchas

- Never set brightness in a PUT: the design only changes hue/saturation so the user's brightness stays.
- Idle restores a snapshot taken at the idle → animated edge (`/tmp/claude_hue/snapshot.txt`), handling `xy`, `ct` and `hs` color modes. Don't restore it on `SessionStart` (stale-snapshot bug fixed 2026-05-07).
- State is per session in `/tmp/claude_hue/`, aggregated by priority (needs_input > working > idle > off). Closed tabs never fire `SessionEnd`, so stale states expire by age (`WORKING_MAX_AGE_SECS` etc.).
- `Notification` fires on idle timeout too: `idle_prompt` must route to idle, only `permission_prompt|elicitation_dialog` to needs_input.
- The animation daemon ignores SIGHUP and self-heals; it exits after `DAEMON_MAX_RUNTIME`.

## Never

- Commit `hue_config.sh` (holds the bridge app key) or edit `~/.claude/settings.json` without Steve's OK.
- Push to `main` without Steve's OK (the repo is public).

## Session routine

- If a change makes `README.md` wrong, fix it in the same commit.
