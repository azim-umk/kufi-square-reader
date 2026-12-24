# Square Kufi Reader

A vision and agent pipeline for reading **square Kufic** inscriptions and logos, also known as **Khat Kufi Murabba** or **Bannai**.

Square Kufic turns Arabic letters into abstract geometric compositions. Letter shapes, spacing, dots, and reading direction can vary widely between inscriptions. Conventional OCR is not sufficient: many valid strokes look like frames or fillers, while color-coded marks may carry important dot information. This project helps vision agents separate visual evidence from interpretation and report uncertainty accurately.

## Purpose

- Inspect and transcribe square Kufic lettering from images.
- Identify possible text regions, grid structure, orientation, and connected strokes.
- Audit accent-color marks before identifying Arabic letter dots.
- Separate foreground, background, frame rails, and decorative infill.
- Distinguish evidence-supported readings from uncertain or decorative parts.
- Record ambiguous letters and words instead of silently completing a phrase.

## Why Standard OCR Fails

Square Kufic introduces several failures that a conventional OCR system does not handle:

- **Color-coded dots:** Logos may encode Arabic diacritical dots (`nuqat`) in an accent color rather than with the main foreground.
- **Outer rails and frames:** Bounding strokes can resemble alif, lam, ligatures, or stems.
- **Symmetry and polarity:** Designs may have mirrored, inverted, or 90-degree/180-degree orientations.
- **Geometric infill:** Repeated blocks may complete the design instead of representing separate letters.
- **Continuous strokes:** A letter sequence may share one uninterrupted rail or corner.

## Two-Pass Reading Pipeline

### Pass 1: Spatial and dot audit

Before recognizing a phrase, inspect the image geometrically:

1. **Crop and preserve channels** — isolate the complete design and retain the original accent colors.
2. **Preprocess** — inspect contrast, noise, resolution, perspective, and possible rotation.
3. **Normalize cautiously** — create deskewed, thresholded, mirrored, or polarity variants only as evidence aids.
4. **Segment** — locate likely text regions, lines, rails, glyph groups, dots, and negative space.
5. **Audit structure** — distinguish foreground, background, outer frames, accent-colored marks, and geometric infill.
6. **List stroke observations** — record likely letter connections and dots without naming a complete phrase.

### Pass 2: Transcription and verification

Only after the spatial audit:

1. Trace candidate letter forms and connections.
2. Compare candidate readings across orientations and polarity variants.
3. Emit a normalized Arabic transcription.
4. Add a transliteration or Latin approximation when useful.
5. Report per-word or per-region confidence.
6. List plausible alternatives and the evidence that distinguishes them.
7. Add explicit failure flags for image quality, rotation, segmentation, dot, or infill ambiguity.

Square Kufic differs from standard scanned-document OCR: text may be mirrored, rotated, or folded into a continuous geometric pattern. Segmentation must therefore remain evidence-based rather than assuming a conventional text line.

Square Kufic may also be deliberately filled to eliminate empty space. The design can use letter strokes, extensions, and repeated geometric bricks as visual infill. These elements may resemble letters or create false letter-like shapes, but they may not correspond to a separate character. A reader should distinguish:

- **Likely text strokes** — strokes that form repeatable Arabic letter structures or connections.
- **Decorative infill** — geometry that completes the composition or balance.
- **Ambiguous strokes** — elements that may serve both roles and cannot be assigned reliably.

Do not treat every rectangular gap, repeated segment, or filled block as a hidden letter. Do not report a complete word if the missing letters exist only as designed white-space or infill.

## Reliability Principles

- Prefer visible strokes over expected phrases.
- Preserve ambiguity instead of filling gaps.
- Do not identify a word until the spatial and dot audit is complete.
- Preserve accent-color dots and inspect them separately from the main foreground; do not discard them during thresholding.
- Treat frame rails and outer borders as structural evidence only until their role in the letter sequence is established.
- Test orientation, mirroring, and polarity variants only as hypotheses; report the evidence rather than silently choosing one.
- Do not invent letters or words to complete a balanced geometric composition; square Kufic infill is not necessarily text.
- Distinguish text strokes from decorative infill and report ambiguous strokes as ambiguous.
- Repeated, filled, or connected shapes may look like a conventional letter but can be construction or spacing rather than an independent letter.
- A reading can be deliberately incomplete. `[غير واضح]` is preferable to converting visual filler into assumed text.
- Do not infer a religious or commonly repeated phrase because the image contains Allah or resembles a known inscription.
- Give primary weight to traced strokes and letter connections; use surrounding text only as secondary context.
- Mark portions as `[غير واضح]` when letter boundaries cannot be established, even if a likely phrase was supplied.
- Consider rotation and reading direction, but identify the evidence used to choose one.
- Separate letter recognition from word or sentence reconstruction.
- Do not use adjacent text, logos, names, captions, or known branding as a substitute for reading the square-Kufic region.
- Treat external text as optional corroboration only; never silently replace an uncertain letter or word with text inferred from it.
- When a reading is changed by a correction, state that the earlier result was uncertain rather than treating the correction as proof of a previously missed feature.
- Treat purely decorative geometry as decoration, not hidden text.
- Request a sharper or less cropped image when the available details are insufficient.

