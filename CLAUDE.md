# Claude Code — Zeligate Org Instructions

This file gives Claude standing context for working across the Zeligate GitHub org. Read it at the start of every session before taking action on a PR or issue.

---

## Available MCP Servers

| Server | What it gives you |
|--------|-------------------|
| **GitHub MCP** (`mcp__github__*`) | PR diffs, files changed, check runs, comments, CI status |
| **PostHog MCP** (`mcp__3166705a-11da-4231-83b1-f7bee6654099__*`) | SQL queries, event trends, error tracking, LLM traces, feature flags — Zeligate Staging project |
| **Notion MCP** (`mcp__b62c6a8f-da24-4979-a969-9a18b5556afd__*`) | Product specs, meeting notes, task definitions |

---

## PR Review Workflow

When asked to review, test, or verify a PR, follow these steps in order.

### 1. Load product context from Notion

Every PR should link a Notion spec in the `## Ref` section of the PR body. Fetch it:

```
notion-fetch(url: <spec-url-from-pr>)
```

If no URL is present, search Notion for the feature name:

```
notion-search(query: "<feature-name or PR title>")
```

Extract from the spec:
- What the feature is supposed to do (user-facing behaviour)
- Any acceptance criteria or edge cases called out
- Links to related designs or prior decisions

### 2. Load technical context from the PR

```
pull_request_read(method: "get", ...)          # title, description, labels, milestone
pull_request_read(method: "get_diff", ...)     # full diff
pull_request_read(method: "get_files", ...)    # list of changed files
pull_request_read(method: "get_check_runs")    # CI status
```

Focus on:
- Which modules/services changed (agent, API, frontend, infra)
- New or removed event tracking calls (PostHog `capture()` calls)
- Any feature flag references
- LLM prompt/model changes

### 3. Verify with PostHog (dev tools MCP)

Use the PostHog MCP to confirm behaviour in **Zeligate Staging**. The tools you'll use most:

#### Check that new events are firing
```
exec(query: "trends", events: ["<event_name>"], date_from: "-1d")
```
Or via SQL:
```
exec(query: "execute-sql", sql: "SELECT count(), properties FROM events WHERE event = '<event_name>' AND timestamp > now() - INTERVAL 1 DAY LIMIT 20")
```

#### Check LLM traces (for AI feature PRs)
```
exec(query: "llm-traces-list", ...)
exec(query: "llm-trace", trace_id: "...")
```
Look for: correct model, expected prompt structure, token usage in acceptable range, no unexpected errors.

#### Check error tracking
```
exec(tool: "error-tracking", ...)
```
Look for new exceptions introduced after the deploy or in staging.

#### Check feature flags
```
exec(tool: "feature-flag", ...)
```
Confirm the flag exists, is correctly scoped, and is enabled/disabled as expected.

#### Check funnels or retention if the PR touches a user flow
```
exec(query: "funnel", ...)
exec(query: "retention", ...)
```

### 4. Cross-reference spec against implementation

After loading both the Notion spec and the diff, explicitly check:
- Each acceptance criterion from the spec → does the diff cover it?
- Any edge cases mentioned in the spec → are they handled?
- Events the spec says should fire → do they appear in PostHog after testing?

### 5. Report findings

Structure your report as:

```
## PR Review: <title>

### Product context (from Notion)
- <what the feature does>
- <acceptance criteria>

### Technical summary (from diff)
- Files changed: ...
- Key changes: ...
- CI: pass/fail

### PostHog verification
- [ ] Event `<name>` firing: yes/no
- [ ] LLM trace looks correct: yes/no
- [ ] No new errors in error tracking: yes/no
- [ ] Feature flag correctly configured: yes/no

### Gaps / concerns
- <anything not covered or not matching the spec>
```

---

## When Manually Testing a Feature Alongside the Dev

If you're in a session while a dev is manually testing, you can:

1. **Watch for PostHog events in near real-time** using `execute-sql` with a `now() - INTERVAL 5 MINUTE` window to see events from the current test session.
2. **Pull the latest LLM trace** to inspect prompt structure and model response while the dev is in the UI.
3. **Check error tracking** after each test step to catch silent failures.
4. **Read the Notion spec** to call out untested paths while the dev still has the feature open.

---

## Repo Scope

MCP tools in this session are restricted to `zelibot/.github`. For changes to application code, work in the relevant Zeligate-ai repo.

---

## PR Template Reference

The canonical PR template lives at `.github/pull_request_template.md`. When creating PRs from Claude Code sessions, populate every section — especially the Notion ref link and the PostHog checklist — so future review sessions have enough context to run this workflow without asking follow-up questions.
