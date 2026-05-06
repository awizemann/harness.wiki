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

### Import GitHub issues as Actions

**Status:** 📝 idea

**Summary:** Connect an Application to its GitHub repo and pull UX-themed issues directly into the Actions library — each issue becomes a ready-to-run Action whose `promptText` is derived from the issue body. The user picks an issue from a list, hits Run, and the agent attempts to reproduce the reported experience.

**Why it matters:** The bottleneck on running Harness regularly isn't the agent — it's writing the prompts. Every team already has a backlog of "this onboarding feels off", "checkout button is hard to find", "I couldn't figure out how to cancel" issues sitting in GitHub. Treating those as the Action queue means Harness slots into existing workflow instead of asking the user to translate twice (once into the issue, once into a Harness prompt).

**Sketch:**
- Add `githubRepo: String?` (owner/name) + `githubIssueLabels: [String]` (default `["ux", "user-experience"]`) to `Application` via SwiftData V→V+1.
- New `Harness/Services/GitHubClient.swift` — actor; URLSession against the GitHub REST API (`/repos/{owner}/{repo}/issues?labels=…&state=open`). Optional GraphQL upgrade later if pagination/cost matters. Handles ETag caching + rate-limit headers.
- Auth: GitHub Personal Access Token in Keychain — `KeychainStore` service `com.harness.github`, account `default`. Settings sheet gains a "GitHub token" field next to the Anthropic key. Public repos work without a token (rate-limited); private repos require one.
- New "Issues" tab inside the Actions feature, filtered to the active Application's repo. Row shows title + labels + `#123` link. Single click previews body; "Import as Action" creates a draft Action with `name: "[#123] {title}"` and `promptText: <issue body, lightly preprocessed>`.
- Preprocessing options:
  - **Verbatim:** drop the issue body straight in. Cheapest. Risk: noise (env tables, stack traces, screenshots) confuses the agent.
  - **AI-summarized:** one-shot Claude call to extract the user-facing problem into a goal sentence; show the proposed prompt in a diff view before save. Better signal, costs a token round-trip per import.
  - Likely both: verbatim by default, "Refine with Claude" button on the import sheet.
- Optional: a `githubIssueNumber: Int?` field on `Action` so we can show "Source: #123" badges and (later) link runs back to the issue.

**Open questions:**
- Auth model: PAT vs OAuth app vs piggyback on the user's `gh` CLI auth? PAT is simplest and matches the Anthropic-key precedent; `gh` piggyback is friendlier UX (no extra setup) but couples us to a tool the user might not have. Probably ship PAT first, add `gh` detection as a follow-up.
- Filtering: label-driven (configurable per Application — already in the schema sketch) or AI-classified ("read all open issues, flag the UX ones")? Label-driven is cheaper, predictable, and respects how teams already triage. AI classification is a deferred mode.
- Bidirectional? Posting a Run's verdict + friction summary back as an issue comment is tempting but a separate concern — track as its own idea ("Round-trip Run verdicts to GitHub") if/when this lands.
- Stale-issue hygiene: if an issue closes upstream after we've imported it, does the local Action archive automatically, or just show a "closed upstream" badge? Probably the badge — closing locally would silently drop history.
- Does this generalize? Linear, Jira, Notion all have similar surfaces. Don't over-abstract on idea #1 — ship GitHub, refactor to a `IssueProvider` protocol when the second one shows up.

**Related:** [Core-Services](Core-Services) (new GitHubClient row), [Adding-a-Service](Adding-a-Service) (recipe), [Workspace](Workspace) (Application + Action models), `Harness/Services/HarnessSchema.swift` (V→V+1 migration).

---

P26-05-06 — page added; GitHub-issue idea appended_
