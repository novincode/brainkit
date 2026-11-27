# Production score and review

The score is a handoff between a director and the person or tool building the piece. Use the project frame rate and space. Keep source objects, audio clips, edit points and renderer coordinates distinct. Read the current renderer documentation before choosing commands, effect names, or capabilities.

## Score template

Project fields: viewer, moment of understanding, output resolution and fps, duration in frames, spoken/visible copy, required assets, selected maker and look, output profile, known unknowns.

| Frames | Story change | Eye target and material | Picture motion and hold | Type and color change | Sound event and alignment | Verify |
|---|---|---|---|---|---|---|
| 0–35 at 30 fps | One sheet is about to bear weight | Fold line near center, desk and sheet separate | Hold desk. Weight enters, makes contact at f31 | Ink on paper; accent remains reserved | Soft desk contact, transient at f31 | Check silhouette at delivery size |
| 36–72 | A crease turns weak paper into a support | Same line becomes the hinge | Pause before flex; close overlapping fold into place | Mark tension along only that crease | Fibrous flex starts when crease changes | Check overlap and sound offset in playback |
| 73–119 | The paper carries its load | Clear contact and steady grounded shape | Settle then hold the consequence | Introduce one contrasting signal at stability | Quiet, residual room tone | Check cut and final readability |

Track approved look: color roles and lighting, type families and glyph tests, spacing anchors, material coordinate system, repeatable movement, focal rule, and two choices the piece leaves quiet. Keep two distinct story treatments for open exploration when useful. For reuse, attach a reference URL, what was actually inspected, transferable mechanism and an experiment on different subject matter.

## Implementation handoff

- With AtomCut, Blender, Remotion or another target, ask the current tool for its schema and ability to preview/edit. Treat defaults, API names and render capabilities as renderer-specific. Use the original source project and assets when editing requires them.
- Use named scenes or components, authored poses, easing controls for important turns, and separate audio stems. Group by what the editor will change together. Track effect and asset origin. For nondeterministic assets or procedural motion, preserve seed/settings where available.
- Lock image hierarchy before effects. Render the hardest handoff, the peak sound moment, and the loop seam early. Fix the cause at the earliest responsible layer or cue. Use a full export to confirm the effect survived the renderer.

## Review passes

1. **One full watch.** Identify where your eye was lost or the payoff became ambiguous. Watch without sound once, and listen without picture once when the result depends on both.
2. **Boundary sweep.** Scrub the frames either side of contacts, cuts, first word appearance, masking changes and the loop seam. Try two consecutive cycles at normal speed.
3. **Type and color.** Read all words at delivery size and on their busiest frames. Check glyphs, alignment, local contrast, opacity, real UI overlays, and title hold.
4. **Material and integrity.** Inspect grain and edges at 100%, image alpha on two grounds, tonal clipping and export compression. Check that animation remains editable.
5. **Audio.** Check the exact cue and tail both alone and in context, including the dialogue collision and quiet moment. Listen for unpleasant narrow clicks, arbitrary pitch succession, and repeated cuts. Measure loudness and peak where appropriate.

For feedback, save a timestamp or frame pair, observed symptom, hypothesized cause, repair, and playback result. An unplayed render is an unverified render. Keep subjective preferences and tool failures in their appropriate records. When testing a new skill, compare the same model with and without it before using two models to compare end-to-end results.
