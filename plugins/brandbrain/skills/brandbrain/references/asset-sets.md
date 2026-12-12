# Asset-Set Workflow

Back to [SKILL.md](../SKILL.md).

Follow this procedure for icon sets, vector sets, transparent asset packs, coordinated multi-image/contact-sheet generation, background removal, and SVG delivery.

## Contents

1. [Gather the delivery contract](#1-gather-the-delivery-contract)
2. [Discover the canonical flow](#2-discover-the-canonical-flow)
3. [Constrain formats](#3-constrain-formats)
4. [Author and approve the plan](#4-author-and-approve-the-plan)
5. [Validate and mock](#5-validate-and-mock)
6. [Confirm one paid generation](#6-confirm-one-paid-generation)
7. [Execute once and inspect](#7-execute-once-and-inspect)
8. [Continue through local processing](#8-continue-through-local-processing)
9. [Recover local processing safely](#9-recover-local-processing-safely)
10. [Select only the latest eligible source](#10-select-only-the-latest-eligible-source)
11. [Handle paid retry limits](#11-handle-paid-retry-limits)
12. [Gate PNG and SVG delivery](#12-gate-png-and-svg-delivery)
13. [Derive item and set outcomes](#13-derive-item-and-set-outcomes)
14. [Deliver persisted evidence](#14-deliver-persisted-evidence)
15. [Five-item maths payload](#five-item-maths-payload)

## 1. Gather the delivery contract

Before creating a session, obtain:

- item count and a unique semantic role for each item
- shared visual style and per-item subject
- delivery formats
- whether SVG is desired or strictly required

If it is unclear whether the user wants one image or a coordinated set, ask and wait. Do not infer.

## 2. Discover the canonical flow

Before any session mutation, inspect the MCP client's advertised tools and require `update_asset_set_plan`, `approve_asset_set_plan`, and `get_asset_set_plan_history`. If any lifecycle tool is absent, stop and report the capability gap; do not create or update a session.

Call `get_flow_processor_health` at this same pre-mutation boundary. Require `enabled=true`, `available=true`, `execution_class="local"`, `provider_token_cost=0`, non-empty `revisions.vtracer` and `revisions.resvg`, and `capabilities.split`, `capabilities.trim_normalize`, `capabilities.vectorize`, and `capabilities.local_review` all true. For transparent assets also require `capabilities.background_removal.deterministic_matte_or_alpha=true`. If `capabilities.background_removal.production_ready=false`, mock validation may continue, but record that live generation is blocked because the local-model fallback is unavailable. Stop before session creation when a required base or deterministic capability is absent.

Then call `list_asset_flow_templates`, find the canonical `icon-set` template, and pass that returned template ID to `create_asset_flow`. If it is absent, stop and report the missing capability. Never invent a template or session ID. Call `get_asset_flow`, locate the persisted asset-set plan node, and capture that node's exact ID, flow revision, and manifest revision.

## 3. Constrain formats

Set `requestedFormats` to exactly `['png']` or `['png', 'svg']`, in that order. Every item must include `png` in both `desired_formats` and `required_formats`. Include `svg` in `desired_formats` when requested. Include it in `required_formats` only when the user explicitly requires SVG and accepts review-gated delivery.

Reject JPEG, WebP, reversed/duplicate formats, unknown formats, zero items, or more than 64 items. The source contact sheet may use an internal raster format; it is not a deliverable-format exception.

## 4. Author and approve the plan

Use this lifecycle exactly:

```text
get_asset_flow
-> update_asset_set_plan
-> present the persisted draft revision/hash and complete item plan
-> wait for explicit user approval of that exact manifest
-> approve_asset_set_plan
-> get_asset_set_plan_history
```

Never change an asset-set plan through generic graph/plan-node edits. Send the current `expectedFlowRevision`, current `expectedManifestRevision`, all authoring fields, and the complete proposed manifest. Use the draft revision and hash returned by `update_asset_set_plan`; do not calculate, forge, or guess authority fields. On any conflict, fetch again and ask the user to approve the new exact draft. Do not full-validate an intentional draft; validate after approval.

When the user has already approved the exact draft manifest (revision + content hash), `approve_and_run_asset_set_plan` collapses approve → preflight → run into one atomic call: pass `sessionId`, `planNodeId`, both expected revisions, the exact `manifestContentHash` from the update response, and `mode`. Mock launches carry no authorization; live launches still require the spend-ceiling environment and the same paid-call confirmation boundary as any other live dispatch. The manifest-hash approval boundary is unchanged — this tool only removes round trips, never the human approval of the exact manifest. Poll the returned run with `get_asset_flow_run` to terminal. On an older backend a MOCK `approve_and_run_asset_set_plan` fails with a bare `invalid_request` (a since-fixed validator rejected mock's legitimate zero-spend preflight); fall back to `approve_asset_set_plan` followed by `start_asset_flow_run`.

The manifest must carry the full backend shape — partial manifests are rejected or silently drop fields:

- top level: `title`, `purpose`, `requested_formats`, `background_policy`, `consistency_rules`, `matte_color`
- `layout`: `columns`, `rows`, `gutter_x`, `order`, `outer_padding_x`, `outer_padding_y`
- `retry_policy`: `auto_retry_enabled`, `max_attempts_per_item`, `max_retry_items`
- `spend_policy`: `max_total_generation_usd`, `max_retry_generation_usd`
- `items[]`: each with `id`, `name`, `description`, `generation_prompt`, `filename_stem`, `grid_index` (0-based), `required`, `required_formats`, `desired_formats`, `semantic_role`

Two silent traps in that shape: `grid_index` MUST be present and distinct per item — an omitted value defaults to 0, colliding items reject the whole update as a bare `invalid_request` with no detail. And never send `content_hash` or `approval` inside an updated manifest — the server recomputes the hash and owns the approval record; supplying them is at best ignored and at worst rejected.

Every mutation bumps both the flow revision and the manifest revision, so always read the live revisions with `get_asset_flow` immediately before `update_asset_set_plan` and again before `approve_asset_set_plan`. ProtoJSON int64 fields (revisions included) may serialize as strings; coerce them to numbers before comparing or sending them back.

Immediately after approval, call `get_asset_set_plan_history`. Require `revisions` to contain a record whose `revision` and `content_hash` exactly match the approved response manifest, and require `approval_events` to contain an `event: "approved"` record whose `manifest_revision` and `manifest_hash` exactly match it. Stop before validation or execution if either record is absent or differs. History verification is mandatory, not an optional audit step.

Manifest approval authorises only the item plan. It does not authorise spending or a provider call.

## 5. Validate and mock

After approval, call `validate_asset_flow` and require `valid=true`. Run in `mock` mode and poll/stream to a terminal completed result. Inspect the stored run. Stop on:

- missing required processor or execution capability
- invalid structure
- more than one reachable provider/generate node
- any review node with `process.review.semantic_enabled=true`; the current asset-set flow cannot separately confirm and dispatch that paid review call. ProtoJSON omits false booleans, so an absent `semantic_enabled` means false; `provider_checkpoint_profile_id`, `semantic_model_id`, and `semantic_threshold` do not enable semantic review by themselves

Do not switch to live to work around a mock or validation failure.

Task submission is not terminal evidence. Poll `get_asset_flow_task` until `completed` or `failed`, then call `get_asset_flow_run` with the exact returned session and run IDs. Require the persisted status to agree before continuing.

Expect a production mock asset-set run (generate → split → background removal → trim/normalize → vectorize → review) to take roughly 2–3 minutes for a small set — well inside the mock task's ~9.5-minute poll budget. If you poll the run yourself instead of the task, budget accordingly rather than assuming seconds.

## 6. Confirm one paid generation

Immediately before live dispatch, show:

- provider and model when known
- one reachable source-generation action
- the complete set scope
- quality and size
- a new idempotency key
- estimated or bounded cost

Ask for explicit confirmation of that single call and wait. Reject a live graph with multiple reachable provider nodes. Neither manifest approval nor an earlier general instruction is paid-call confirmation.

For transparent delivery, re-read processor health at this boundary and require `capabilities.background_removal.production_ready=true`. Deterministic matte/alpha support alone is sufficient to exercise mock processing, but it cannot guarantee recovery from an ambiguous live sheet without the healthy local-model fallback. If readiness is false, stop without asking for paid confirmation.

## 7. Execute once and inspect

After confirmation, start exactly one atomic live run with the disclosed idempotency key. The provider generation and its downstream local stages belong to that same run; poll/stream it to terminal state. Then call `get_asset_flow_run` and inspect the persisted run and attempt before considering any recovery or retry. Pass that exact `runId` to trace and output tools; do not rely on `session.last_run_id`, which can lag the durable runtime record. Do not infer success from task submission, invent output IDs, or start regeneration after a successful live run.

A paid asset-set run preflights in two passes automatically: a bare-target preflight first learns the approved manifest hash, then the full-target preflight produces the run authorization. Never hand-craft `provider_authorization` — the server builds it from the backend's own pricing evidence, bounded by the user-configured `BRANDBRAIN_MAX_PROVIDER_SPEND_USD_MICROS` ceiling.

Long asset-set runs (~10 minutes) now poll up to 30 minutes by default, so a healthy run fits inside one task. If a run task ever reports failed/timeout, call `get_asset_flow_run` before declaring failure — the backend run may still have completed, and its outputs remain fetchable with `get_flow_outputs`.

## 8. Continue through local processing

Within that same successful live run, automatically continue from the confirmed source sheet through:

```text
split -> remove background -> trim/normalize -> vectorize -> local review -> output
```

These stages require no additional user confirmation only when the returned execution target, trace, usage, and ledger show zero provider tokens and zero provider cost. Vectorisation is optional for raster-only requests. Do not claim background removal, vectorisation, review, or zero cost without persisted evidence.

## 9. Recover local processing safely

Use regeneration only when persisted run evidence shows that local processing is incomplete or failed. Never regenerate as part of the normal successful live path, and never target an output-kind node: output nodes are non-executable display nodes, so targeting one resolves to its generate producer and RE-RUNS paid generation. To read outputs from a completed run, use `get_flow_outputs` — regeneration is never a fetch. Call `regenerate_asset_flow_node` or `start_regenerate_asset_flow_node` on a process node, then inspect the returned target before continuing. Require all of:

```text
downstream_only=true
local_only=true
base_run_id and base_attempt_id
input_checkpoint_ids and input_artifact_ids
```

The backend anchors asset-set recovery at `split` and reruns the set-scoped local pipeline. A named downstream node does not prove only that node ran. If any required target or lineage evidence is missing, do not claim safe zero-cost reuse and do not dispatch. Verify the new trace/ledger again after completion.

## 10. Select only the latest eligible source

Accept only the backend-selected latest completed eligible `raw_sheet` associated with the approved session and manifest. Preserve the prior sheet and child artifacts. Compare effective-output hashes, not artifact IDs, when determining whether content changed. Disclose the selected base run, base attempt, checkpoint/artifact lineage, and approved manifest hash.

If the user requests a non-latest source, stop: caller-selected historical raw sheets are unsupported. Never silently substitute another source.

## 11. Handle paid retry limits

Per-item paid-provider retry is unsupported. Offer either:

- deliver the usable item as `needs_review`, or
- ask for a fresh, separately confirmed full-sheet generation

Targeted regeneration is not a provider-isolation workaround because the legacy runner can execute the full reachable graph. Every new provider call requires a new immediate confirmation.

Keep automatic retry disabled, `max_retry_items` at zero, and retry spend at zero in proposed manifests. `max_attempts_per_item: 1` is the validator's required one-attempt baseline; it does not authorise a retry. A separately confirmed full-sheet generation is a new paid-call decision, never an automatic or per-item retry.

## 12. Gate PNG and SVG delivery

Require a transparent, safe, decodable PNG for every item. Publish SVG only after sanitizer, complexity, and raster-fidelity gates pass.

- Desired SVG rejected, valid PNG: raster-only success.
- Required SVG rejected, valid PNG: item `needs_review`; retain the PNG.
- Never discard a usable PNG because optional vectorisation failed.

## 13. Derive item and set outcomes

Treat low-confidence background removal with a safe PNG as `needs_review`. Treat missing, unsafe, or undecodable required PNG as `failed`. Preserve every usable output.

Derive the aggregate from all required items:

- `completed`: every required item has a usable required PNG and satisfies every other required format gate
- `partial`: at least one required usable PNG remains, but one or more required items/formats are `needs_review` or `failed`
- `failed`: no required usable PNG remains, or a global prerequisite prevents every usable required output
- `cancelled`: execution was explicitly cancelled
- `outcome_unknown`: persisted evidence cannot establish an outcome

If any required usable PNG remains, failed/review items make the aggregate `partial`, not `failed`. Do not collapse `needs_review` into success or discard usable outputs from a partial set.

## 14. Deliver persisted evidence

Return:

- session, task, run, and attempt IDs
- approved manifest revision/hash and requested count
- each item ID, status, QA result, and delivered formats
- PNG/SVG counts and aggregate status
- provider tokens and provider cost
- trace/ledger evidence that local stages used zero provider tokens/cost
- every individual `artifact_url` returned by `get_flow_outputs` (backend URL, fetchable with this server's auth; `open_in_browser` carries the app URL for humans)
- canvas and gallery URLs plus manifest/QA metadata

`get_flow_outputs` may inline at most 16 previews, but its metadata must retain every output URL. Open the gallery and one asset detail when browser control is available. Otherwise state that browser control was unavailable and only links could be returned.

## Five-item maths payload

Start from the complete manifest returned by `get_asset_flow`. Replace its authoring content with the payload below; do not invent the envelope revisions, session ID, plan ID, manifest ID, revision, hash, status, or approval. `update_asset_set_plan` persists a new draft and returns the authoritative revision/hash.

```json
{
  "sessionId": "<session.id from create_asset_flow>",
  "planNodeId": "<persisted asset-set plan node id from get_asset_flow>",
  "expectedFlowRevision": "<session.revision from get_asset_flow>",
  "expectedManifestRevision": "<plan.manifest.revision from get_asset_flow>",
  "label": "Cool mathematical vectors",
  "brief": "Create five coherent transparent mathematical icons featuring graphs and sinusoids.",
  "desiredPurpose": "product-ready transparent icon asset set",
  "requestedCount": 5,
  "requestedFormats": ["png", "svg"],
  "manifest": {
    "title": "Cool mathematical vectors",
    "purpose": "product-ready transparent icon asset set",
    "layout": {
      "rows": 1,
      "columns": 5,
      "outer_padding_x": 0.025,
      "outer_padding_y": 0.06,
      "gutter_x": 0.018,
      "gutter_y": 0,
      "cell_aspect_ratio": "1:1",
      "order": "row-major"
    },
    "background_policy": "solid_matte",
    "matte_color": "#FFFFFF",
    "consistency_rules": [
      "Use a coherent futuristic indigo, cyan, and electric-violet palette.",
      "Use clean geometric strokes with consistent optical weight and softly rounded terminals.",
      "Keep every symbol bold and legible at 24 pixels without labels or axes text."
    ],
    "requested_formats": ["png", "svg"],
    "retry_policy": {
      "auto_retry_enabled": false,
      "max_retry_items": 0,
      "max_attempts_per_item": 1
    },
    "spend_policy": {
      "max_total_generation_usd": 1,
      "max_retry_generation_usd": 0,
      "max_semantic_review_usd": 0,
      "max_semantic_review_tokens": "0"
    },
    "items": [
      {
        "id": "sine-wave",
        "name": "Sine wave",
        "filename_stem": "sine-wave",
        "semantic_role": "periodic-function",
        "description": "A smooth luminous sinusoid crossing a minimal Cartesian baseline.",
        "generation_prompt": "Draw one elegant sine wave with two balanced cycles, a tiny origin dot, and no text or tick labels.",
        "grid_index": 0,
        "desired_formats": ["png", "svg"],
        "required_formats": ["png"],
        "required": true
      },
      {
        "id": "parabola",
        "name": "Parabola",
        "filename_stem": "parabola",
        "semantic_role": "quadratic-function",
        "description": "A symmetric upward parabola with a highlighted vertex.",
        "generation_prompt": "Draw one clean upward-opening parabola with a subtle vertex node and no surrounding text.",
        "grid_index": 1,
        "desired_formats": ["png", "svg"],
        "required_formats": ["png"],
        "required": true
      },
      {
        "id": "coordinate-graph",
        "name": "Coordinate graph",
        "filename_stem": "coordinate-graph",
        "semantic_role": "coordinate-plot",
        "description": "A compact coordinate graph with one rising analytical curve.",
        "generation_prompt": "Draw orthogonal arrowed axes and one crisp rising curve; use no numbers, letters, ticks, or labels.",
        "grid_index": 2,
        "desired_formats": ["png", "svg"],
        "required_formats": ["png"],
        "required": true
      },
      {
        "id": "vector-arrow",
        "name": "Vector arrow",
        "filename_stem": "vector-arrow",
        "semantic_role": "directed-vector",
        "description": "A bold directional vector with a small origin node.",
        "generation_prompt": "Draw one dynamic diagonal vector arrow with a small origin node, consistent stroke weight, and no text.",
        "grid_index": 3,
        "desired_formats": ["png", "svg"],
        "required_formats": ["png"],
        "required": true
      },
      {
        "id": "integral-curve",
        "name": "Integral curve",
        "filename_stem": "integral-curve",
        "semantic_role": "calculus-trajectory",
        "description": "A graceful trajectory flowing through a compact direction field.",
        "generation_prompt": "Draw one luminous integral curve threading through four minimal direction arrows; no integral sign or text.",
        "grid_index": 4,
        "desired_formats": ["png", "svg"],
        "required_formats": ["png"],
        "required": true
      }
    ]
  }
}
```

Present the returned persisted draft, including its exact flow revision, manifest revision, content hash, five named roles, PNG-required/SVG-desired policy, layout, and spend policy. Stop there until the user explicitly approves that exact revision and hash.
