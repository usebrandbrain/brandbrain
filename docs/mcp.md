# BrandBrain MCP

Connect Claude Code, OpenAI Codex, Claude Web/Desktop, Cursor, VS Code, Windsurf, or any MCP client to **BrandBrain** (`brandbrain`) via **Plugin Marketplace**, **`npx`**, or direct **Hosted HTTP** for:

1. **Brand fetch & search** — look up any company's logos, color palette, typography, social profiles, and metadata.
2. **Design systems (`DESIGN.md` & tokens)** — pull drop-in `DESIGN.md`, structured JSON `spec`, `css` variables, `tailwind` theme snippets, or W3C `dtcg` tokens.
3. **Captured UI screens & core flows** — browse desktop, mobile, light/dark mode, sign-in/settings flows, and motion captures (served via Cloudflare R2 + Edge Cache).
4. **Website crawls & tracing** — trigger a full BrandBrain discovery + screen + design-system crawl from any public URL (e.g. `https://photon.codes/` or `https://lumalabs.ai/app`) and trace worker execution.
5. **Image & video generation** — create, iterate, upscale (free 2×/4×), organize, and inspect studio brand images and videos with explicit spend caps.

---

## Quick Start

- **Hosted MCP endpoint:** `https://api.brandbrain.dev/mcp`
- **Server & unified skill name:** `brandbrain`
- **Public marketplace & skills repo:** [https://github.com/usebrandbrain/brandbrain](https://github.com/usebrandbrain/brandbrain)
- **Install skill via `npx`:** `npx skills add usebrandbrain/brandbrain` (or `npx skills add https://brandbrain.dev`)
- **Claude Code Marketplace:** `claude plugin marketplace add usebrandbrain/brandbrain && claude plugin install brandbrain@brandbrain`
- **Agent Skills Discovery:** [https://brandbrain.dev/.well-known/agent-skills/index.json](https://brandbrain.dev/.well-known/agent-skills/index.json)
- **Single-shot LLM reference:** [https://brandbrain.dev/llms.txt](https://brandbrain.dev/llms.txt)
- **Setup UI:** [https://brandbrain.dev/connect](https://brandbrain.dev/connect)
- **Web guide:** [https://brandbrain.dev/docs/connectors](https://brandbrain.dev/docs/connectors)

### `npx` (All Agents — Skills + MCP)

```sh
# Install the unified `brandbrain` skill for Claude Code, Codex, Cursor, Windsurf, VS Code, Antigravity, OpenCode:
npx skills add usebrandbrain/brandbrain
# or directly from brandbrain.dev:
npx skills add https://brandbrain.dev

# Bridge any stdio-only MCP client to the hosted OAuth endpoint:
npx -y mcp-remote https://api.brandbrain.dev/mcp

# Or run the local stdio MCP server directly (operators / custom spend ceilings):
npx -y brandbrain-flow-orchestrator-mcp
```

### Claude Code (Marketplace or Hosted HTTP)

```sh
# Native GitHub Marketplace (hosted MCP + unified `brandbrain` skill)
claude plugin marketplace add usebrandbrain/brandbrain
claude plugin install brandbrain@brandbrain

# Or Hosted HTTP + npx skill (then run /mcp to sign in with Google)
claude mcp add --transport http brandbrain https://api.brandbrain.dev/mcp
npx skills add usebrandbrain/brandbrain
```

### OpenAI Codex (Marketplace or Hosted HTTP)

```sh
# Marketplace install (hosted MCP + unified `brandbrain` skill)
git clone https://github.com/usebrandbrain/brandbrain.git ~/.brandbrain-marketplace/brandbrain
codex plugin marketplace add ~/.brandbrain-marketplace/brandbrain
codex plugin add brandbrain@brandbrain

# Or Hosted HTTP + npx skill
codex mcp add brandbrain --url https://api.brandbrain.dev/mcp
codex mcp login brandbrain
npx skills add usebrandbrain/brandbrain
```

### Claude (Web & Desktop)

Open **Settings → Connectors → Add custom connector**, name it **BrandBrain**, and paste `https://api.brandbrain.dev/mcp`.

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
Pair with `npx skills add https://brandbrain.dev`.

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
Pair with `npx skills add https://brandbrain.dev`.

### Windsurf / Antigravity / Any Streamable HTTP MCP Client

```json
{
  "mcpServers": {
    "brandbrain": {
      "url": "https://api.brandbrain.dev/mcp"
    }
  }
}
```

### Local Stdio (Operators & Local Crawl Service)

```sh
codex mcp add brandbrain \
  --env BRANDBRAIN_API_URL=https://api.brandbrain.dev \
  --env BRANDBRAIN_APP_URL=https://brandbrain.dev \
  -- npx -y brandbrain-flow-orchestrator-mcp
```

For local web crawls + screen/design-system capture, start the local collection service (`task brand:collections:serve`, listening at `http://127.0.0.1:4471`) and pass `BRAND_COLLECTION_API_URL`, `BRAND_COLLECTION_API_TOKEN`, and `APP_DISCOVERY_API_TOKEN`.

---

## Single-Shot Prompt: Fetch Design System (`DESIGN.md`) & Screens

Paste this into any connected LLM (or point it at `https://brandbrain.dev/llms.txt`):

```text
Using the BrandBrain MCP (`https://api.brandbrain.dev/mcp`), pull the full brand kit for `vercel`:
1. Call `get_brand` with `{"slug": "vercel"}` for logos, metadata, and canonical links.
2. Call `get_brand_design_system` with `{"brand": "vercel", "format": "design_md"}` (and `format: "css"` or `"tailwind"` when writing styles) for the complete DESIGN.md tokens, typography, spacing, elevation, motion, and component patterns.
3. Call `get_brand_screens` with `{"brand": "vercel", "screen": "web", "page": 1, "limit": 24}` (and `screen: "mobile"` if needed) to inspect the captured light/dark screens and core flows.
4. If the brand isn't in BrandBrain yet, call `start_brand_crawl` with `{"url": "https://...", "profile": "standard", "colorScheme": "both"}` and track progress with `trace_brand_crawl` (local stdio / operator setups also expose `start_brand_collection` + `get_brand_collection`).
```

---

## Capabilities & Tools

### 1. Brand Fetch & Search (Available on Hosted & Stdio)

| Tool | Purpose | Example Arguments |
| --- | --- | --- |
| `get_brand` | Fetch a brand's logos, palette, fonts, socials, metadata, and BrandBrain links by `slug` or public `url` | `{"slug":"vercel"}` or `{"url":"https://vercel.com"}` |
| `search_brands` | Search the BrandBrain catalog by company name, slug, or domain | `{"query":"vercel","limit":10}` |

### 2. Fetch Design Systems & Captured Screens

| Tool | Purpose | Example Arguments |
| --- | --- | --- |
| `get_brand_design_system` | Fetch synthesized design-system spec (`format`: `design_md` for drop-in `DESIGN.md`, `spec` default JSON, `css`, `tailwind`, `dtcg`, `raw`) or paginate raw evidence across `palette`, `typography`, `spacing`, `elevation`, `layout`, `motion`, `components`, `tokens`, `icons`, `logos` | `{"brand":"vercel","format":"design_md"}` |
| `get_brand_screens` | List captured desktop, mobile, light/dark, motion, and sign-in/settings flow screens stored in BrandBrain | `{"brand":"vercel","screen":"web","page":1,"limit":24}` |

### 3. Trigger & Track Web Crawls

| Tool | Purpose | Example Arguments |
| --- | --- | --- |
| `start_brand_crawl` | Trigger a full cloud-to-agent crawl for any public website URL (brand assets + desktop/mobile/dark-mode screens + design system) on hosted or local MCP | `{"url":"https://photon.codes/","profile":"standard","colorScheme":"both"}` |
| `start_brand_collection` | Direct local/operator Playwright screen & design-system collection run (local stdio or `BRAND_COLLECTION_OPERATOR_ACCOUNTS`) | `{"url":"https://photon.codes/","profile":"standard","colorScheme":"both"}` |
| `get_brand_collection` | Poll crawl status, capture counts, publish state, and direct `/brands/<slug>` links | `{"id":"<32-hex-collection-id>"}` |
| `list_brand_collections` | List recent screen & design-system collection jobs (optionally filtered by brand slug) | `{"brand":"vercel","limit":10}` |
| `get_agent_status` | Inspect cloud agent fleet, local `BrandBrainAgent` worker/model state, and collection service health | `{"limit":10}` |
| `trace_brand_crawl` | Trace a discovery crawl + paired screen/design-system capture by `jobId`, `brand`, or `url` (or active crawl) with sanitized runtime logs | `{"url":"https://rareui.com/","logLines":20}` |

Profiles:
- `quick` — up to 2 pages (1 explicit path), ~3 min budget
- `standard` *(default)* — up to 4 detailed pages (3 explicit paths) + up to 30 desktop previews, ~10 min budget
- `site` — up to 8 detailed pages (7 explicit paths) + full frontier crawl, ~30 min budget
- `design` — design-system-only extraction (tokens, palette, typography, components) without full screen/motion capture

### 4. Image & Video Generation (Studio)

| Tool | Purpose | Example Arguments |
| --- | --- | --- |
| `generate_image` | Paid. Generate 1–4 brand images with an explicit `max_cost_usd` ceiling | `{"prompt":"Matte black bottle on slate","aspect_ratio":"16:9","max_cost_usd":0.05}` |
| `get_generation` | Wait for and retrieve generated image links, previews, and settled cost | `{"project_id":"…","run_ids":["…"]}` |
| `list_images` / `get_image` | Search saved studio images and retrieve full-res 1-hour `download_url` links | `{"query":"bottle"}` |
| `upscale_image` | Free 2× or 4× upscale on BrandBrain's upscaler | `{"image_id":"…","scale":2}` |
| `save_to_collection` / `list_collections` | Group saved studio images into reusable collections | `{"name":"Hero shots","image_ids":["…"]}` |
| `list_image_models` / `list_provider_keys` / `get_usage` | Inspect pricing, provider keys, and monthly allowance | `{"aspect_ratio":"16:9","quality":"high","max_cost_usd":0.05}` |
| `generate_video` / `get_video` / `list_video_models` | Generate short brand videos using your own or workspace provider key | `{"prompt":"Slow pan over matte bottle","max_cost_usd":1.0}` |

Multi-step graph workflows (icon sets, transparent/SVG packs) use `list_asset_flow_templates`, `create_asset_flow`, `validate_asset_flow`, and `start_asset_flow_run` (documented in [plugins/brandbrain/skills/brandbrain/references/advanced.md](../plugins/brandbrain/skills/brandbrain/references/advanced.md)).

---

## Auth, Spend Caps & Caching

- **Hosted OAuth:** Uses browser OAuth (Google + PKCE). Never paste API keys into prompts. Brand catalog, screens, design-system reads, and cloud-to-agent crawl/trace tools (`get_brand`, `search_brands`, `get_brand_screens`, `get_brand_design_system`, `start_brand_crawl`, `trace_brand_crawl`, `get_agent_status`) work directly for every signed-in account on `https://api.brandbrain.dev/mcp`; direct Playwright collection daemon tools (`start_brand_collection`, `get_brand_collection`, `list_brand_collections`) are enabled locally by default and gated on hosted MCP by `BRAND_COLLECTION_OPERATOR_ACCOUNTS`.
- **Spend caps:** Every paid `generate_image` call requires an explicit `max_cost_usd` confirmed by the user. `upscale_image` is always free.
- **Screen caching:** Captured screenshots and motion media are cached via Cloudflare R2 + Edge Cache (`Cache-Control: public, max-age=31536000, immutable` for content-addressed revisions).
