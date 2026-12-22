# Meet.bot MCP server: how work gets done here

The general Meet.bot rules (no em dashes in anything we produce, how growth work is approved) are in the main app repo:
`/Users/vjong/Development/meetbot/app/CLAUDE.md`. (`/Users/vjong/Development/meetbot/meetbot-mcp` is an older clone of
this same GitHub repo; work here.)

## How Vincent wants the work done

Everything an agent needs to know about this project lives in this repo, never in a tool's private notes (Vincent,
2026-12-22): a rule or decision learned while working goes here or in `docs/`, in the same commit as the work.

- **Vincent publishes to npm.** He runs `npm publish` for `@meetbot/mcp`; agents prepare the release and check it
  afterwards with `npm view @meetbot/mcp version` (2026-06-14).

## Shipping: a GitHub push deploys nothing (verified 2026-06-14)

The repo ships to two independent places, and pushing `main` updates neither (on 2026-06-14 a push left `mcp.meet.bot`
on the old version):

- **Hosted server, `mcp.meet.bot`:** deploy with `railway up` from the repo. The Railway CLI is logged in as Vincent
  (project "Meetbot MCP", environment production). Verify through the server card:
  `curl "https://mcp.meet.bot/.well-known/mcp/server-card.json?cb=<n>"` and check `serverInfo.version` and the tool
  names (the query parameter busts caches; server-side fetch tools may cache for 15 minutes).
- **npm package, `@meetbot/mcp`:** Vincent runs `npm publish` (see above).

**Bump the version in every spot, they drift:** `package.json`, the constructor in `src/mcp-server.ts`, and in
`src/mcp-server-streamable.ts` both the constructor and the inline `serverCard` (on 2026-06-14 they read 1.2.10, 1.2.10
and 1.2.9).

Build: `npm run build` (tsc). Tests: `npm test` (jest).
