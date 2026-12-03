# Capture the Flag — Puzzle Box Demonstration

An animated, step-by-step demonstration of the puzzle box, used to show participants (ages 12–16) how a model opens the box and captures the flag.

**Live page:** https://camiacquarone.github.io/puzzle-box-demo/

## What it shows
An animated hand performs 8 actions, then captures the flag:

| # | Action | Type |
|---|--------|------|
| 1 | Tap the yellow circle twice | Unnecessary |
| 2 | Slide the red panel right | Necessary |
| 3 | Remove the key | Necessary |
| 4 | Spin the blue wheel once | Unnecessary |
| 5 | Insert the key | Necessary |
| 6 | Trace the green star | Unnecessary |
| 7 | Turn the key | Necessary |
| 8 | Lift the lid | Necessary |
| ★ | Capture the flag | Goal |

The hand points for the tapping, spinning and tracing actions, and grips for the sliding, key, lid and flag actions.

## Presenter vs. participant view
| View | Link | Shows |
|------|------|-------|
| Presenter | https://camiacquarone.github.io/puzzle-box-demo/ | Step cards labelled necessary/unnecessary, with an explanation |
| Participant | https://camiacquarone.github.io/puzzle-box-demo/?mode=participant | The animation and step instructions only; necessary/unnecessary labels are hidden |

You can also switch views on the page with the **Labels** button or the **E** key.

## Controls
| Key / button | Action |
|--------------|--------|
| **→** or **Space** / Next | Next step |
| **←** / Back | Previous step |
| **R** / Replay | Replay the current step |
| **P** / Play all | Play every step automatically |
| **E** / Labels | Show or hide the necessary/unnecessary labels |
| **F** / ⛶ | Full screen |
| Progress bar | Click a segment to jump to that step |

## Running locally
No build step or server is needed: open `index.html` in a browser.

```
open index.html
```

Fonts (Londrina Solid and Inter) load from Google Fonts, so they need an internet connection. Without one, the page falls back to system fonts.

## Updating the live page
Everything is in `index.html`. Commit and push to `main`, and GitHub Pages republishes within a minute or two.

- Step text and explanations: the `STEPS` array in the script.
- Animation for each step: the `SCRIPTS` object.
- Colours: the CSS variables at the top of the `<style>` block (`--lavender`, `--teal`, `--periwinkle`, `--ink`).
