# OpenCode plugin for DBHub

Date: 2026-12-19
Status: Proposed

## Intent

Give OpenCode users the same one-install, read-only DBHub setup that Claude Code and Codex get: one plugin registers the `dbhub` MCP server (with the bundled read-only `plugin/dbhub.toml`) and the setup/explore skills. Today OpenCode can only use DBHub as a manually configured generic MCP server.

## Goals

- Add an OpenCode V2 plugin to the existing `plugin/` directory, exposed as a package via `plugin/package.json` alongside the Claude Code and Codex manifests.
- Register MCP server `dbhub` through `ctx.mcp.transform`: `npx -y @bytebase/dbhub@<version> --transport stdio --config <plugin>/dbhub.toml`, with the version taken from `plugin/package.json` (synced from the root `package.json`), and the DSN from `DBHUB_DSN` (explicitly forwarded if the spawned server does not inherit it).
- Register the existing `skills/setup` and `skills/explore` through `ctx.skill.transform` as `dbhub-setup` and `dbhub-explore`, reading the SKILL.md files relative to the plugin entry so one copy serves all three hosts.
- Update `plugin/skills/setup/SKILL.md` with OpenCode instructions: DSN in `DBHUB_DSN`, reconnect via `/mcps`, and manual `opencode mcp add` fallback when the plugin is not enough.
- Documentation: new `docs/opencode-plugin.mdx` plus nav entry in `docs/docs.json`, an OpenCode section in `docs/installation.mdx`, a README install mention, and an OpenCode section in `plugin/README.md`.
- Version sync and consistency tests: `scripts/sync-version.mjs` rewrites `plugin/package.json` (and the root `version` hook stages it); `src/__tests__/plugin-consistency.test.ts` checks the plugin version, package export, bundled `dbhub.toml` usage, version pin, and `DBHUB_DSN` forwarding.

## Non-goals

- No server-side DBHub changes: OpenCode already works with DBHub's stdio/HTTP transports and 2026-07-28/legacy protocol, including Code Mode.
- No npm publish of the plugin; install is from the repo (`opencode plugin add github:febridev/dbhub::path:plugin`) or a local checkout path.
- No plugin options, marketplace, or extra commands/skills.
- No duplicate read-only policy: `plugin/dbhub.toml` remains the single source, shared with the MCPB bundle check.

## Constraints

- One `plugin/` directory continues to serve Claude Code, Codex, and OpenCode.
- Target OpenCode V2's plugin API (`@opencode/plugin`), matching the installed OpenCode 2.6.x.
- Existing tests, typecheck, and `plugin-consistency.test.ts` must keep passing.

## Approaches considered

1. **OpenCode plugin (picked):** native one-install path mirroring Claude Code and Codex; a small TypeScript entry plus `plugin/package.json` reusing the bundled config and skills.
2. **Docs-only manual `opencode mcp add`:** zero runtime code, but no automatic read-only config or skills and more user setup.
3. **Server-side change:** nothing is missing in DBHub's server behavior for OpenCode, so it would add scope without user-visible benefit.

## Design calls

- Plugin entry `plugin/opencode.ts` exports `Plugin.define({ id: "dbhub", setup(ctx) { ... } })`; `plugin/package.json` is named `dbhub-opencode-plugin`, exports `.` to the TS entry, and declares `@opencode/plugin` as a dependency.
- Version, `dbhub.toml` path, and skill files are resolved from `import.meta.url` so git-installed and local-checkout loading both work.
- Skills use IDs `dbhub-setup` and `dbhub-explore`, descriptions from the existing SKILL.md frontmatter, and bodies with frontmatter stripped.
- Documentation install commands target the fork (`github:febridev/dbhub::path:plugin`), with the local checkout path (`./plugin` in `opencode.jsonc`) shown for development.
- `DBHUB_DSN` stays in the environment, matching the Codex plugin; the setup skill documents the desktop/non-inherited-env fallback to manual `opencode mcp add` with `--config`.

## Left to the builder

- Check the exact `@opencode/plugin` types and fields for `ctx.mcp.transform` and `ctx.skill.transform` against OpenCode 2.6.x, and whether the spawned MCP server inherits `DBHUB_DSN` or needs it forwarded explicitly.
- Smoke-test loading the plugin in a throwaway OpenCode config and confirm the `dbhub` server and both skills appear.
