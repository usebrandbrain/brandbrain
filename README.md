# BrandBrain

Official public **BrandBrain** MCP plugin marketplace, unified **`brandbrain`** agent skill, and documentation for Claude Code, OpenAI Codex, Claude, Cursor, VS Code, Windsurf, and any MCP-compatible assistant.

- **Website:** https://brandbrain.dev
- **Hosted MCP Endpoint (Streamable HTTP + Google OAuth PKCE):** `https://api.brandbrain.dev/mcp`
- **Setup & Interactive Prompt Builder:** https://brandbrain.dev/connect
- **Full MCP Docs:** https://brandbrain.dev/docs/connectors
- **Single-Shot LLM Reference:** https://brandbrain.dev/llms.txt
- **Agent Skills Discovery:** https://brandbrain.dev/.well-known/agent-skills/index.json

---

## Quick Install

### Claude Code (Plugin Marketplace)

```sh
claude plugin marketplace add usebrandbrain/brandbrain
claude plugin install brandbrain@brandbrain
```

Then run `/mcp` in Claude Code, select **BrandBrain**, and sign in with Google.

### OpenAI Codex (Plugin Marketplace)

```sh
git clone https://github.com/usebrandbrain/brandbrain.git ~/.brandbrain-marketplace/brandbrain
codex plugin marketplace add ~/.brandbrain-marketplace/brandbrain
codex plugin add brandbrain@brandbrain
```

Or connect via hosted MCP + `npx` skill:

```sh
codex mcp add brandbrain --url https://api.brandbrain.dev/mcp
codex mcp login brandbrain
npx skills add usebrandbrain/brandbrain
```

### Any Agent CLI (`npx`)

```sh
# Install the unified `brandbrain` skill for Claude Code, Codex, Cursor, Windsurf, VS Code, Antigravity, OpenCode:
npx skills add usebrandbrain/brandbrain
# or directly from brandbrain.dev:
npx skills add https://brandbrain.dev

# Bridge stdio-only MCP clients to the hosted OAuth endpoint:
npx -y mcp-remote https://api.brandbrain.dev/mcp
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "brandbrain": {
      "url": "https://api.brandbrain.dev/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "brandbrain": {
      "type": "http",
      "url": "https://api.brandbrain.dev/mcp"
    }
  }
}
```

### Claude (Web & Desktop)

Open **Settings → Connectors → Add custom connector**, name it **BrandBrain**, and paste `https://api.brandbrain.dev/mcp`.

---

## Single-Shot Prompt: Fetch a Design System (`DESIGN.md`) & Screens

Once connected, paste this into your assistant:

```text
Using the BrandBrain MCP (https://api.brandbrain.dev/mcp), pull the full brand kit, design system, and UI screens for "vercel":
1. Call get_brand {"slug": "vercel"} for logos, metadata, and canonical URLs.
2. Call get_brand_design_system {"brand": "vercel", "format": "design_md"} (or "css", "tailwind", "dtcg", "spec") for the extracted design tokens, typography, spacing, elevation, motion, and component patterns.
3. Call get_brand_screens {"brand": "vercel", "screen": "web", "page": 1, "limit": 24} (and screen: "mobile" if needed) to inspect the captured light/dark screens and core user flows.
4. If the brand is not in BrandBrain yet, call start_brand_crawl {"url": "https://...", "profile": "standard", "colorScheme": "both"} and trace progress with trace_brand_crawl {"jobId": "..."} until complete.
```

---

## Repository Layout

- `.claude-plugin/marketplace.json` — Claude Code plugin marketplace manifest (`brandbrain@brandbrain`)
- `.agents/plugins/marketplace.json` — OpenAI Codex plugin marketplace manifest (`brandbrain@brandbrain`)
- `plugins/brandbrain/` — Hosted MCP connector config + unified `brandbrain` skill (`skills/brandbrain/SKILL.md` & references)
- `docs/mcp.md` — Full BrandBrain MCP tool reference & onboarding guide
- `llms.txt` — Machine-readable single-shot reference (mirrored at https://brandbrain.dev/llms.txt)
