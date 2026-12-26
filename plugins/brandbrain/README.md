# BrandBrain MCP plugin for Codex and Claude Code

Version 0.4.0. This plugin bundles the unified **`brandbrain`** skill and the hosted `brandbrain`
MCP connector at `https://api.brandbrain.dev/mcp` for brand kits, `DESIGN.md` design systems,
captured desktop/mobile/dark-mode UI screens, website crawls, and studio image/video generation.

- **Setup UI:** https://brandbrain.dev/connect
- **Full guide:** https://brandbrain.dev/docs/connectors
- **Single-shot LLM reference:** https://brandbrain.dev/llms.txt

## Install

### Claude Code (Marketplace)

```sh
claude plugin marketplace add usebrandbrain/brandbrain
claude plugin install brandbrain@brandbrain
```

### OpenAI Codex (Marketplace)

```sh
git clone https://github.com/usebrandbrain/brandbrain.git ~/.brandbrain-marketplace/brandbrain
codex plugin marketplace add ~/.brandbrain-marketplace/brandbrain
codex plugin add brandbrain@brandbrain
```

### Any Agent CLI (`npx`)

```sh
npx skills add usebrandbrain/brandbrain
# or directly from brandbrain.dev:
npx skills add https://brandbrain.dev
```

Or download https://brandbrain.dev/downloads/brandbrain-plugin.zip, extract it, and run `codex plugin marketplace add ./brandbrain` / `claude plugin marketplace add ./brandbrain`.

Start a new chat, then authenticate through the client's MCP connection controls
(`/mcp` in Claude Code). Review the requesting app and continue with Google.
Keep one BrandBrain connection per client: disable any duplicate bare MCP entry.
To update, replace the bundle, update the marketplace in your client, and restart.
For local development: `claude --plugin-dir ./plugins/brandbrain`.

## Brand kits, design systems (`DESIGN.md`), screens & crawls

| Tool | Use |
| --- | --- |
| `get_brand` | Fetches a brand's logos, palette, fonts, socials, metadata, and BrandBrain links by `slug` or `url`. |
| `search_brands` | Searches the BrandBrain catalog by name, slug, or domain. |
| `get_brand_design_system` | Returns a drop-in `DESIGN.md` (`format: "design_md"`), structured `spec`, `css`, `tailwind`, `dtcg`, or paginated raw evidence across `palette`, `typography`, `spacing`, `elevation`, `layout`, `motion`, `components`, `tokens`, `icons`, and `logos`. |
| `get_brand_screens` | Lists captured desktop, mobile, dark-mode, motion, and sign-in/settings flow screens stored in BrandBrain. |
| `start_brand_collection` | Crawls a public URL (e.g. `https://photon.codes/`) for brand assets, light/dark desktop & mobile screens, and design system (`colorScheme: "both"`). |
| `get_brand_collection` | Checks crawl progress, capture counts, and `/brands/<slug>` links. |
| `list_brand_collections` / `get_agent_status` / `trace_brand_crawl` | Lists recent collection jobs, inspects worker health, and traces active or historical crawls. |

### Single-shot starter prompt

```text
Using the BrandBrain MCP, pull the full brand kit for vercel: call get_brand, get_brand_design_system with format "design_md", and get_brand_screens (screen: "web").
```

## Make and find images

Approve the total price cap once for the requested images. Claude can then
check progress after reconnecting. Keep the receipt from the first call.

```text
generate_image {"prompt":"A linen lamp in a sunlit reading nook","max_cost_usd":0.05}
get_generation {"generation_id":"<receipt>"}
get_generation {"generation_id":"<receipt>","include_results":true}
```

Copy the returned ID into both reads. Follow `retry_after_seconds` while
running. Use the last call when finished to retrieve previews, links and cost.
A timeout during a read can be retried using the same receipt.

| Tool | Use |
| --- | --- |
| `generate_image` | Paid. Makes 1–4 images in a studio project. Requires `max_cost_usd`, the most the whole call may cost. |
| `get_generation` | Checks a receipt or retrieves finished images and cost. Never pays. |
| `list_images` | Finds saved images in a workspace, by project or by a title and description search. |
| `get_image` | Shows one image's prompt, model, cost and links, with one preview. |
| `save_to_collection`, `list_collections` | Keeps generated images as reusable collections. |
| `cancel_generation` | Asks a running run to stop. |
| `upscale_image` | Upscales a saved image 2× or 4×. No provider is charged. |
| `list_image_models` | Shows each model's price, who pays, whether it fits the cap, and what `auto` would pick. |

`upload_reference_image` is for BrandBrain's own app and is not called by the model.
Graph tools (`create_asset_flow`, `start_asset_flow_run` and others) are for icon
sets, transparent or SVG packs and multi-step workflows; the skill's
`references/advanced.md` covers them.

## Spending

- Every `generate_image` call is paid. Claude Code asks you to approve each call.
  Other hosts may not ask, so read the cap in each request.
- Live runs need a provider key (added in BrandBrain under Connections → Image
  providers, or the server's key) and a spend ceiling set by the connector
  operator. Without a ceiling, paid calls are refused and nothing is charged.
- Connecting does not start any generation.

## What it sends and where

The plugin runs no hooks, scripts or local servers. Every tool call goes to the
BrandBrain API at `api.brandbrain.dev` under the account you signed in with.
Tool arguments include the brand names, slugs or website URLs you ask about,
image prompts and settings, and the workspace, project and image IDs you work
with. Crawls you start visit the public website you give and store its brand
assets and screens in BrandBrain. Generated images and videos are saved in
your BrandBrain workspace. Paid generation runs through the image or video
provider your workspace is set up to use, under the price cap shown in each
call.

## Connection

For a hosted connection, do not call the local `login_brandbrain` or
`logout_brandbrain` tools. Reconnect or disconnect through the client. Removing
the connection removes the credentials that client holds.

## Maintainers

The canonical `brandbrain` skill lives in `mcp/flow-orchestrator/skill`. Sync it into
`plugins/brandbrain/skills/brandbrain` and rebuild the public download with
`python3 scripts/sync-brandbrain-plugin.py`; `--check` detects drift. Both
manifests (`.claude-plugin/plugin.json` and `.codex-plugin/plugin.json`) carry the
same version.
