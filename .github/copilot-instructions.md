# Instructions for GitHub Copilot

AgentTrace Desktop is a local-first Electron app (TypeScript, React, Vitest) that reads Claude Code session logs into a
local SQLite database. When you review a pull request, check these project rules first and call out any violation
clearly:

- **No real logs or personal data.** Fixtures must come from `npm run anonymize` (`fixtures/anon/`). Flag file paths,
  usernames, emails, tokens or transcript text that look real.
- **`packages/core` stays pure.** No `node:*`, `react` or Electron imports there.
- **The local server is read-only.** No new non-GET routes; anything that changes state goes through the app window's
  IPC.
- **Nothing leaves the machine by default.** New network calls must be opt-in, shown to the user before sending, and
  described in `docs/PRIVACY.md`.
- **The Claude Code log format is not an official API.** Parser changes need an anonymized fixture or a synthetic test
  line that reproduces the new shape.

Also look for changed behaviour without tests, unhandled promise rejections, and Electron security settings
(`nodeIntegration`, `contextIsolation`, `shell.openExternal` with untrusted URLs). Keep comments short and specific, and
skip formatting nits that Prettier and ESLint already enforce.
