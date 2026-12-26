# BrandBrain Image & Video Prompting Guide (GPT Image 2.6)

Back to [SKILL.md](../SKILL.md). You can also fetch any section directly from the MCP server at runtime via `get_image_prompting_guide {"topic":"all" | "models" | "complexity" | "quality" | "masking" | "markup" | "svg" | "gif" | "video"}` or MCP resource `brandbrain://guides/image-prompting`.

## 1. Sunburst vs. Flare (`openai/gpt-image-2.6-*`)

| Model | Strengths | Best used for |
|---|---|---|
| **`openai/gpt-image-2.6-flare`** | Fast turnaround, rapid iteration | Early layout drafts (`quality: "low"` or `"medium"`), quick social visuals, animated GIF loops |
| **`openai/gpt-image-2.6-sunburst`** | Highest structural fidelity, dense text, strict multi-turn consistency | Final hero visuals, typography-heavy posters/UI, native SVGs, precision mask and markup edits |

Always pass a `provider/model_id` prefix:
- `openai/gpt-image-2.6-sunburst` / `openai/gpt-image-2.6-flare` call OpenAI directly (full feature set: masking, markup edits, native SVG, animated GIF with `frame_count`/`frame_duration_ms`, `complexity`, `background: "transparent"`, and quality tiers `low`–`max`).
- `openrouter/openai/gpt-image-2.6-sunburst` / `openrouter/openai/gpt-image-2.6-flare` route through OpenRouter (raster + animated GIF, payable via BrandBrain's server key or an OpenRouter key).

## 2. Tuning `complexity` vs. `quality`

`complexity` and `quality` are independent knobs on GPT Image 2.6:

- **`complexity`** (`"low"`, `"medium"`, `"high"` — default `"high"`): controls how much composition and layout planning the model performs before rendering.
  - Use **`low`** for focused, localized edits (swapping a background, changing one sign/label) or whenever elements drift unexpectedly during iteration.
  - Use **`medium`** for clean single-subject product shots, brand marks, and icons.
  - Use **`high`** for dense text, posters, infographics, diagrams, and multi-object scenes.
- **`quality`** (`"low"`, `"medium"`/`"standard"`, `"high"`, `"xhigh"`, `"max"` — default `"high"`): controls rendering granularity, surface texture, and fine legibility.
  - Draft with Flare + `quality: "low"` (~$0.025) or `"medium"` (~$0.043).
  - Lock final assets with Sunburst + `quality: "high"` (~$0.053), `"xhigh"` (~$0.094), or `"max"` (~$0.211).
- **Iteration tip:** Change one knob at a time (keep `quality` fixed while tuning `complexity`, or vice versa) so you can see what improved the result.

## 3. Markup-Guided Edits (`markup_image`)

Use `markup_image` when you want intuitive, localized edits guided by drawn circles, arrows, or sketches without hard cutout seams:

1. Pass the original image as `reference_images[0]`.
2. Pass a **transparent PNG overlay** containing visible drawn guides (circles, arrows, boxes, rough sketches) as `markup_image` (BrandBrain aligns its dimensions to the source image automatically).
3. In your prompt, explicitly state **both** what to change inside the marked area and what must remain identical:
   > *"Inside the red circle, replace the striped mug with a matte cobalt ceramic cup; keep the oak desk, steam, and morning side light completely identical."*
4. Start with `complexity: "low"` on `openai/gpt-image-2.6-sunburst` for isolated swaps so untouched areas stay locked. The annotation strokes are stripped from the final image.
5. Omit `project_id` (edit projects open in Canvas/Workflow). Never combine `markup_image` with `mask_image` or `mask_regions`, and do not use `output_format: "gif"` or `"svg"`.

## 4. Pixel-Locked Masking (`mask_regions` & `mask_image`)

Use hard binary masks when pixels outside the edit area must be preserved **byte-for-byte** (BrandBrain restores all protected pixels verbatim after OpenAI returns):

- **`mask_regions`**: 1–32 normalized `[0, 1]` rectangles `[{"x": 0.25, "y": 0.25, "width": 0.5, "height": 0.5}]` over `reference_images[0]`.
- **`mask_image`**: Custom mask PNG (`image_id` or local path on stdio) where transparent pixels (`alpha = 0`) are editable and opaque pixels (`alpha = 255`) are locked.
- **Prompting tip:** Leave a small margin around the target object inside the mask so contact shadows and reflections blend cleanly, and describe the existing lighting and surface materials so the replacement matches seamlessly.
- Omit `project_id`. Mutually exclusive with `markup_image`; not supported with `gif` or `svg`.

## 5. Native Vector SVGs (`output_format: "svg"`)

Generate directly scalable `<svg>` XML on `openai/gpt-image-2.6-sunburst` (or `flare`):

- **Prompting style:** Describe crisp geometric shapes, flat vector paths, clean symmetry, solid fills, and a tight hex color palette (`#F59E0B`, `#111827`). Explicitly request *"flat vector shapes, clean curves, no gradients or photographic textures"*.
- **Avoid:** Photographic terms (*"photorealistic"*, *"bokeh"*, *"film grain"*, *"3D render"*), which produce noisy micro-paths.
- **Settings:** Pair with `background: "transparent"` for embeddable icons/logos, `complexity: "medium"` or `"high"`, and `count: 1`.
- **Constraints:** Text-to-image only (no `reference_images`, `mask_*`, or `markup_image`). BrandBrain validates well-formed static XML and blocks `<script>`, event handlers, XML directives, and external URLs.

## 6. Animated GIFs (`output_format: "gif"`)

Generate short, seamless looping animations directly on GPT Image 2.6:

- **Prompting style:** Keep every GIF focused on **one small, subtle, continuous loop** — e.g., slow 360° icon rotation, gentle breathing glow, gleaming light sweep, rising steam, or soft ripple — with a **fixed camera** and **stable background**.
- **Explicit loop cues:** Include phrasing like *"seamless loop, first and last frame connect smoothly, locked framing, consistent silhouette"*.
- **Frame controls:**
  - `frame_count` (`2`–`16`, default `9`): `6`–`9` frames work well for crisp icons/stickers; `12`–`16` frames give smoother motion.
  - `frame_duration_ms` (`20`–`2000`, default `200` ms): `120`–`200` ms for calm ambient loops; `80`–`110` ms for snappy UI micro-animations.
- **Transparent loops:** Pass `background: "transparent"` for looping badges/stickers.
- **Constraints:** Not compatible with `mask_regions`, `mask_image`, or `markup_image`. BrandBrain scales direct OpenAI GIF dimensions automatically to fit OpenAI's sprite-sheet pixel budget and preserves all frames in `?preview=` and `.gif` downloads.

## 7. Video Generation (`generate_video`)

1. Inspect live models, resolutions (`360p`–`4K`), durations, audio support, prices, and `paid_by` with `list_video_models`.
2. Structure prompts like a director: **subject & setting → concrete motion over time → camera move** (*"slow push-in"*, *"locked tripod"*, *"smooth orbital pan"*) **→ lighting & audio cue**.
3. For strong visual continuity, generate a hero still with `generate_image` first and pass its `image_id` as `first_frame` to `generate_video`.
4. Both direct Gemini (`gemini/gemini-omni-1.2-flash`, 3–15 s, `360p`/`720p`/`1080p`/`4K`, native synchronized audio via the Gemini Interactions API) and OpenRouter video models run on BrandBrain's shared usage allowance (`pay_with: "auto"` or `"server"`) or personal/workspace keys (`"personal"`, `"workspace"`, `"own"`, or a `key_id`).
