# OpenCode Plugin Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a one-install OpenCode V2 plugin that registers DBHub's read-only MCP server and the existing setup/explore skills.

**Architecture:** `plugin/` keeps serving Claude Code and Codex; adding `package.json`, `opencode.ts`, and `opencode-data.ts` makes the same directory a loadable OpenCode plugin package that reuses `dbhub.toml` and `skills/*/SKILL.md`. A pure helper builds the server config and skill data so Vitest can test it without `@opencode/plugin`; the entry only wires those values into OpenCode transforms.

**Tech Stack:** TypeScript ESM, Vitest, Node.js built-ins (`node:fs`, `node:path`, `node:url`), OpenCode V2 plugin API (`@opencode/plugin`), Mintlify MDX docs.

**Spec:** `docs/superpowers/specs/2026-12-19-opencode-plugin-design.md`

## Global Constraints

- Target OpenCode V2's plugin API (`@opencode/plugin`, verified against OpenCode 2.6.1 and `@opencode/plugin` 2.6.4 types).
- `plugin/dbhub.toml` is the single read-only policy (`readonly = true`, `max_rows = 1000`, `dsn = "${DBHUB_DSN}"`); do not edit or duplicate it.
- Version pin: the plugin MCP command uses `@bytebase/dbhub@<version>` where `<version>` comes from `plugin/package.json`; `scripts/sync-version.mjs` keeps `plugin/package.json` equal to root `package.json`; the root `package.json` `version` script must `git add` it.
- `DBHUB_DSN` comes from the OpenCode background server environment; forward it only when defined.
- Keep Claude Code (`.claude-plugin/plugin.json`, `.mcp.json`), Codex (`.codex-plugin/plugin.json`, `mcp.codex.json`), and MCPB consistency tests passing.
- Install/docs target the fork spec `github:febridev/dbhub#main::path:plugin` and the local checkout path `./plugin`.

## Review Focus

- `DBHUB_DSN` unset: plugin still registers `dbhub` without an empty environment entry; the server should fail with its own missing-variable error, not a malformed DSN. Covered by Task 1 env-unset test.
- DSN with spaces/special shell characters: passed verbatim in the `environment` object; never interpolated into a shell string. Covered by Task 1 verbatim-DSN test.
- Skill frontmatter: description read from frontmatter, body delivered without frontmatter; both skills resolve to existing files. Covered by Task 1 skills test.
- Version drift: syncing `package.json` must update `plugin/package.json`, and the release commit must stage it. Covered by Task 1 version tests (including the existing sync-version staging test).
- Shared directory compatibility: adding `plugin/package.json` must not break Claude Code/Codex/MCPB tests or MCPB TOML parity. Covered by full test runs in Task 1 and Task 2.

---

### Task 1: OpenCode plugin package and runtime

**Files:**
- Create: `plugin/package.json`
- Create: `plugin/opencode-data.ts`
- Create: `plugin/opencode.ts`
- Modify: `src/__tests__/plugin-consistency.test.ts`
- Modify: `scripts/sync-version.mjs`
- Modify: `package.json` (the `version` script)

**Interfaces:**
- Consumes: existing `plugin/dbhub.toml`, `plugin/skills/setup/SKILL.md`, `plugin/skills/explore/SKILL.md`, root `package.json`.
- Produces:
  - `plugin/opencode-data.ts`:
    ```ts
    export interface OpenCodePluginData {
      version: string;
      configPath: string;
      mcp: {
        type: "local";
        command: string[];
        environment?: Record<string, string>;
        timeout: { startup: number };
      };
      skills: Array<{
        id: string;
        name: string;
        description?: string;
        path: string;
        content: string;
      }>;
    }
    export function readOpenCodePluginData(
      root?: string,
      env?: NodeJS.ProcessEnv,
    ): OpenCodePluginData;
    ```
  - `plugin/opencode.ts` default export: `Plugin.define({ id: "dbhub", async setup(ctx) { ... } })`.

- [ ] **Step 1: Write the failing OpenCode consistency tests**

In `src/__tests__/plugin-consistency.test.ts`, add at the top with the other imports:

```ts
import { readOpenCodePluginData } from "../../plugin/opencode-data.js";
```

Append this block to the file:

