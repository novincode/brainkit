# Motion research · November 27, 2026

This is a source audit and a set of design hypotheses. Repository and product documentation establish what their authors provide. Only a controlled playback comparison can establish what improves a specific model's work in a specific editor.

## Claude now

Anthropic's November system-card listing names Fable 5.2 and Mythos 5.2. Its public model guide recommends Opus 5.5 as a general starting point and Fable 5.2 for demanding long-horizon work. Use the actual model available in your client and record its ID and effort. The release list does not rank colors, type or motion taste. [Anthropic system cards](https://www.anthropic.com/system-cards), [Claude models overview](https://platform.claude.com/docs/en/models/overview).

Claude Motion is a separate hosted workflow. Its October 8 launch guide describes code-generated artifacts that animate text, charts, shapes and images. Claude Code operating AtomCut uses that editor's own layers, timing and rendering. A visual model or skill can propose an animated move. Inspecting the editor export establishes whether it was achieved. [Claude Motion guide](https://support.claude.com/en/articles/17454997-get-started-with-claude-motion).

Anthropic's frontend prompting guide reports that explicit treatment of type, color, motion and backgrounds can improve web designs. Its canvas skill treats a visual premise as a set of choices about form and space. Transfer hypothesis: ask the agent to make those decisions against three specific film frames, then critique the render. Test the transfer in a video instead of assuming a website result generalizes. [Claude Cookbook frontend aesthetics](https://platform.claude.com/cookbook/coding-prompting-for-frontend-aesthetics), [Anthropic canvas-design](https://github.com/anthropics/skills/blob/main/skills/canvas-design/SKILL.md), [Claude Code steering and skills](https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more).

## How existing repositories influenced the skill

| Source and observed scope | Transfer into BrainKit | Check |
|---|---|---|
| [Creator Skills](https://github.com/novincode/creator-skills), local c98c333. Its motion, color, sound and visual-prompt guides give distinct domain procedures. | Retain palette roles, color scripts, reusable motion language and cue sheets. Give them one shared frame score. | On a three-beat repair, one cause should be traceable across picture, title and cue rows. |
| [Remotion Skills](https://github.com/remotion-dev/skills) and [Motion Canvas Examples](https://github.com/motion-canvas/examples) provide renderer-specific practices and example motion scenes. | Preserve editable timing and portable scene intent. Load the implementation conventions of the chosen renderer. | Change one contact's time and verify the title and SFX move with it. |
| [HyperFrames](https://github.com/heygen-com/hyperframes) documents a seekable HTML animation pipeline with preview, lint, verification and categorized blocks. | Put the hardest handoff through visual QA early. Search for mechanisms by task, then author a fresh piece. | Scrub the boundary and render one complete export after the local fix. |
| [Product Launch Motion](https://github.com/AbubakrChan/product-launch-motion) describes continuity through one carried shape and a cursor driving changes. | Treat one legible carrier as one option. Explore a real fold, a graphic line or a shared point of contact. | Compare transition midpoint comprehension with a decorative wipe as control. |
| [Motion Tools and Skills](https://github.com/VisualxIntelligence/motion-tools-and-skills) maps different tool chains to multiple motion jobs and review steps. | Keep the craft brief usable across targets, with the target's own documented capabilities loaded on demand. | Apply one identical material brief in a 2D layer editor and a 3D renderer. |
| [Agent Skills specification](https://agentskills.io/specification) describes metadata, instructions and optional references. | Ship one installable entry with task-specific files and selectable reading depths. | Install the package by itself and resolve every internal link. |

Creator Skills and BrainKit use separate repos. The public motion package is original prose. The above study linked out to upstream sources and did not install or execute their code. Public examples contain original briefs. Third-party film and image links point to the original pages.

## Prompt library and style research

Start with the [source shelf](../skills/brainkit-motion/references/source-shelf.md) and [20 style cards](../skills/brainkit-motion/references/style-cards.md). Those pages cover recorded moving-work sources, prompt banks, searchable collections, implementation examples and material sources. Adobe and Canva's 2026 reports provide tractable ideas to try, including tactile detail and surreal scale. WGSN and Coloro named Luminous Blue in their published 2027 forecast. Try one small change grounded in a scene, such as comparing an isolated saturated blue edge with an equal-value rust accent. Label results as a choice for that film. [Adobe 2026](https://business.adobe.com/uk/resources/creative-trends-report.html), [Canva 2026](https://www.canva.com/newsroom/news/design-trends-2026/), [WGSN and Coloro 2027](https://www.wgsn.com/en/wgsn/press/press-releases/wgsn-and-coloro-reveal-colour-year-2027-luminous-blue-and-s/s-27-key).

The common generator split is between describing an entire shot for text-to-video and describing the requested change from a supplied image. Record which job the provider is doing. Build exact typography, editorial alignment and frame-accurate cues in an editable renderer when those are acceptance criteria. Use generated assets for the parts that can be checked on their own. [Veo prompting](https://deepmind.google/models/veo/prompt-guide/), [Runway text-to-video](https://help.runwayml.com/hc/en-us/articles/42460036199443-Text-to-Video-Prompting-Guide), [Runway camera examples](https://help.runwayml.com/hc/en-us/articles/47313504791059-Camera-Terms-Prompts-Examples), [ElevenLabs SFX](https://elevenlabs.io/docs/overview/capabilities/sound-effects).

## Test what changes the work

Use the [Paper Spring challenge](../examples/motion/atomcut-challenge.md) in fresh sessions and anonymous playback. To investigate mechanism, hold model, renderer, source files, brief, effort, and revision time fixed. Compare ordinary instructions with the whole skill first. If that yields a visible difference, try one intervention per trial.

| Hypothesis | One changed instruction | Evidence to capture |
|---|---|---|
| Frames steer better than adjectives | Supply three composition states and name the thing that carries the transition. | Correct first-watch account of the change and stability of the eye target at the midpoint. |
| Roles and neighboring values yield stronger palettes | Require a color strip with ground, ink, support and payoff roles. | Local contrast, visible type across the cut and matched-size evaluator preference. |
| Comparing concepts improves variety | Ask for two mechanisms using different materials or staging, then pick one. | Compare the action, framing and timing decisions across outcomes. Look beyond superficial color swaps. |
| Event foley makes playback feel authored | Align a small number of one-shots by source offset to edited picture. | Timing of each cue and blind ratings of comfort, fit, silence and repetitiveness. |
| Early preview catches renderer failures | Require one difficult transition preview before full implementation. | Number and consequence of boundary defects on final export. |

These trials are defined and awaiting runs. Log viewing and listening separately. For facts about a model or provider, record the date and link. Test any model rankings on the same prompt and assets. For an observed style, save its source, mechanism, timestamp, and a transferable experiment on different subject matter.
