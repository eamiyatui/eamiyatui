# Hi, I'm eamiyatui

I make animated shorts with JavaScript and contribute to open-source developer tools.

I created and maintain [**Code Cinema**](https://github.com/eamiyatui/code-cinema), a toolkit and Codex skill for building scenes in code, previewing them in a browser, and exporting MP4 video with stereo sound.

[![A traveler with a lantern walks through shallow water as a train crosses a bridge at sunset.](assets/last-train.jpg)](https://github.com/eamiyatui/code-cinema/tree/main/films/last-train)

***Last Train*** &nbsp;·&nbsp; 8 seconds &nbsp;·&nbsp; 192 frames &nbsp;·&nbsp; 12 footfalls

At frame 60, the traveler's heel touches the water. One [footfall event](https://github.com/eamiyatui/code-cinema/blob/a365099879a07464b90611e736e521ca0b92083f/films/last-train/motion.js#L43-L46) sets the timing for the [ripples](https://github.com/eamiyatui/code-cinema/blob/a365099879a07464b90611e736e521ca0b92083f/films/last-train/film.js#L9-L12) and the [sound of the splash](https://github.com/eamiyatui/code-cinema/blob/a365099879a07464b90611e736e521ca0b92083f/films/last-train/sound.js#L24-L31). Change the pace of the walk and both stay in sync.

[Try Code Cinema](https://github.com/eamiyatui/code-cinema/blob/main/docs/quickstart.en.md) · [Explore the film source](https://github.com/eamiyatui/code-cinema/tree/main/films/last-train)

## Merged pull requests

**[Every Frame Is Code #6](https://github.com/kiselas/every-frame-is-code/pull/6)** · JavaScript

Fixed FFmpeg video concatenation when temporary paths contain apostrophes. Added a regression check for the apostrophe path while preserving output for regular paths.

**[GitHub Awesome Copilot #7145](https://github.com/github/awesome-copilot/pull/7145)** · Python

Fixed false broken-link reports for Markdown paths like `Getting%20Started.md`. The audit now decodes local paths once and skips network shares before checking the filesystem.

**[Vercel Skills #3097](https://github.com/vercel-labs/skills/pull/3097)** · TypeScript

Fixed how `skills init` names a new skill. Running `skills init .agents/skills/my-skill` now writes `my-skill` as the name in `SKILL.md` and keeps the full path in the instructions.
