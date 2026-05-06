# Roadmap — Ideas

A living list of ideas Harness might pursue. Not a commitment, not prioritized — the page exists so a thought worth keeping doesn't get lost between PRs. The phase-by-phase shipping log lives in [`docs/ROADMAP.md`](https://github.com/awizemann/harness/blob/main/docs/ROADMAP.md); this page is the forward end of the timeline.

## How to add an idea

Drop a new `### Title` under **Ideas** with the following fields. Keep it tight — enough that someone picking it up has a starting point, not so much it becomes a spec.

- **Status:** 📝 idea | 🔍 exploring | 🛠 in progress | ✅ shipped | ❄ shelved
- **Summary:** 1–2 sentences.
- **Why it matters:** the user pain or capability it unlocks.
- **Sketch:** where it would live, what shifts, open questions.
- **Related:** links to standards / wiki pages / code.

When an idea graduates to 🛠 / ✅, mirror the move into `docs/ROADMAP.md` as a phase line — that's still the source of truth for what shipped.

---

## Ideas

### Per-project credential store

**Status:** 📝 idea

**Summary:** Per-Application username/password storage so the agent can sign in to gated experiences during a Run. Passwords live in Keychain; metadata (label, username, applicationID) lives in SwiftData alongside the Application.

**Why it matters:** Today every Run starts from a logged-out app — paywalled, post-login, or behind-onboarding screens are unreachable, and the friction report misses entire surfaces. Letting the user pre-stage a test account per Application closes the gap without ever putting credentials in plain text on disk or in a screenshot.

**Sketch:**
- New `@Model Credential { id, applicationID, label, username, createdAt }` in `Harness/Services/HarnessSchema.swift` (SwiftData V→V+1 with the schema bump + migration test).
- Password lives in Keychain via existing `KeychainStore` — service `com.harness.credentials`, account `<applicationID>:<credentialID>`. Re-uses the `SecItem*` wrapper, no new crypto.
- Application detail gets a "Credentials" subsection (CRUD; show username but never the password value in any UI).
- Agent surface: extend the system prompt with a `{{CREDENTIALS}}` block (label + username only, never the password) so the model knows what's available. Add a tool — likely `fill_credential(label, field: .username|.password)` — that types the stored value into the focused input via WDA. Password bytes never enter the model's context window or the JSONL log.
- Run-log redaction: `RunLogger` writes `<<credential:label>>` placeholders for password fills; same for screenshots if WDA reflects the typed text (consider tapping Hide Password before screenshotting, or relying on iOS's secure-text-entry masking).
- Friction kind: maybe new `auth-required` if the agent encounters a login wall with no credential staged — or reuse `blocked`.

**Open questions:**
- One credential per Application or many (e.g. "free user" vs "paid user" personas)? Probably many — keying by `label` allows the model to pick.
- Should chains be able to start mid-flow (already-logged-in state) by having a "log in" Action chain step that runs once and persists via `preservesState: true`?
- Web platform (WKWebView) credential autofill story is different from iOS — defer until iOS ships.

**Related:** [Core-Services](Core-Services) (KeychainStore row), [Tool-Schema](Tool-Schema) (new tool), [Agent-Loop](Agent-Loop) (system prompt template), [`standards/14-run-logging-format.md`](https://github.com/awizemann/harness/blob/main/standards/14-run-logging-format.md) (redaction rule).

---

P26-05-06 — page added_
