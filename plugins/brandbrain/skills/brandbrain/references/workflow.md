# Flow Orchestrator Workflow

Back to [SKILL.md](../SKILL.md). Make single images with `generate_image` first; this guide covers the graph tools.

Use this guide for single-image and general BrandBrain flows. For any multi-image set, icon/vector pack, contact sheet, transparent asset pack, or SVG set, read and follow `asset-sets.md`; its plan lifecycle, live boundary, local recovery, and delivery rules take precedence.

The staged examples below are individually approved image continuations. They do
not replace the manifest lifecycle for an asset-set pack.

## Recommended sequence

1. For a hosted connector, authenticate through the client OAuth controls and verify access with `list_asset_flow_templates`. For local stdio, call `whoami_brandbrain`; if required, call `login_brandbrain` and verify again.
2. Call `list_asset_flow_templates` before creating a session.
3. When the selected graph relies on local asset processing, call `get_flow_processor_health` before creating or mutating the session and require an enabled, available, zero-provider-token local runtime with pinned processor revisions and every capability used by the graph.
4. Call `create_asset_flow` with a discovered `templateId`, or with `goal` when template inference is appropriate. Preserve the returned `session.id` and `canvas_url`.
5. Call `get_asset_flow`, apply only the required edit, and validate after each material general-flow edit.
6. Call `validate_asset_flow`, then finish a `mock` run and inspect the persisted run. With the staged backend, explicitly select and mock each intended generation stage; one session mock is not a full-graph test.
7. Inspect the selected execution scope. Immediately before a live call, disclose the one reachable provider action, provider/model, scope, quality/size, idempotency key, and bounded cost, then wait for explicit confirmation.
8. Execute that one confirmed live call, inspect its persisted run/attempt, fetch outputs, and open the gallery.

A template-backed `goal` is patched into the scaffolded flow's brief prompt node (`prompt_brief` by convention, else the first prompt node); the create response reports `goal_applied_to_node_id`. Templates without a prompt node (asset-set templates such as `icon-set`) do not absorb the goal — put the subject into the plan brief and manifest items instead. Either way, fetch the stored graph and confirm the user's subject is actually present before running.

## Manifest-less template flows

A template flow without an asset-set plan node (for example `campaign-visual` producing a single hero image) works end-to-end without any manifest lifecycle:

```text
create_asset_flow
-> update_flow_node on the prompt_*/style_* nodes with the user's subject and style
-> set_generate_target on the generate node
-> validate_asset_flow
-> one confirmed live start_asset_flow_run
-> poll get_asset_flow_task to terminal
-> get_flow_outputs on the completed run
```

`get_flow_outputs` returns the generated image as the generate node's `raw_sheet` deliverable. Output-kind nodes are non-executable display nodes by design: targeting an output node (for example via `regenerate_asset_flow_node`) resolves to its generate producer and RE-RUNS paid generation. Never use regeneration to "fetch" outputs — always read them with `get_flow_outputs` on the already-completed run.

## Staged image graphs: backend availability first

Staged manifest-less session execution is an unreleased backend change in this
checkout. Do not infer deployment from an updated MCP package, a visible template,
or a saved canvas. Until the matching backend is deployed and verified, use one
session per image and explicit saved-original references between sessions. Never
use a multi-generate live run to discover whether the old runner can isolate it.

On the updated backend, both mock and live session calls select one generate.
Pass `targetNodeId`; omission selects the first generate in stored node order.
Targeting an output selects its producer and generates again. Other generators
are not dispatched as part of that call.

The `staged-campaign` starter has `generate_master` feeding independent
`generate_portrait` and `generate_landscape` branches through `output_master`.
Complete and inspect the master, then target one child at a time. Each generate
may consume one upstream output plus multiple explicit `ReferenceNode` inputs.
The child selects the newest eligible completed source in that session. Live
requires live source evidence and never uses a mock image. Mock accepts eligible
sources from either mode in newest-first order, so a targeted mock continuation
can use a verified live source before a separately confirmed live call. Inspect
the returned lineage. Durable sources bind exact immutable finalized artifacts.
A newer failed or empty run does not discard an earlier eligible source.
An otherwise relevant source with stale, broken or uncommitted evidence fails
closed instead of silently falling back. Legacy mock history without a frozen
producer snapshot is eligible only for mock validation, never live generation.

