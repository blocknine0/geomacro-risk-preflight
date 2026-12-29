# geomacro-risk-preflight

Portable AI-agent plugin and skill for [GeoMacro Live](https://geomacro.live), a fail-closed pre-execution geopolitical, macro/FX, and critical-minerals Risk Gate covering 100+ countries.

## What It Includes
- **Remote HTTP MCP config (`.mcp.json`):** connects directly to GeoMacro's 15-tool hosted MCP server (`https://geomacro.live/api/mcp`) with keyless discovery and Ed25519 receipt verification.
- **Agent Skill (`skills/geomacro-risk-preflight/SKILL.md`):** guides agents through three workflows (Cross-Border Treasury Preflight, AI Agent Pre-Action Guardrail, and Critical Minerals Sourcing Corridor Check).
- **Cursor manifest (`.cursor-plugin/plugin.json`)** and **Codex manifest (`.codex-plugin/plugin.json`)**.

## Safety & Pricing
- Always call `check_query_availability` first (free).
- Advisory only (`execution_authorized: false`); customer retains full approval and execution control.
- Fail-closed billing (`$0` charged on insufficient evidence).
- `$0.05` FOCUSED, `$0.15` STANDARD, `$0.25` COMPLEX per eligible call (x402 v2 on Base, Polygon, Arc, BNB Smart Chain in USDC; X Layer in USDt0/USDC) or `$15 / $30 / $60` one-time credit packs (never expire) at https://geomacro.live/pricing.
- Note: the hosted remote HTTP MCP server exposes 15 tools; the separate standalone local stdio package (`npx -y geomacro-risk-gate-mcp`) is a smaller surface.

## Links
- Website: https://geomacro.live
- Docs: https://geomacro.live/docs
- Privacy: https://geomacro.live/privacy
- Terms: https://geomacro.live/terms
- Support: contact@geomacro.live
