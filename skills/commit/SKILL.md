---
name: commit
description: Stage, commit, and optionally push changes with conventional commit format. Use after completing a task.
disable-model-invocation: true
argument-hint: "[optional message]"
---

# Commit Changes

## Workflow

### 1. Review Changes

```bash
git status
git diff --staged
git diff
```

### 2. Stage Files

Stage specific files (never `git add .` or `git add -A`):

```bash
git add <specific-files>
```

### 3. Create Conventional Commit

Format: `type(scope): description`

Types: `feat`, `fix`, `chore`, `refactor`, `docs`, `test`, `style`, `perf`

```bash
git commit -m "$(cat <<'EOF'
feat(orders): add position size calculator
EOF
)"
```

### 4. Push (if requested)

```bash
git push
```

## Rules

- **Conventional commits** enforced
- Scope should be the module/feature name
- Keep the first line under 72 characters
- Add body for complex changes
- Do NOT include `Co-Authored-By` trailer — user is sole author
- Never commit `.env`, credentials, or secrets
- Never use `--no-verify` unless explicitly asked
