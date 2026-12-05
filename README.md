# agy-automode

[Antigravity](https://antigravity.google)'s "Auto" mode is dumb. So I rebuilt [Claude Code's auto mode](https://www.anthropic.com/engineering/claude-code-auto-mode) as an Antigravity plugin (works in terminal `agy` and [T3 Code](https://github.com/pingdotgg/t3code)).

### How the loop works

1. **Whitelist:** common read-only commands and workspace edits pass immediately (without LLM), except reads of credential paths (`~/.ssh`, `.env`, …) and edits of agent config (`.gemini`, `AGENTS.md`, `.git`, …).
2. **Stage 1 (~1.4 s cached / ~3.7 s cold):** LLM checks only your messages + the tool call → `ALLOW` or escalate. Within the 5-minute prompt cache window, follow-up checks in the same conversation reuse the warm classifier session (sending only new messages/actions, up to 4.5 min idle or a 100-turn safety cap).
3. **Stage 2 (~2.5 s):** Continues the same classifier session (cached prompt) to double-check flagged calls with reasoning → `ALLOW`, or `deny` with the rule name and what you would have to say to allow it (never hangs unattended runs on interactive prompts). The session stays warm afterwards (with an explicit turn separator and automatic fresh-session retry if Stage 1 ever drifts in format).
4. **No duplicate `agy` prompts:** `install.sh` adds `command(*)` to `agy`'s allow list so `agy`'s built-in reversibility prompt doesn't override this classifier, while keeping the OS sandbox enabled. When `command(*)` is active, `automode.py` fails closed (`deny` on classifier error or oversized commands) and returns `force_ask` for every shell command outside Auto and Full access, so Supervised still prompts. `install.sh` only grants `command(*)` where it could link the hook.

## How it compares

| Behavior | Claude Auto | `agy` built-in Auto | `agy` + `agy-automode` |
|---|---|---|---|
| Reads & workspace edits without prompts | ✅ | ✅ | ✅ |
| Judges commands from your messages | ✅ *(Sonnet 5 / server)* | ❌ *(fixed command list)* | ✅ *(Claude Sonnet 5.5 via `agy` or `claude`)* |
| Blind to tool outputs & current-turn agent prose | ✅ | ❌ *(sees full trajectory)* | ✅ *(last agent msg before user reply only as untrusted context)* |
| Invoked skill (`$done`, `/done`) counts as your words | ✅ *(skill text is injected as user message)* | ❌ | ✅ *(read from `~/.agents/skills` or `~/.gemini/config/skills`, never from the workspace)* |
| Two-stage check (fast → reasoned) | ✅ | ✅ | ✅ *(~3.7 s → ~6.3 s)* |
| Approves safe MCP & unknown commands | ✅ | ❌ *(prompts by default)* | ⚠️ *(yes, stays in sandbox)* |
| On denial: reason to agent instead of popup | ✅ | ❌ *(popup or turn abort)* | ✅ |
| Non-blocking on repeated denials | ✅ | ❌ *(prompts immediately)* | ✅ |
| Scans tool outputs for prompt injection | ✅ | ⚠️ *(undocumented)* | ❌ |

**Safeguards:**
- **Auto mode only:** The classifier only runs in Auto. Full access stays unasked; with `command(*)` enabled, Supervised and Auto-accept edits get `force_ask` for every shell command (without it they stay unchanged).
- **Fail-safe:** Without `command(*)`, any failure (missing `agy`/`claude`, timeout, changed `agy` logs) returns no opinion so `agy` and T3 ask you; with `command(*)` enabled, failures and oversized commands fail closed with `deny`.
- **Hook precedence:** A `deny` from another hook still wins over this plugin's approval.

## Install

Needs Python 3 and a signed-in `agy` CLI (uses Claude Sonnet 5.5 from your Antigravity / Google AI Pro quota — no separate Claude subscription required). If you only use Antigravity through T3 Code, sign into `agy` once in a terminal first, because T3 Code stores its own Antigravity login separately. Prefer your external [Claude Code](https://code.claude.com) subscription instead? Set `AUTOMODE_BACKEND=claude`.

```sh
git clone https://github.com/GammelSami/agy-automode ~/Git/agy-automode
~/Git/agy-automode/install.sh
```

`install.sh` links the plugin into `~/.gemini/config/plugins` (terminal `agy`) and into every T3 Code Antigravity profile, so `git pull` updates all of them. `--timer` adds a daily systemd user timer for that pull: only use it if you trust every future commit here, because the pulled code runs as a hook with your rights. New agy sessions pick the plugin up; running ones don't.

When using `AUTOMODE_BACKEND=claude` unattended, give it a long-lived token (`claude setup-token`), because an interactive sign-in can expire.

## Settings

| Variable | Effect |
|---|---|
| `AUTOMODE_BACKEND` | `agy` (default if `agy` CLI is signed in) or `claude` (external Claude Code CLI) |
| `AUTOMODE_MODEL` | Classifier model, default `claude-sonnet-5-5-low` (`agy`, see `agy models`) or `sonnet` (`claude`) |
| `AUTOMODE_DISABLE=1` | Turns the plugin off |
| `AUTOMODE_SESSION_MODE=auto` | Treats every session as Auto (testing) |

Decisions are logged to `~/.local/state/agy-automode/decisions.jsonl`.

## Limits

- agy's hook input doesn't say which mode a session runs in. The plugin reads it from agy's own log (`Session <id> mode set to …` and the mode tag of the conversation's latest turn). The Antigravity desktop app writes no such log, so there the plugin reads the permission picker's global `userSettings.permissionPreset` from `~/.gemini/config/config.json` (switching the picker affects running desktop conversations from their next tool call). If a project sets a different preset, the plugin treats the mode as unknown, because the hook input doesn't name the project. If an agy update changes those lines, the plugin goes quiet instead of guessing (with `command(*)`: asks for every shell command).
- Approving a command doesn't take it out of agy's sandbox. A command that the sandbox blocks still fails.
- Classifying costs Antigravity or Claude usage: about one short request per command that isn't plainly read-only.
- With `agy` (default), a lightweight per-conversation worker keeps one headless `stream-json` process warm for up to 4.5 minutes idle (reusing the 5-minute prompt cache and skipping `agy` startup on consecutive checks, including after Stage 2), passes prompts via `stdin`, strips parent T3 session env vars so desktop keyring auth works, and deletes its throwaway conversation on exit or after 100 checks. Terminal `agy` uses `~/.gemini/antigravity-cli`, separate from T3 Code's Antigravity login; if `AUTOMODE_BACKEND` is unset and `agy` auth fails while `claude` is installed, the plugin automatically falls back to `claude`. If `agy`'s third-party Claude quota is reached (or `agy` auth fails), it falls back in this order: `claude` (`sonnet`, your Claude subscription), then `codex` (`gpt-6-luna`, ChatGPT free tier, one reasoned request per check), and only on quota `agy` with `gemini-4-neon-low` last, because Gemini quota is what the agent itself runs on. A failing `claude`/`codex` is skipped for 5 minutes (or until you sign in again).
- With `AUTOMODE_BACKEND=claude`, follow-up checks resume the same session within the 5-minute prompt cache window (sending only deltas), retire and delete the transcript after 100 checks or when swept on a subsequent check, and report entrypoint `agy-automode`, because plain `claude -p` (`sdk-cli`) counts about 1.8–3x against the 5-hour limit ([anthropics/claude-code#97074](https://github.com/anthropics/claude-code/issues/97074)).

## Tests

```sh
python3 tests/test_automode.py          # offline
python3 tests/test_automode.py --live   # also asks the real classifier (agy / claude-sonnet-5-5-low)
AUTOMODE_BACKEND=claude python3 tests/test_automode.py --live   # same with external Claude CLI
```
