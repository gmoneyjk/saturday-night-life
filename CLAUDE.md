# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The website for Saturday Night Life, a student-led weekly Bible study/fellowship group in San Jose, CA (Instagram: @saturdaynight.life). Static single-file site, no build system or framework.

## Commands

**View the site:** open `index.html` directly in a browser. There's no dev server or build step, but `file://` navigation is blocked in Chrome-extension-driven browser automation — if verifying visually that way, serve it locally instead:
```
python -m http.server 8000
```

## Architecture

- `index.html` — the entire site (HTML/CSS/JS inline, one file, no dependencies besides Google Fonts).
- `images/` — real photos, sourced from the group's own camera roll rather than Instagram screenshots. Filenames describe content (`hero-group.jpg`, `first-bible-study.jpg`, `breaking-100.jpg`, etc.) rather than being generic; keep that convention if more are added.
- Mission statement and founding story are hard-coded into the HTML as the group's actual, verified text (from the Instagram bio/About-Us post and the org's own mission statement) — don't rephrase or "improve" this copy without checking with the site owner, since it's an organization's official language, not a placeholder.
- Contact/meeting details (`saturdaynightlifesnl@gmail.com`, Saturdays 6-10 PM) are real and load-bearing — verify before changing.
