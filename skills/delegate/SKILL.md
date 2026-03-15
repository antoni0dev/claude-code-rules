---
name: delegate
description: Create a delegation-ready plan that can be executed by a faster, less capable AI model.
---

# Delegate

Create a plan executable by a less capable model.

## Requirements

1. **Numbered steps** — each step = one atomic action
2. **Exact file paths** — workspace-relative
3. **Full code snippets** — actual code, not descriptions
4. **Find/Replace blocks** — exact lines to find and replace
5. **No ambiguity** — pick one approach, provide full implementation

## Format

```
## Step 1: Create component
Create `src/modules/trading/components/new-component.tsx`:
\`\`\`tsx
export const NewComponent = () => <div>Hello</div>
\`\`\`

## Step 2: Wire up
In `src/modules/trading/components/main.tsx`, find:
\`\`\`tsx
<Chart />
\`\`\`
Replace with:
\`\`\`tsx
<Chart />
<NewComponent />
\`\`\`
```

## Avoid

- "Add appropriate styling" → show actual styles
- "Handle edge cases" → show exact logic
- "Similar to X" → provide full code
- "Update imports as needed" → show exact imports
