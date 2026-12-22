# gxyz6130 · Between Us

> Every word has a place between us.

A mobile-first conversation space for messages, shared choices, gifts, red envelopes, word cards, and personal settings.

## Run locally

Open `index.html` in a modern browser. The application is a static client-side site and stores its current conversation and settings in the browser's local storage.

## Current implementation

- Responsive chat interface with message timestamps, quote, copy, favorite, edit, and recall interactions.
- Nickname changes recorded as persistent timeline events; historical messages retain their original sender label.
- Compact red-envelope and gift cards with accept/return actions.
- Choice interactions, including coin flips and random selection.
- Word-card and blessing-card libraries, batch entry, JSON/TXT/CSV import preview, and export.
- Configurable envelope/gift probabilities and handling-time bounds.
- Theme selection, local data backup, and mobile layout.
- GitHub Pages deployment workflow.

## Important behavior note

This first published build is a local-only experience. Conversation data stays in the browser where it was created; it is not synchronized between devices or connected to a live language model or remote account. Character replies are a small built-in demo response set. Browser notification playback can also be limited when the page is suspended. Do not treat the sample response set as a live AI conversation.

## Product requirements

See [docs/PRODUCT_REQUIREMENTS.md](docs/PRODUCT_REQUIREMENTS.md) for the full behavior specification and migration constraints.

## Brand

**gxyz6130 · Between Us**

`gxyz6130` is the fixed brand identifier.
