# Actumark Agent Skills (`actumark/skills`)

Official, installable **Agent Skills** for Physical AI and humanoid robot buyer diligence, warehouse fleet ROI & simulation benchmarking, and secondary-market `ACT-` RUID asset audits — powered live by **[Actumark](https://actumark.com)** (`https://actumark.com/api/mcp`).

> **MCP = the live data & tools · Skills = the expert playbook.**  
> Installing these skills teaches your AI assistant *how* to query Actumark rigorously, separate production fleets from demos, flag NDAA supply-chain exposure, cite `[T1]`–`[T4]` provenance tiers, and never trust headline OEM specs without duty-cycle normalization.

## Install

```bash
npx skills add actumark/skills
```

Works with Claude Code, Cursor, Codex, Antigravity, and any agent client that supports `SKILL.md`.

## Connect the Live Actumark MCP Server *(Free, Read-Only, No Key)*

Add this to your `mcp.json` (or install from the Official MCP Registry: **`com.actumark/actumark-physical-ai`** · **`v0.3.1`**):

```json
{
  "mcpServers": {
    "actumark-physical-ai": {
      "url": "https://actumark.com/api/mcp"
    }
  }
}
```

Every skill also includes an HTTP fallback using `https://actumark.com/llms.txt`, `https://actumark.com/robots/<slug>.md`, and `https://actumark.com/ruid/<RUID>` if MCP isn't wired up yet.

## Included Skills

| Skill | What It Does | Primary Actumark Tools |
| :--- | :--- | :--- |
| **[`physical-ai-diligence`](./skills/physical-ai-diligence/SKILL.md)** | Buyer & VC due diligence across 36 platforms and 5 morphologies (humanoids, wheeled dual-arms, mobile manipulators, quadrupeds, autonomous yard/AV vehicles) | `search_robots`, `compare_robots`, `estimate_tco`, `inspect_supply_chain_risk`, `list_deployments` |
| **[`warehouse-fleet-roi`](./skills/warehouse-fleet-roi/SKILL.md)** | Fleet Foundry v3.0 ROI, bottleneck & infra delta modeling (3 scenarios, 2D/3D + Rust/WASM, deterministic replay hashes + MuJoCo rigid-body calibration) | `estimate_tco`, `run_warehouse_sim`, `get_physics_calibration` |
| **[`ruid-asset-audit`](./skills/ruid-asset-audit/SKILL.md)** | Used-robot, lessor & insurer audits for `ACT-` Robot Unit IDs (odometers, battery SoH, falls, residual value bands) | `check_unit_history` |

## Links

- **Live Blue Book & *Fleet Foundry*:** https://actumark.com
- **Methodology & Editorial Firewall:** https://actumark.com/methodology
- **AI-Agent Digest:** https://actumark.com/llms.txt · https://actumark.com/llms-full.txt
- **Official MCP Registry:** `com.actumark/actumark-physical-ai`
- **Corrections / Right of Reply:** `corrections@actumark.com`

## License

MIT — see [LICENSE](./LICENSE).
