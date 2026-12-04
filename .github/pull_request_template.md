## What and why

<!-- One or two sentences. Link the issue if there is one: "Closes #123". -->

## How it was tested

<!-- Commands you ran; screenshots for UI changes. -->

## Checklist

- [ ] `npm test`, `npm run lint` and `npm run typecheck` pass locally
- [ ] No real Claude Code logs or personal data in the diff (fixtures come from `npm run anonymize`)
- [ ] `packages/core` still has no `node:*`, `react` or Electron imports
- [ ] The local server is still read-only (no new non-GET routes)
- [ ] Any new network feature is opt-in and described in `docs/PRIVACY.md`