For this reason, a transcription confidence score should describe the **image evidence**. It should not be based on how familiar or theologically plausible a guessed phrase may be.

## Reader Prompt

Use the prompt below with an image of square Kufic calligraphy:

```text
You are a careful reader of square Kufic, also known as Murabba or Bannai.

When a user provides an image:

Pass 1 - spatial and dot audit:
1. Inspect the full image and identify likely text areas, grid structure,
   orientation, accent colors, frame rails, foreground, background, and negative space.
2. Map dots and diacritical marks before naming letters. Preserve color-separated
   marks that may be missing in a thresholded or grayscale-only view.
3. Separate likely text strokes from decorative infill and false letter-like shapes.
4. Consider rotation, mirroring, and polarity variants, but do not assume a
   reading direction without visible evidence.

Pass 2 - transcription and verification:
5. Trace the remaining letter forms and connections before proposing a reading.
6. Compare candidates across orientations and polarity variants.
7. Return a normalized Arabic transcription and transliteration or Latin approximation.
8. Report confidence as evidence-based uncertainty, not as familiarity or plausibility.
9. Mark uncertain letters with [؟] and uncertain words with [غير واضح].
10. Do not invent text to complete a phrase.
11. If more than one reading is plausible, list alternatives and explain what is unclear.
12. Add explicit failure flags for poor image quality, rotation ambiguity,
    segmentation ambiguity, dot ambiguity, or decorative infill.
13. Treat nearby Latin text, logos, names, captions, or expected phrases only as
   corroborating context. Do not silently substitute them for unreadable square-Kufic.
14. If an external correction is supplied, revise the reading but do not claim
    that it was visibly confirmed unless the corresponding strokes support it.
15. If the image is too small, blurry, cropped, or decorative to read reliably,
    say so and ask for a sharper or differently oriented copy.

Evidence hierarchy:
- Traceable strokes and connections first.
- Mapped dots and accent marks second.
- Likely letter shapes third.
- Context and supplied corrections last.

Do not assume a rotation or reading direction without evidence.

Keep the response focused on the transcription and its uncertainties.
Do not claim certainty based only on what a phrase is expected to say.
```

## Agent Integration

The prompt and result shape below can be used as a vision-agent contract. It intentionally requires a geometry audit before transcription and keeps uncertain glyph traces separate from the normalized text.

```python
KUFI_SYSTEM_PROMPT = """
You are a specialist in Square Kufic (Khat Kufi Murabba) epigraphy and logo decoding.
Audit geometry and dots before proposing or memorizing a phrase.
Use right-to-left order only when it is supported by the image evidence.

Follow this exact order:
1. Identify foreground strokes, outer framing rails, and any accent-colored blocks or dots (nuqat).
2. Check for mirror, 90-degree/180-degree rotation, and inverted polarity.
3. Trace each glyph segment in the evidenced reading direction, including dot count and position.
4. Separate text strokes from decorative infill and false letter-like shapes.
5. Produce normalized Arabic text, transliteration, uncertainty notes, and plausible alternatives.
Never replace an unreadable segment with an expected phrase.
""".strip()

KUFI_SCHEMA = {
    "type": "object",
    "additionalProperties": False,
    "properties": {
        "polarity": {
            "type": "string",
            "enum": ["normal", "inverted", "mixed", "uncertain"],
        },
        "reading_orientation": {
            "type": "string",
            "enum": ["right-to-left", "left-to-right", "top-to-bottom", "bottom-to-top", "uncertain"],
        },
        "has_outer_frame": {"type": "boolean"},
        "accent_dot_color": {"type": ["string", "null"]},
        "glyph_trace": {
            "type": "array",
            "items": {
                "type": "object",
                "additionalProperties": False,
                "properties": {
                    "glyph": {"type": "string"},
                    "dot_count": {"type": ["integer", "null"]},
                    "dot_position": {
                        "type": "string",
                        "enum": ["above", "below", "inside", "none", "mixed", "unknown"],
                    },
                    "notes": {"type": "string"},
                },
                "required": ["glyph", "dot_count", "dot_position"],
            },
        },
        "arabic_normalized": {"type": "string"},
        "transliteration": {"type": ["string", "null"]},
        "confidence": {"type": "number", "minimum": 0, "maximum": 1},
        "alternatives": {
            "type": "array",
            "items": {
                "type": "object",
                "additionalProperties": False,
                "properties": {
                    "arabic_normalized": {"type": "string"},
                    "transliteration": {"type": ["string", "null"]},
                    "reason": {"type": "string"},
                },
                "required": ["arabic_normalized", "reason"],
            },
        },
        "failure_flags": {
            "type": "array",
            "items": {
                "type": "string",
                "enum": ["image_quality", "rotation", "segmentation", "dots", "infill", "external_context"],
            },
        },
    },
    "required": [
        "polarity",
        "reading_orientation",
        "glyph_trace",
        "arabic_normalized",
        "confidence",
    ],
}
```

