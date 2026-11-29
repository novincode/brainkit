<p align="center">
  <img src="assets/brainkit-workbench.webp" alt="BrainKit on a handmade paper workbench with a stitched blue folio and three cut-paper animation frames" width="1000">
</p>

# BrainKit

BrainKit is a set of open-source creative skills for Codex, Claude Code, and other agents that read the Agent Skills format. Use it to develop a story, direct an animation, plan images and sound, or give a draft a more useful round of feedback. Start with one skill and a project you already care about.

[Get started](#get-started) · [Browse the skills](#choose-a-skill) · [Try the same prompt](#try-the-same-prompt) · [Get involved](#get-involved)

**Current pack** [v0.4.0](CHANGELOG.md) · **License** [MIT](LICENSE)

## Get started

A skill is a set of instructions your AI assistant reads when it works with you. The files are free to use. Your assistant supplies the model and any tools you connect for images, video, voice, or sound.

If you use the Skills CLI, open a terminal in your project and run the line for your assistant. These examples install one skill.

```sh
# Codex
npx skills add novincode/brainkit --skill brainkit-story --agent codex

# Claude Code
npx skills add novincode/brainkit --skill brainkit-story --agent claude-code
```

Then ask your assistant to use **brainkit-story** and give it a brief. For a Python-based installer, manual setup, or an existing installation, follow the [installation and upgrade guide](docs/INSTALLATION.md). You can also [read the story skill](skills/brainkit-story/SKILL.md) right here without installing anything.

## Choose a skill

| I want to… | Skill | What you get |
| --- | --- | --- |
| Turn an idea into a short or an essay | [Story](skills/brainkit-story/SKILL.md) | A spoken script with a clear turn and payoff |
| Develop a look or a storyboard | [Visual](skills/brainkit-visual/SKILL.md) | Shots, composition, type, and color choices |
| Design movement and sound around it | [Motion](skills/brainkit-motion/SKILL.md) | Timing by frame, movement, sound cues, and checks |
| Cast and direct a voiceover | [Voice](skills/brainkit-voice/SKILL.md) | Performance notes and a plan for comparing takes |
| Produce images, sound, or video | [Media](skills/brainkit-media/SKILL.md) | Generation briefs and a review of the outputs the agent can inspect |
| Revise a draft to fit my taste | [Review](skills/brainkit-review/SKILL.md) | Specific edits and preference rules you can accept or change |
| Study a creator or example | [Research](skills/brainkit-research/SKILL.md) | Source-linked observations and ideas to test |
| See what worked after publishing | [Measure](skills/brainkit-measure/SKILL.md) | An experiment plan and a record of what the data supports |
| Keep a whole production moving | [Director](skills/brainkit-director/SKILL.md) | A brief and handoffs between the skills you need |
| Extend BrainKit | [Maintain](skills/brainkit-maintain/SKILL.md) | Repository guidance for references, evaluations, and releases |

Want a starting point for motion? The [AtomCut challenge](examples/motion/atomcut-challenge.md) gives you a brief, delivery constraints, and checks you can use on your own edit. The [production guide](docs/PRODUCTION.md) shows how the other skills fit together.

## Try the same prompt

Start with **brainkit-story**. Paste this brief, then run it again with [Creator Skills](https://github.com/novincode/creator-skills) if you want to compare approaches. Use the same model, keep the brief fixed, and read both scripts aloud.

> Write a 20-second video about a designer who keeps adjusting the first frame instead of sharing the work. Open on an action we can show. Give the story one turn. End on an image. Put spoken lines and screen direction on separate lines.

Which first frame could you actually shoot? Which line would you keep? You can test how well either pack takes feedback by giving each the same one-line note.

If you want BrainKit to carry your preferences to the next project, copy the [neutral profile](profiles/default.json) to `local/profiles/me.json` and tell your agent which fields to use. Try the [six sample scripts](examples/calibration/short-scripts.md) if you want something concrete to react to first.

## Get involved

- **Show us what happened.** An [issue](https://github.com/novincode/brainkit/issues/new/choose) is a public conversation about a problem or idea. Give us the prompt, the skill you tried, and the part you’d change. A short excerpt is enough.
- **Send a fix.** A pull request lets us review an edit before it becomes part of BrainKit. Start with a clearer example, a missing reference, or a small improvement to an existing skill. The [contribution guide](CONTRIBUTING.md) walks you through it.
- **Keep it nearby.** If you’d use BrainKit again, click **Star** at the top of this page. GitHub saves it to your stars so you can find it on your next project.

[Browse open issues](https://github.com/novincode/brainkit/issues) · [Sponsor on GitHub](https://github.com/sponsors/novincode) · [Buy me a coffee](https://buymeacoffee.com/novincode)

BrainKit was built by [novincode](https://github.com/novincode) with Codex. See the [roadmap](docs/ROADMAP.md), [source and reuse policy](THIRD_PARTY.md), and [MIT license](LICENSE).