```ts
describe("OpenCode plugin consistency", () => {
  const pkg = readJson("package.json");
  const opencodePkg = readJson("plugin/package.json");
  const pluginRoot = path.join(repoRoot, "plugin");
  const data = readOpenCodePluginData(pluginRoot, { DBHUB_DSN: "sqlite:///:memory:" });

  it("plugin package version matches package.json", () => {
    expect(opencodePkg.version).toBe(pkg.version);
  });

  it("exports the OpenCode entry, ships the bundled assets, and depends on @opencode/plugin", () => {
    expect(opencodePkg.type).toBe("module");
    expect(opencodePkg.exports["."]).toBe("./opencode.ts");
    expect(opencodePkg.dependencies["@opencode/plugin"]).toBeTruthy();
    expect(opencodePkg.files).toEqual(
      expect.arrayContaining(["opencode.ts", "opencode-data.ts", "dbhub.toml", "skills"])
    );
    expect(fs.existsSync(path.join(pluginRoot, opencodePkg.exports["."]))).toBe(true);
  });

  it("entry registers the dbhub server and skills through OpenCode transforms", () => {
    const entry = fs.readFileSync(path.join(pluginRoot, "opencode.ts"), "utf-8");
    expect(entry).toContain('id: "dbhub"');
    expect(entry).toContain("ctx.mcp.transform");
    expect(entry).toContain("ctx.skill.transform");
  });

  it("registers a local dbhub server pinned to the plugin version with the bundled read-only config", () => {
    expect(data.mcp).toEqual({
      type: "local",
      command: [
        "npx",
        "-y",
        `@bytebase/dbhub@${pkg.version}`,
        "--transport",
        "stdio",
        "--config",
        path.join(pluginRoot, "dbhub.toml"),
      ],
      environment: { DBHUB_DSN: "sqlite:///:memory:" },
      timeout: { startup: 120_000 },
    });
  });

  it("omits DBHUB_DSN when it is unset", () => {
    expect(readOpenCodePluginData(pluginRoot, {}).mcp.environment).toBeUndefined();
  });

  it("forwards a DSN with spaces and special characters verbatim", () => {
    const dsn = "sqlite:///tmp/my db $HOME?.db";
    expect(readOpenCodePluginData(pluginRoot, { DBHUB_DSN: dsn }).mcp.environment).toEqual({
      DBHUB_DSN: dsn,
    });
  });

  it("registers both shared SKILL.md files with frontmatter stripped", () => {
    expect(data.skills.map((s) => [s.id, s.name])).toEqual([
      ["dbhub-setup", "DBHub Setup"],
      ["dbhub-explore", "DBHub Explore"],
    ]);
    for (const skill of data.skills) {
      expect(skill.description).toBeTruthy();
      expect(skill.path.startsWith(pluginRoot)).toBe(true);
      expect(skill.content.startsWith("---")).toBe(false);
      expect(skill.content.trim().length).toBeGreaterThan(0);
      expect(fs.existsSync(skill.path)).toBe(true);
    }
  });
});
```

- [ ] **Step 2: Run the test file to verify the new tests fail**

Run: `pnpm test src/__tests__/plugin-consistency.test.ts`
Expected: FAIL — `Cannot find module '../../plugin/opencode-data.js'` (and missing `plugin/package.json`).

- [ ] **Step 3: Create `plugin/package.json`**

```json
{
  "name": "dbhub-opencode-plugin",
  "version": "2.3.0",
  "type": "module",
  "exports": {
    ".": "./opencode.ts"
  },
  "files": [
    "opencode.ts",
    "opencode-data.ts",
    "dbhub.toml",
    "skills"
  ],
  "dependencies": {
    "@opencode/plugin": "^2.6.4"
  }
}
```

- [ ] **Step 4: Create `plugin/opencode-data.ts`**

Implement `readOpenCodePluginData(root = path.dirname(fileURLToPath(import.meta.url)), env = process.env)` as declared in Interfaces:

