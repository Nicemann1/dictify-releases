# Dictify

Dictify is a native macOS menu-bar dictation app. Press a key, speak, and
cleaned-up text appears where your cursor is. It also translates by voice and
answers questions out loud — with a searchable notes library for anything you
want to keep.

**This repository hosts downloads only.** The source code is private.

## Features

- **Dictation** — Fn to start/stop; text is inserted into whatever app you're using.
- **Translate** — Fn+Shift, with an Auto target and a language badge.
- **Ask Anything** — Fn+Space: web search, Wikipedia, weather, timers,
  calendar and reminders — plus "save a note…" by voice. Answers arrive in a
  floating card you can insert, copy, or save to Notes.
- **Notes** — ⌃⌥N opens a local, searchable notes library; save any answer into
  it or write your own.
- **Personalization** — Souls (writing styles), Skills (custom prompts),
  Snippets (spoken triggers), and a learned dictionary.
- **On-device first** — speech models and AI cleanup run locally; model packs
  download only when you choose them in the Model Manager.

## Requirements

- macOS 26.0 or later
- Apple Silicon or Intel Mac

## Install

1. Download `Dictify-<version>.dmg` from [Releases](../../releases/latest).
2. Open the DMG and drag **Dictify** into **Applications**.
3. Launch Dictify from Applications (not from the DMG).

The app is signed with a Developer ID and notarized by Apple — it opens without
warnings.

## First launch

macOS asks for three permissions; all are required:

- **Microphone** — to hear you.
- **Accessibility** — to insert text into the focused field.
- **Input Monitoring** — for the Fn / ⌃⌥ shortcuts.

Shortcuts: **Fn** dictate · **Fn + Space** Ask · **Fn + Shift** translate ·
**⌃⌥E** cycle voice engines · **⌃⌥N** Notes.

## Privacy

- Local-first and private by default: no accounts, no telemetry.
- Speech and AI cleanup run on-device; model packs download only on request.
- Cloud AI and web search are optional and only activate with keys/providers
  you add yourself.
