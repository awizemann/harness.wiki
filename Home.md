# Harness — Wiki

A native macOS developer tool that drives an **iOS Simulator, a macOS app, or a web app** with an AI agent so you can run real-user-style tests against in-development software. Goal in plain language; persona; an agent that reads the screen and acts; a replayable log of what happened and where the experience fell down.

> **v0.1.0 shipped 2026-05-05** — multi-platform alpha. iOS / macOS / web all wired end-to-end. See [the release](https://github.com/awizemann/harness/releases/tag/v0.1.0).

This wiki is the dev reference for **where things live, why they work that way, and how to extend them**. It's maintained per-PR alongside code. For development standards, see [`standards/`](https://github.com/awizemann/harness/tree/main/standards).

## Quick links

### Map of the codebase
- [Architecture-Overview](Architecture-Overview) — block diagram + lookup table
- [Core-Services](Core-Services) — every service in one row, with file path and purpose
- [Design-System](Design-System) — HarnessDesign tokens + primitives index
- [Glossary](Glossary) — Run / Step / Action / Friction / Persona / Verdict / Budget definitions
- [Standards-Index](Standards-Index) — index of `standards/` with descriptions

### How the agent works
- [Agent-Loop](Agent-Loop) — the loop, prose walkthrough
- [Tool-Schema](Tool-Schema) — the model-facing tool contract
- [Run-Replay-Format](Run-Replay-Format) — JSONL schema reference

### Per-service deep dives
- [Simulator-Driver](Simulator-Driver) — `simctl` + WebDriverAgent specifics
- [iOS-Driver](iOS-Driver) — WDA-driven, Set-of-Mark via the AX tree, screenshot-stability settle
- [macOS-Driver](macOS-Driver) — CGEvent + AX-based Set-of-Mark, screenshot-stability settle
- [Web-Driver](Web-Driver) — `WKWebView` host, Set-of-Mark probe, DOM-quietness settle gate
- [Xcode-Builder](Xcode-Builder) — `xcodebuild` flags + derived-data math
- [Claude-Client](Claude-Client) — Anthropic SDK wrapper, prompt caching, history compactor
- [Run-Logger](Run-Logger) — JSONL writer + screenshot dump

### Working in the codebase
- [Build-and-Run](Build-and-Run) — prerequisites, `xcodebuild`, smoke tests
- [HarnessCLI](HarnessCLI) — dev-time command-line driver for the web run path; iterate on prompts / models without rebuilding the Mac app
- [Adding-a-Feature](Adding-a-Feature) — recipe for a new feature module
- [Adding-a-Service](Adding-a-Service) — recipe for a new service
- [Testing](Testing) — Swift Testing patterns specific to Harness

### What's next
- [Roadmap](Roadmap) — forward-looking ideas with summaries (the phase-by-phase shipping log lives in [`docs/ROADMAP.md`](https://github.com/awizemann/harness/blob/main/docs/ROADMAP.md))

## Status

**v0.1.0 alpha.** All three target platforms wired end-to-end. The milestones that landed in this release:

- Phase 1 — `PlatformKind` discriminator on Application + SwiftData V3→V4 migration.
- Phase 2 — `UXDriving` / `PlatformAdapter` abstraction layer; `IOSPlatformAdapter` wrapping the existing services; `MacOSPlatformAdapter` + `MacAppDriver` for macOS apps.
- Phase 3 — `WebPlatformAdapter` + `WebDriver` for web apps via embedded `WKWebView`.
- Compose Run is platform-aware: iOS shows a simulator picker; macOS shows the launch-target summary; web shows URL + viewport.
- Applications list: single-click activates a row (no more multi-click "stick" weirdness).

Known limits in v0.1: web is WebKit only (Chrome via CDP is a future opt-in); macOS needs Screen Recording permission; personas are shared across platforms (filter is a follow-up if it gets cluttered).

---

_Last updated: 2026-05-05 — v0.1.0 release_