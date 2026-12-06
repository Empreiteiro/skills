# Source: "The Last Boring Slide"

The learnings in this skill come from studying a published Claude artifact:

| | |
|---|---|
| Title | The Last Boring Slide |
| Public link | https://claude.ai/artifact/Cy2d8Vn63CnzCtonA1LSah |
| Artifact id | `60e72d31-a2ab-4288-9ecf-0940aeb9acfe` |
| Version studied | `1795622139-d6d1` (December 2026) |
| Format | one self-contained HTML file (~7,000 lines counting 4 KiB chunks), WebGL2 + three.js r187 |
| Author / license | not part of this repository; no license stated |

## Why the HTML is not copied here

This repository is public and the deck was made by someone else, with no license. Its code, fonts and images stay
where they are; this folder keeps only our own description of how it works and original code written from that
understanding. Open the link above to watch it (it needs a browser with WebGL2). Keep a private copy for
personal study by opening it and saving the page, if the artifact page allows downloading.

Fonts it embeds are open-licensed families you can get from their own sources if you build something similar:
Geist and Geist Mono, Newsreader, Anton, JetBrains Mono, Unbounded, plus a pixel font.

## Structure of the deck

13 scenes, in order: `office`, `tower`, `boat`, `loop`, `swarm`, `dominoes`, `calendar`, `lamp`, `selectall`,
`aim`, `futures`, `pile` ("You are here" — every previous slide lying in a 3D pile) and `questions`
("Any questions?").

Transitions confirmed by the scene definitions:

| Scene | Enters with |
|---|---|
| `selectall` | `daybreak` |
| `aim` | `line` |
| `futures` | `tear` |
| `pile` | `portal-in` |
| `questions` | `portal-out` |

`fold`, `wash`, `flaps` and `slam` are also registered and used between the earlier scenes (the paper boat of
`fold` lands on the anchor that the receiving scene exposes). Watch the live deck to see which pair uses which.

## What was studied

- The engine bootstrap, scene object shape, beat API and scene API (`architecture.md` §3).
- The graphics helpers, shared GLSL, post-processing, present/dither and text renderer (§2, §4, §5).
- The source of every named transition (`transitions.md`), except `fade`, whose description is the standard one.
