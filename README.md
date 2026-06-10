# PeachCat Video Creation Workflow

PeachCat Video Creation Workflow is a Codex skill for planning AI video projects from idea to review-ready production package.

It helps Codex create:

- video idea cards and positioning
- scripts, voiceover, and dialogue
- shot-by-shot storyboards
- character cards, scene cards, and reference asset prompts
- Kling 3.0 Omni prompts
- Google Flow Omni Flash prompts
- generation review packages and quality review notes

The skill is written primarily in Chinese and is designed for short videos, narrative shorts, product demos, ads, AI cinematic clips, and repeatable IP-series video production.

## Install

Clone this repository into your Codex skills directory:

```bash
mkdir -p "$HOME/.codex/skills"
git clone https://github.com/youlingai/peachcat-video-creation-workflow.git "$HOME/.codex/skills/peachcat-video-creation-workflow"
```

Then restart Codex or open a new Codex thread so the skill list reloads.

## Use

Invoke it explicitly:

```text
Use $peachcat-video-creation-workflow to turn this video idea into a review-ready AI video production package.
```

Or trigger it naturally with requests about PeachCat, AI video creation, Kling, Google Flow, storyboards, shot scripts, reference images, keyframes, video prompts, or short-video scripts.

## Repository Contents

- `SKILL.md` - the Codex skill instructions
- `agents/openai.yaml` - Codex client display metadata
- `LICENSE` - GNU Affero General Public License v3.0

## License

This project is open sourced under the GNU Affero General Public License v3.0. See `LICENSE` for details.
