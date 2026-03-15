---
name: create-pr
description: Create a GitHub PR with optional ticket linking. Use after committing and pushing changes.
disable-model-invocation: true
argument-hint: "[TICKET-ID]"
---

# Create Pull Request

## Usage

`/create-pr` or `/create-pr PROJ-1234` (with ticket ID)

## Workflow

### 1. Gather Context

```bash
git log --oneline main..HEAD
git diff --stat main..HEAD
git branch --show-current
```

### 2. Extract Ticket (if provided)

- From argument: ticket ID
- From branch name: extract ticket ID pattern
- If no ticket found, create PR without ticket link

### 3. Push Current Branch

```bash
git push -u origin $(git branch --show-current)
```

### 4. Create Draft PR

```bash
gh pr create --draft --title "feat(scope): description" --body "$(cat <<'EOF'
## Summary
- Brief description of changes

## Ticket
Closes TICKET-ID

## Test Plan
- [ ] Manual testing steps
- [ ] Lint/type checks pass
EOF
)"
```

### 5. Return PR URL

Print the PR URL so the user can review it.

## Rules

- PR title follows conventional commit format: `type(scope): description`
- Always create as **draft** PR
- Always include Summary, ticket link (if available), and Test Plan
- Do NOT include `Co-Authored-By` trailer — user is sole author
- Push before creating PR
- Never force-push to main/master
