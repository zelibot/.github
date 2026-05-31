# Changelog

## Ref
- Notion spec: {Insert Notion page URL}
- Related issue / ticket: {Insert link}

---

## What
- {Describe what changed from a user-facing perspective. What can users now do, or what was broken and is now fixed?}

## Why
- {Why is this change needed? Link to product decision or user problem.}

## Technical approach
- {Brief summary of the implementation strategy — key files/modules touched, architectural decisions made, trade-offs.}

## Notes / edge cases
- {Anything reviewers or testers should know: known limitations, deferred work, dependencies on other PRs, rollback plan.}

---

## Test plan

### Manual testing steps
- [ ] {Step 1: Navigate to / trigger the feature}
- [ ] {Step 2: Verify expected behaviour}
- [ ] {Step 3: Test edge case / error path}

### Automated tests
- [ ] Unit tests pass locally
- [ ] Integration tests pass locally
- [ ] CI green on this PR

---

## PostHog verification checklist
> Claude can run these checks using the PostHog MCP against Zeligate Staging while you manually test.

- [ ] Event `{event_name}` fires on the happy path
- [ ] Event `{event_name}` does **not** fire on the error/cancelled path
- [ ] LLM trace (if AI feature): correct model, expected prompt shape, token count in range
- [ ] No new exceptions in error tracking after deploy to staging
- [ ] Feature flag `{flag_name}` (if applicable): correctly scoped and toggled

---

## Deploy notes
- Feature flag required: yes / no — `{flag_name}`
- Migration required: yes / no
- Rollback procedure: {describe if non-trivial}
