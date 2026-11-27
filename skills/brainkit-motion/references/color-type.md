# Color, typography, and layout

## Build the palette in context

Start from a visual job and a material. At delivery size, what must read immediately? Which area should recede? Is the paper lit by a cold window or a warm lamp? Draw a quick value study with the important shape in its actual surroundings. Inspect the silhouette, local edge contrast, and competing highlights. Grayscale catches luminance problems. Hue and chroma can still carry structure in a deliberately isoluminant look backed by position, shape, or pattern.

Assign roles to specific objects and states: ground, primary ink, support, active signal, reserved payoff. Use an area study or swatches on the actual ground. Compare the same swatch on a warm, cool, and mixed ground to see how adjacency shifts the read. A focal accent might occupy a single small edge or a full frame at a story turn. Make the distribution a choice. Keep enough usable space between the support colors to prevent gray mush once layers mix or lighting falls off.

For a hue ramp in digital graphics, use a perceptual coordinate system such as OKLCH to make intentional lightness and chroma changes. Reduce chroma when an output gamut cannot reproduce a color. Inspect the mapped result in the target display space, including intermediate gradient frames. Keep working space, display transform, and export tags explicit for composited footage or 3D. A hex value describes an sRGB encoding. Lighting, tone mapping, and neighboring colors determine how it appears.

Build a color strip of 3–7 frames. For each frame write what changes and why. Example: parchment and ink establish the workshop, muted blue marks bending under load, graphite closes around failure, warm rust marks the repaired joint once it actually carries weight. Try a same-value alternative where saturation carries the turn. Pick after comparing both at phone size and in context.

Example sRGB start: warm ground #F3E7CF, ink #24211B, support #645D52, cool signal #235E70 and warm signal #A6452D. Ink on ground is about 13.1:1, support about 5.3:1, cool about 5.9:1 and warm about 4.9:1. Verify final pixels on the changing background. WCAG 4.5:1 for standard text and 3:1 for large text are web criteria and can serve as practical screening levels for designed titles. Moving footage needs real viewing. Avoid essential distinctions that disappear without color.

## Give type an actual job

Pick display, reading, and label roles. Test the real words, numbers, punctuation and language before naming a family. Favor a face with useful weights, strong glyph differentiation, and clear counters at the actual scale. One flexible family can handle all three jobs. Add another face when it supplies a separate voice or a meaningful contrast in construction.

- Editorial or tactile: a characterful reading serif such as **Newsreader** with a plain support face such as **Source Sans 3**. Check small serif strokes on video compression.
- Technical: **IBM Plex Sans** with **IBM Plex Mono** for a small calibration label or tabular data. Test figures, minus signs, and units before locking the face.
- Expressive display: **Bricolage Grotesque** or **Archivo Black** for one major word with a calm reading face. Try a lighter display weight when texture or oversize makes it optically heavy.
- Persian and English: test **Vazirmatn** or **Noto Sans Arabic** alongside the Latin face. Check shaping, bidirectional text, joiners, punctuation, line breaks, and the renderer's fallback. Animate shaped words or lines on joined scripts unless individual glyph treatment preserves joining.

Use a grid with deliberate outer margins, baselines, and unequal free space when it helps the eye. Center visible ink optically when metrics disagree with appearance. Compare descenders, overshoot, and accents. Preview on target UI and full bleed. Keep room for the longest supplied phrase.

Kinetic type can be a character, prop, mask, track, or spatial rule. Anchor the word or mass the eye needs. Move one semantic unit at a time. Land a reveal on an intelligible syllable or picture contact. Check actual reading time at speed. A quick smear works between readable states. Keep the letters editable and use a distinct display object for deformation if needed.
