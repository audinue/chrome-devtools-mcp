# chrome-devtools-mcp fork

Fork of `ChromeDevTools/chrome-devtools-mcp` published as `@audinue/chrome-devtools-mcp` on GitHub Packages. Upstream agent notes are in `AGENTS.md`.

- Fork change: `src/utils/url.ts` allows every URL scheme (`isAllowedUrl` only checks that the URL parses; the `devtools:` block is gone). The `--file-navigations` and JavaScript-evaluation opt-outs are kept.
- The build needs a devtools-frontend + depot_tools checkout, so it only runs in CI: `.github/workflows/publish-github-packages.yml` checks out devtools-frontend at the latest `GitOrigin-RevId`, copies `src/` over `for_agents/src`, builds with gn/ninja, and publishes `<upstream version>-audinue.<run number>` with dist-tag `latest`.
- Upstream workflows are disabled in the fork's Actions settings.
- Sync upstream: `git fetch upstream && git rebase upstream/main`, then force-push `main`.
- Consumers: Claude Code MCP `devtools` and `devtools-dev` in `~/.claude.json`, Codex `~/.codex/config.toml`. Install auth lives in `~/.npmrc` (`@audinue:registry`).
