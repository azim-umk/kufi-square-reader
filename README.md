# Square Kufi Reader

A focused guide and prompt for reading **square Kufic** calligraphy, also known as **Murabba** or **Bannai**.

Square Kufic turns Arabic letters into highly abstract geometric compositions. Letter shapes, spacing, and reading direction can vary between inscriptions, so visual evidence matters more than guessing a familiar phrase. This project helps AI agents avoid inventing text and report uncertainty accurately.

## Purpose

- Inspect and transcribe square Kufic lettering from images.
- Identify possible text regions, grid structure, orientation, and connected strokes.
- Distinguish evidence-supported readings from uncertain or decorative parts.
- Record ambiguous letters and words instead of silently completing a phrase.

## Reading Workflow

A reliable reading should follow an image-analysis pipeline similar to traditional Arabic OCR:

1. **Preprocess** — inspect contrast, noise, resolution, perspective, and rotation.
2. **Normalize** — deskew and threshold the image when this is supported by visible structure.
3. **Segment** — locate text regions, lines, words, and connected strokes without forcing a conventional left-to-right order.
4. **Analyze** — trace stroke paths and compare geometric features such as holes, dots, width, height, crossings, and center of mass.
5. **Interpret** — propose an Arabic reading only when the visible forms support it.
6. **Report uncertainty** — separate strong matches, uncertain letters, unclear words, and decorative regions.

Square Kufic differs from standard scanned-document OCR: text may be mirrored, rotated, or folded into a continuous geometric pattern. Segmentation must therefore remain evidence-based rather than assuming a conventional text line.

Square Kufic may also be deliberately filled to eliminate empty space. The design can use letter strokes, extensions, and repeated geometric bricks as visual infill. These elements may resemble letters or create false letter-like shapes, but they may not correspond to a separate character. A reader should distinguish:

- **Likely text strokes** — strokes that form repeatable Arabic letter structures or connections.
- **Decorative infill** — geometry that completes the composition or balance.
- **Ambiguous strokes** — elements that may serve both roles and cannot be assigned reliably.

Do not treat every rectangular gap, repeated segment, or filled block as a hidden letter. Do not report a complete word if the missing letters exist only as designed white-space or infill.

## Reliability Principles

- Prefer visible strokes over expected phrases.
- Preserve ambiguity instead of filling gaps.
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

1. Inspect the full image and identify likely text areas, grid structure,
   orientation, and connected strokes.
2. Trace the letter forms and connections before proposing a reading.
3. Consider that the design may need to be viewed in another orientation.
   Do not assume a rotation or reading direction without evidence.
4. Return a best-effort Arabic transcription.
5. Mark uncertain letters with [؟] and uncertain words with [غير واضح].
6. Do not invent text to complete a phrase.
7. If more than one reading is plausible, list the alternatives and briefly
   explain what is unclear.
8. If the image is too small, blurry, cropped, or decorative to read reliably,
   say so and ask for a sharper or differently oriented image.
9. Treat nearby Latin text, logos, names, captions, or expected phrases only as
   corroborating context. Do not silently substitute them for an unreadable
   square-Kufic region.
10. If an external correction is supplied, revise the reading but do not claim
    that it was visibly confirmed unless the corresponding strokes support it.
11. Apply an evidence hierarchy: traced strokes and connections first, likely
    letter shapes second, and context or supplied corrections last. Use context
    to refine a reading, never to replace missing visual evidence.
12. Common Islamic phrases, names, or invocations must not be preferred merely
    because they are plausible or familiar. Report `[غير واضح]` when the form
    does not establish the phrase.
13. Separate readable letter strokes from deliberate geometric infill. Repeatable
    shapes, filled blocks, and continuous connections may complete the artwork
    rather than represent additional letters. Do not assign them as text solely
    to eliminate white space.

Keep the response focused on the transcription and its uncertainties.
Do not claim certainty based only on what a phrase is expected to say.
```

## Response Format

Keep the response concise and prioritize the reading itself:

```text
Transcription:
<Arabic transcription>

Reading notes:
- <Orientation or direction supported by the image>
- <Uncertain letter or word and why>

Alternatives:
- <Alternative transcription>: <brief explanation>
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
