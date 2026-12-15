# Scroll landing pages from a video clip

A skill that builds Apple-style scroll landing pages: you scroll, the clip plays frame by frame, and the subject moves
over your own design. The subject is cut out of every frame with LTX Alpha Gen.

Demo: https://lomax-amirmushich.vercel.app

https://github.com/amirmushichge/lomax/raw/main/demo.mp4

## Use the skill

`skills/scroll-landing/SKILL.md` is a plain instruction file for a coding agent.

- **Claude Code**: copy `skills/scroll-landing` into `~/.claude/skills/`, then ask "build a scroll landing page from this clip".
- **Other agents** (GPT Astra, Codex, Cursor): add the file to the project or paste it into the chat, then ask the same.

You bring a 4-8 s clip with a locked camera. The skill walks the agent through the Alpha Gen cut-out, encoding for
scrubbing, the sticky scroll stage and the checks before shipping.

## The demo: LOMAX

`site/` is the reference build: an invented player, a game-7 dunk with 0.4 seconds on the clock, printed as a two-ink
riso poster as you scroll. Static, no build step: open `site/index.html` or serve the folder.

- LTX Alpha Gen cut the player out of all 121 frames.
- The riso separation, the trails and the scroll logic are plain HTML, CSS and JS. Under 3 MB for the whole site.

Desmond Lomax is an invented player.

Built by [Amir Mushich](https://amirmushich.com).