For durable source reuse, changing producer inputs, including prompt, style, model, reference
content or topology, invalidates its saved source. Run the producer again before
continuing. Preflight binds the exact source run, checkpoint, artifact and content
hash; a newer eligible source changes authority. Re-prepare and obtain fresh paid
confirmation after an authority change rather than replaying stale approval.

The local `floweval run --mode mock` evaluator can exercise the full graph in one
process. It is separate from session run APIs and does not prove that one MCP
session call executes all branches. See repository guide
`docs/flows/staged-image-graphs.md` and `evals/flows/staged-campaign/README.md`.

The saved [staged campaign playground](https://brandbrain.dev/crm/canvas/flow_session_4ab790298b48)
contains a copied reference and validated revision 3. Its setup made no production
runs or provider calls. Inspect its current revision before editing or executing.

## Run tools

- Use `run_asset_flow` for task-capable MCP clients. A client without task augmentation gets a structured `task_augmentation_required` guidance response naming the start+poll pair to use instead — follow it rather than retrying.
- Otherwise call `start_asset_flow_run`, then poll `get_asset_flow_task` to a terminal state. The task registry is per-process: start and poll MUST share one persistent MCP connection. A one-shot script that calls `start_asset_flow_run` and exits kills the dispatch mid-flight (the run may never reach the backend) — keep the connection open until the task is terminal.
- Preserve `sessionId`, `runId`, `taskId`, and `targetNodeId` exactly as returned.
- Treat task creation and the initial run response as dispatch acknowledgement only. Do not report success until the task is terminal and `get_asset_flow_run` confirms that same persisted run is terminal.
- Live runs poll up to 30 minutes by default (mock runs keep the short default), so a ~10-minute generation fits inside one task. If a run task still reports failed/timeout, call `get_asset_flow_run` before declaring failure: the backend run may have completed anyway, and its outputs remain fetchable with `get_flow_outputs`.
- Default to `mode=mock`. Never treat manifest approval, credentials, or an earlier paid confirmation as permission for a live provider call.

## Live and regeneration guidance

Require a valid graph, a terminal mock run for the intended target, and exactly one provider action in the prepared execution scope before requesting confirmation for live generation. On the staged backend, upstream generators supply saved references rather than executing again. On older backends, inspect the whole reachable provider scope and stop if isolation is unverified. Reject multi-provider live scope. For transparent delivery, also require `capabilities.background_removal.production_ready=true` immediately before live confirmation. Hard-stop every asset-set flow whose review node has `process.review.semantic_enabled=true`; an absent ProtoJSON boolean is false, and provider profile IDs or thresholds alone do not enable semantic review. The current asset-set execution surface cannot isolate a paid review as a separately confirmed dispatch.

Live runs are refused unless the MCP server process environment sets `BRANDBRAIN_MAX_PROVIDER_SPEND_USD_MICROS` (whole USD micros; 1000000 = $1.00) — the per-run spend ceiling the server authorizes up to. The user sets it in their MCP client configuration; there is deliberately no tool argument for it, and an agent cannot raise it. When it is missing or too low, stop and ask the user to raise it in their config; never try to work around the refusal.

For manifest-less regeneration on the updated staged backend, the target selects one generate or resolves an output to its producer. It still creates a new image and requires fresh confirmation for live mode. On older backends the runner may execute the full graph even with a target, so inspect the complete reachable scope and use separate sessions if isolation is unverified. Remember that output-kind nodes are display-only: never regenerate one to recover or "fetch" outputs.

For asset-set local recovery, do not follow the legacy regeneration guidance and do not claim single-node execution. Follow `asset-sets.md`: use a process-node target, then verify the returned `downstream_only`, `local_only`, base lineage, and input checkpoint/artifact evidence.

## Delivery

Return:

- template and persisted session ID
- canvas URL and validation result
- task, run, and attempt IDs when present
- run outcome, trace, provider tokens, and provider cost
- every `artifact_url` returned by `get_flow_outputs` (backend URL, fetchable with this server's auth), plus `open_in_browser` app URLs when a human will view them
- gallery URL from `open_flow_gallery`

Do not dump a full `flowSpec` unless the user requests it. Do not claim an output, local stage, zero cost, or gallery asset without persisted evidence. Pass the exact terminal `runId` to trace and output tools; do not rely on `session.last_run_id`, which can lag the durable runtime record.

## Common failures

- On hosted authentication failure, reconnect through the client OAuth controls; do not call the local login tools. On local stdio authentication failure, run `login_brandbrain`; never retry with guessed credentials. Auth session files live at `~/.brandbrain/flow-mcp-session-*.json`; access tokens are short-lived and refresh tokens are single-use (the server refreshes itself). If a session file is stranded — for example its refresh token was consumed without the new one being written back — recover with `login_brandbrain` (browser OAuth) and verify with `whoami_brandbrain`.
- On revision/hash conflict, fetch the session again and surface the conflict; never guess a revision or hash.
- On validation failure, inspect the stored flow, make the smallest authorised repair, and validate again.
- A bare `"Invalid request."` is the backend's sanitized rejection and carries no detail by design. Most common causes on asset-set plans: manifest items missing distinct `grid_index` values (omitted values default to 0 and collide), a partial manifest shape, or a caller-supplied `content_hash`/`approval` in an update (omit both; the server recomputes). Against a locally run backend, `BRANDBRAIN_DEBUG_SERVICE_ERRORS=true` includes the underlying error in the response.
- On a provider/runtime failure, inspect the persisted run and attempt before proposing a separately confirmed retry.
- When the server cannot reach the backend, confirm it is pointing at the right endpoints: production is `BRANDBRAIN_API_URL=https://api.brandbrain.dev` with `BRANDBRAIN_APP_URL=https://brandbrain.dev`, set in the MCP client's server environment.

## Editing graph details and individual assets

`update_flow_node` accepts `fields` for the node's kind payload. Nested objects
merge; arrays replace; `null` clears a field. For example,
`{"sessionId":"…","nodeId":"generate","fields":{"target":{"sizeHint":"1024x1024","aspectRatio":"1:1"}}}`
changes dimensions while retaining other generation settings. Use returned flow
specs and actual protobuf field names; unknown fields fail backend validation.
The same payload is available in `add_flow_node` and batch edits. Process nodes
support processor-specific config; switching processor clears the old config.
Use manifest lifecycle tools to edit, validate and approve asset-set items;
`fields` cannot bypass manifest approval.

On the staged backend, connect one image output into a subsequent generate's
reference input, then execute that child as its own stage. Multiple explicit
reference nodes can also condition a generator. Asset-set edges require explicit
`sourcePortType` and `targetPortType` from the graph's port schema. Validate after
graph edits. Reference conditioning creates a new image; `compose_flow_images`
is the separate local operation for joining 1–16 layers and saving an output.
There is no dedicated compose graph node. Inpaint/outpaint use the first resolved
reference as their source; extra references do not receive independent masks.
Import a compositor output as an explicit reference for a later generation.

In the updated image library, **Create variation** pins an existing output's
session, run, node, artifact and original URL, then sends source context before
the user's message. It does not mutate or run the graph and grants no spending
approval. Preserve that exact source when authoring the continuation; do not
replace it with a thumbnail or an arbitrary latest image. New-image mode clears
the pinned context. If the host cannot attach context, do not claim it did.

The updated MCP normalization accepts saved-original artifact URLs from the
configured backend or app origin, maps them to the authenticated backend route,
and rejects foreign origins, preview/query URLs and unrelated routes. This
recognition does not expand backend access or let a thumbnail stand in for an
original. Ordinary public URL/data-URL reference support remains a separate
backend capability; follow its validation rather than rewriting a foreign URL
as a BrandBrain saved artifact.

For asset sets, `regenerate_asset_flow_node` / `start_regenerate_asset_flow_node`
accept `itemId` for a fresh provider image. Choose a completed processor node
owning that item's artifact as `targetNodeId` (for example remove-background).
Omit `itemId` to reuse stored images and rerun local processing of the entire
set; item-scoped local reprocessing is not supported. A new provider image for
one item requires `forceFreshProvider:true`,
`mode:"live"`, explicit user approval and a configured spend ceiling. Reuse
`idempotencyKey` for dispatch retries. The backend binds approval, source assets,
pricing and revision. Omit `itemId` only for local processing of the whole set.
For manifest-less graphs, use the deployed-backend distinction above; these
asset-set recovery and item-regeneration rules do not change.

Hosted connections omit local login/logout/whoami and filesystem upload tools.
Use a persisted asset URL or the canvas upload UI for hosted references.
