# The Most Risky Writing App

A tiny, single-file HTML writing app inspired by [The Most Dangerous Writing App](https://www.squibler.io/dangerous-writing-prompt-app).

The idea is simple: keep writing. If you stop typing for too long, your work is lost.

Unlike the current version of the original, this version includes a built-in collection of writing prompts, making it completely self-contained.

## Features

* Self-contained HTML files with no shared runtime assets
* No ads
* No dependencies
* No build step
* Works entirely offline
* Light and dark themes with a remembered preference
* English and Swedish versions (`index.html` and `index.sv.html`)
* Choose to write from a prompt or start with a blank page
* Word-count or time-based writing sessions
* Prompt text is pre-filled but does not count toward your word goal
* Optional append-only Hardcore Mode that blurs completed words after a short delay
* Export or copy completed drafts

## Running

Open `index.html` in your web browser. For the Swedish version, open `index.sv.html`.

No installation, server, or internet connection is required.

## Adding prompts

The prompts are stored in the `PROMPTS` array near the top of the JavaScript section.

Each prompt should be a **sentence starter**, not a story idea. Good prompts naturally invite the writer to continue the sentence.

Example:

> "The door at the end of the corridor had always been locked, but tonight "

## Disclaimer

The original idea is The Most Dangerous Writing App, which is now owned by Squibler.

This is an independent hobby project and is not affiliated with or endorsed by Squibler.

## License

The Most Risky Writing App is released under the MIT license. See `LICENSE`.
