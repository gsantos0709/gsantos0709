# CLAUDE.md

## Repository Overview

This is a **GitHub profile README repository** (`gsantos0709/gsantos0709`). The only file of substance is `README.md`, which GitHub automatically renders as the profile page at `github.com/gsantos0709`.

There is no application code, build system, test suite, or package manager in this repository.

## Repository Structure

```
gsantos0709/
└── README.md   # GitHub profile page (rendered as HTML on github.com/gsantos0709)
```

## README Conventions

The README uses a mix of raw HTML and Markdown:

- **Top GIF** — an animated header image via `<img>` tag
- **Name heading** — `<h1>` raw HTML
- **Bio** — `<h5>` raw HTML
- **Social badges** — Markdown shield.io badge links (LinkedIn, GitHub, Facebook)
- **"What I'm Working On" / "About Me"** sections — standard Markdown lists with emoji bullets
- **Tech stack icons** — devicons SVG images in a `<div>` via `<img>` tags (40×40px)
- **GOAT section** — full-width Giphy GIF via `<img>` tag

## Development Workflow

Changes are made directly to `README.md`. There is no build or preview step — the rendered result is visible on the live GitHub profile page after pushing to `main`.

```bash
# Edit the profile
$EDITOR README.md

# Stage and commit
git add README.md
git commit -m "Update README"

# Push to main
git push origin main
```

## AI Assistant Guidelines

- **Scope**: Any change request is about editing `README.md` only.
- **No code changes**: There is no application code to write, refactor, or debug.
- **HTML + Markdown mix**: The file intentionally uses raw HTML tags alongside Markdown. Preserve this style unless asked to change it.
- **Image sizing**: Badge/icon images use `width="40" height="40"`. The header GIF uses `width="500" height="250"`. Maintain these proportions unless asked to change them.
- **Devicon URLs**: Tech icons reference `https://github.com/devicons/devicon/blob/master/icons/<name>/<name>-original.svg` (or `-wordmark.svg`). Use the same pattern when adding new icons.
- **No unnecessary files**: Do not create new source files, configs, or tooling — this repo intentionally contains only `README.md` (and now `CLAUDE.md`).
- **Branch**: Development should happen on `claude/claude-md-mm3lildgwbey6zvt-wEXMS`; push only there unless the user explicitly says to push to `main`.