- Read `package.json` in `root` and take its `version`.
- Set `configPath = path.join(root, "dbhub.toml")`.
- Build `mcp`: type `"local"`, command `["npx", "-y", \`@bytebase/dbhub@${version}\`, "--transport", "stdio", "--config", configPath]`, `timeout: { startup: 120_000 }` (matches the Codex plugin's allowance for a first-run `npx` download), and include `environment: { DBHUB_DSN: env.DBHUB_DSN }` only when `env.DBHUB_DSN` is set.
- Map these two skill entries:
  - `{ dir: "setup", id: "dbhub-setup", name: "DBHub Setup" }`
  - `{ dir: "explore", id: "dbhub-explore", name: "DBHub Explore" }`
  Read `skills/<dir>/SKILL.md`; extract the `description:` line from leading `---` frontmatter and return `content` with the frontmatter block removed. Keep `path` as the absolute SKILL.md path.

- [ ] **Step 5: Create `plugin/opencode.ts`**

```ts
import { Plugin, Skill } from "@opencode/plugin";
import { readOpenCodePluginData } from "./opencode-data.js";

export default Plugin.define({
  id: "dbhub",
  async setup(ctx) {
    const data = readOpenCodePluginData();
    await ctx.mcp.transform((editor) => {
      editor.set("dbhub", data.mcp);
    });
    await ctx.skill.transform((editor) => {
      for (const skill of data.skills) {
        editor.add({
          id: Skill.ID.make(skill.id),
          name: Skill.Name.make(skill.name),
          description: skill.description,
          path: Skill.Info.fields.path.make(skill.path),
          content: skill.content,
        });
      }
    });
  },
});
```

- [ ] **Step 6: Wire version sync**

- In `scripts/sync-version.mjs`, update the comment and add `"plugin/package.json"` to the manifest loop array so `manifest.version = version` rewrites it alongside the Claude Code and Codex manifests.
- In root `package.json`, add `plugin/package.json` to the `git add` list in the `version` script.

- [ ] **Step 7: Run tests and typecheck to verify they pass**

Run: `pnpm test src/__tests__/plugin-consistency.test.ts && pnpm typecheck`
Expected: all consistency tests pass (including the existing "version hook stages every file sync-version rewrites" test) and typecheck exits 0.

Also run `node scripts/sync-version.mjs && git diff --exit-code` and expect exit 0 (version already 2.3.0, no drift).

- [ ] **Step 8: Smoke-test loading the real plugin in OpenCode with a throwaway project config**

```bash
T=$(mktemp -d)
printf '{"$schema":"https://opencode.ai/config.json","plugins":["%s/plugin"]}\n' "$PWD" > "$T/opencode.jsonc"
(cd "$T" && opencode plugin list)
```

Expected: output contains a `dbhub` row with source `<repo>/plugin`. Do not edit global `~/.config/opencode` config. If the server connection logs an error because `DBHUB_DSN` is unset in the already-running background service, that is expected; plugin load and registration succeeded. (Only run `opencode service restart` if a throwaway check with `DBHUB_DSN` is needed.)

- [ ] **Step 9: Commit**

```bash
git add plugin/package.json plugin/opencode-data.ts plugin/opencode.ts src/__tests__/plugin-consistency.test.ts scripts/sync-version.mjs package.json
git commit -m "feat(opencode): add OpenCode plugin package"
```

---

### Task 2: Docs and shared setup skill for OpenCode

**Files:**
- Modify: `plugin/skills/setup/SKILL.md`
- Create: `docs/opencode-plugin.mdx`
- Modify: `docs/docs.json`
- Modify: `docs/installation.mdx`
- Modify: `README.md`
- Modify: `plugin/README.md`

**Interfaces:**
- Consumes: Task 1 plugin installed via `github:febridev/dbhub#main::path:plugin` or local `./plugin`.
- Produces: docs page `/opencode-plugin` and OpenCode instructions in the shared skill and READMEs.

- [ ] **Step 1: Add OpenCode to `plugin/skills/setup/SKILL.md`**

- DSN-location intro: add `- **OpenCode:** read from the \`DBHUB_DSN\` environment variable the OpenCode background server started with.`
- Step 2: add OpenCode instruction to add `export DBHUB_DSN='<dsn>'` to their shell profile and, if OpenCode is already running, run `opencode service restart` before reopening it.
- Step 3: add `- **OpenCode:** open \`/mcps\` and confirm \`dbhub\` is connected.`
- Troubleshooting unset-variable bullet: mention OpenCode; an already-running background server keeps its original environment, so run `opencode service restart` after exporting; if a desktop app doesn't inherit shell env, register DBHub directly as in the last section.
- "When this plugin isn't enough" command block: add:
  ```bash
  # OpenCode
  opencode mcp add dbhub -- npx -y @bytebase/dbhub@latest --transport stdio --config /path/to/dbhub.toml
  ```
  and mention removing the plugin from OpenCode's `plugins` config afterwards to avoid two servers.

- [ ] **Step 2: Create `docs/opencode-plugin.mdx`**

Model it on `docs/codex-plugin.mdx` with frontmatter:
`title: "OpenCode Plugin"` and `description: "Install DBHub in OpenCode as a plugin — read-only MCP server plus setup and schema-exploration skills"`.
Cover:

- Native install path for OpenCode; one install adds the `dbhub` MCP server, `dbhub-setup`, and `dbhub-explore`; same `plugin/` directory as Claude Code/Codex; read-only by design.
- Included bullets: MCP server runs `npx @bytebase/dbhub` pinned to the plugin version over stdio with the bundled read-only config; skills `dbhub-setup` / `dbhub-explore` described by their SKILL.md descriptions (`dbhub-setup` helps build the DSN, troubleshoot, and graduate to a TOML config; `dbhub-explore` teaches `search_objects` progressive disclosure `names` → `summary` → `full`).
- Install:
  ```bash
  export DBHUB_DSN="postgres://user:password@localhost:5432/dbname"
  opencode service restart
  opencode plugin add 'github:febridev/dbhub#main::path:plugin'
  ```
  Explain `opencode service restart` is needed if OpenCode's background server is already running so it picks up `DBHUB_DSN`; confirm with `/mcps` (`dbhub` connected) and mention loading skills via `@dbhub-setup` / `@dbhub-explore`.
- Note: unset `DBHUB_DSN` exits at startup with `references unset environment variable(s): DBHUB_DSN`; restarts/desktop env caveat; manual registration fallback.
- Note: Node.js >= 22.5.0; first `npx` download can take a minute (plugin sets a 120 s startup timeout); machine connects directly to the database (VPN/network allow-list).
- Development: `opencode.jsonc` at the repo root with `"plugins": ["./plugin"]` (or an absolute path).
- Read-only by design: same bundled policy (`readonly = true`, `max_rows = 1000` + engine-level read-only); use a least-privilege read-only account; link `/config/read-only-mode`.
- When to use manual registration:
  ```bash
  opencode mcp add dbhub -- npx -y @bytebase/dbhub@latest --transport stdio --config /path/to/dbhub.toml
  ```
  Remove the plugin with `opencode plugin remove 'github:febridev/dbhub#main::path:plugin'` when using manual registration; link `/installation#opencode`.

- [ ] **Step 3: Wire docs navigation and installation guide**

- `docs/docs.json`: Installation pages array becomes `["mcpb", "claude-code-plugin", "codex-plugin", "opencode-plugin"]`.
- `docs/installation.mdx`:
  - Add `## OpenCode Plugin` after `## Codex Plugin`: one paragraph describing the plugin, `DBHUB_DSN`, and read-only design.
  - Add `### OpenCode` after the Codex client-integration section with:
    - Note pointing to `/opencode-plugin` for the one-command read-only install with skills.
    - CLI tab: `opencode mcp add dbhub --global -- npx -y @bytebase/dbhub@latest --transport stdio --dsn "postgres://user:password@localhost:5432/dbname"` and demo variant `opencode mcp add dbhub -- npx -y @bytebase/dbhub@latest --transport stdio --demo`.
    - Config tab: `opencode.jsonc` snippet using `mcp.servers.dbhub` with `"type": "local"`, `command: ["npx", "-y", "@bytebase/dbhub@latest", "--transport", "stdio", "--config", "/path/to/dbhub.toml"]`, and `"environment": { "DBHUB_DSN": "{env:DBHUB_DSN}" }`.
    - Verification tab: `opencode mcp list` and `/mcps` inside OpenCode.
    - Reference link: `https://opencode.ai/docs/mcp-servers`.

- [ ] **Step 4: Update READMEs**

- `README.md` Installation section after Codex: add OpenCode mention and install command:
  ```bash
  opencode plugin add 'github:febridev/dbhub#main::path:plugin'
  ```
  noting it reads `DBHUB_DSN` and linking `https://dbhub.ai/opencode-plugin`.
- `plugin/README.md`:
  - Title and intro now cover Claude Code, Codex, and OpenCode (OpenCode loads `package.json` + `opencode.ts` + `opencode-data.ts`).
  - What's included: clarify skill IDs per host (`dbhub:setup`/`dbhub:explore` in Claude Code and Codex; `dbhub-setup`/`dbhub-explore` in OpenCode).
  - Add `### OpenCode` install section with `opencode plugin add 'github:febridev/dbhub#main::path:plugin'`, `DBHUB_DSN` + `opencode service restart`, development via `"plugins": ["./plugin"]`, and `/mcps`.
  - "Need write access..." command block: add `# OpenCode` manual `opencode mcp add dbhub -- npx -y @bytebase/dbhub@latest --transport stdio --config /path/to/dbhub.toml`.

- [ ] **Step 5: Verify docs JSON and tests**

Run:

```bash
node -e 'JSON.parse(require("fs").readFileSync("docs/docs.json","utf8"))'
pnpm test
pnpm typecheck
```

Expected: JSON parses, full unit test suite passes, typecheck exits 0.

- [ ] **Step 6: Commit**

```bash
git add plugin/skills/setup/SKILL.md docs/opencode-plugin.mdx docs/docs.json docs/installation.mdx README.md plugin/README.md
git commit -m "docs(opencode): document OpenCode plugin and setup skill"
```
