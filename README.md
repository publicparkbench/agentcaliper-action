# AgentCaliper Release Check Action

Deterministic CI release governance for **MCP `tools/list`**, **SEP-2640 Skills over MCP**, **A2A Agent Cards**, and **x402 payment challenges**, plus **Official MCP Registry** upstream dependency drift checks.

- **Self-contained:** Runs the bundled `dist/agentcaliper-check.mjs` directly from the pinned action version (zero runtime remote downloads).
- **Offline local audits:** `mode: audit` never leaves your GitHub Actions runner.

## Audit a local MCP / Skills / A2A / x402 capture against a baseline

```yaml
- uses: publicparkbench/agentcaliper-action@v0.6.0
  with:
    mode: audit
    protocol: mcp
    capture: captures/candidate.json
    baseline: captures/baseline.json
    max-tokens: '1000'
    fail-on-change: 'true'
```

## Check an upstream Official MCP Registry dependency

```yaml
- uses: publicparkbench/agentcaliper-action@v0.6.0
  with:
    mode: dependency
    dependency: dev.agentcaliper/registry-evidence
    since-version: 0.3.0
    fail-on-breaking: 'true'
```

## Inspect a server's longitudinal stability profile

```yaml
- uses: publicparkbench/agentcaliper-action@v0.6.0
  with:
    mode: profile
    dependency: dev.agentcaliper/registry-evidence
```

## Links & Team Governance

- **Live MCP Registry Index & Changelog:** https://agentcaliper.com/registry/
- **Google Workspace MCP 2027 Readiness Guide:** https://agentcaliper.com/guides/google-workspace-mcp-2027-readiness
- **Team Governance Pack ($149 one-time org license):** SHA-256 lockfiles, authenticated endpoint capture, 2027 Workspace/Gateway presets, and Ed25519-signed review packets — https://agentcaliper.com/team-governance/
- **MCP Dependency Monitoring ($49/mo):** Daily signed CI digests for up to 10 public dependencies — https://agentcaliper.com/monitoring/

Independent engineering tool by Public Park Bench (MIT licensed). Not affiliated with or endorsed by Anthropic or Google.