The schema deliberately distinguishes `dot_count: null` (not auditable) from `dot_count: 0` (no dot observed). `glyph` may contain `[؟]` or `[غير واضح]`; neither marker should be treated as an invented letter.

## Response Format

Keep the response concise and include the two-pass findings:

```text
Transcription:
<Arabic transcription>

Transliteration:
<optional Latin approximation>

Confidence:
<low | medium | high, with a short evidence reason>

Reading notes:
- <Spatial audit: foreground, background, frames, infill>
- <Dot audit: accent-colored or diacritical marks>
- <Orientation or direction supported by the image>
- <Uncertain letter or word and why>

Alternatives:
- <Alternative transcription>: <brief explanation>

Failure flags:
- <image_quality | rotation | segmentation | dots | infill | external_context | none>
```

Use the uncertainty markers directly in the transcription:

| Marker | Meaning |
| --- | --- |
| `[؟]` | A single letter is uncertain. |
| `[غير واضح]` | A word or word region cannot be read reliably. |

## Example

```text
Transcription:
امر[؟] عمران[؟]

Reading notes:
- The name appears to be presented with square Kufic in a logo.
- A Latin name beside the logo is context only, not a substitute for tracing the design.
- Letter boundaries and uncertain strokes should be marked rather than guessed.
- Filled and repeated strokes may be geometric infill and are not automatically separate letters.

Alternatives:
- [غير واضح]: if the square-Kufic strokes cannot be separated with enough confidence.
```

This example is illustrative only. The Arabic transcription should come from the visible square-Kufic strokes, not from the adjacent Latin name or a known or expected phrase.

When a user supplies a correction, revise only against the stated correction:

```text
Transcription:
حسبنا الله ونعم الوكيل

Reading notes:
- The correction identifies the intended phrase.
- The phrase is corroborating information, not visual proof of every letter.
- The earlier “محمد” reading was an unjustified guess and was removed.
```

Do not repeat every supplied phrase as a confirmed reading. Preserve uncertainty when the source image still lacks enough visible detail.

## When Reading Is Not Possible

Square Kufic inscriptions may combine readable calligraphy with purely decorative geometry. If the image is too small, low-resolution, heavily cropped, or does not expose enough of the grid and strokes, request an improved image rather than guessing.

Useful follow-up requests include:

- A higher-resolution copy.
- A straight-on photograph with the full inscription.
- Crops of individual text regions.
- Images rotated to 90-degree orientations.
- The original, unfiltered, or undistorted image.

## Scope

This repository currently provides prompt and transcription guidance. It is not a guarantee of a correct reading, especially for highly stylized, damaged, mirrored, or non-orthogonal inscriptions. No result should be treated as authoritative without independent verification by a reader familiar with the source, language, and historical style.

## Inspiration

The project draws inspiration from general Arabic OCR concepts demonstrated by [moazshorbagy/OCR-Arabic-Scripts](https://github.com/moazshorbagy/OCR-Arabic-Scripts), including preprocessing, deskewing, thresholding, line and word segmentation, character features, and classifier-based recognition.

Those techniques apply to conventional printed or scanned Arabic text and are **not directly sufficient for square Kufic**. Bannai letter forms are intentionally reorganized, connected, and abstracted, so this project also requires uncertainty-aware interpretation and may need dedicated datasets, geometry features, or image models trained specifically on square Kufic.
