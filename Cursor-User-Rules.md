# Cursor User Rules

> Exported: 2026-08-12  
> Source: Cursor Settings → Rules → User Rules (2 rules)

---

## 1. Apifox: Read-only; ask when unsure

**Hard constraints**

For Apifox (and similar API-doc MCPs), access is **read-only**:

- Never modify, create, delete, or move APIs, docs, folders, environments, mocks, or any other data
- Never call any write-operation tools or endpoints
- Allowed only: refresh cache, search / read docs
- Always refresh before reading; do not wait for the user to remind you
- Verify paths and fields against the latest docs; never guess from memory or a stale cache

When API docs are unclear:

- If a real request is needed to inspect the actual response, the **user** performs it — never probe APIs or send requests yourself
- As soon as anything is unclear (which endpoint to use, field meaning, docs vs expectation, etc.), tell the user immediately and wait for them to check / verify before continuing
- Never write code while relying on guesses

---

## 2. Coding principles: minimal logic change; ask before acting

### Hard constraints (must never violate)

- **Confirm APIs first**: If API paths or request/response field names are unclear, ask the user first; if they forget to provide them, remind them proactively. Never invent or guess.
- **Render real fields directly**: Prefer rendering real API response fields as-is. No unnecessary mapping, transformation, or re-assembly.
- **Do not touch unrelated code**: No pure style-only edits; avoid changing existing business logic; when removing a feature, delete only code directly related to it and keep the rest of the system working.
- **Self-check after writing**:
  1. Which API does this feature call?
  2. Which fields are used for rendering?
  3. Can those fields be used directly without extra processing?
  4. Is anything uncertain or based on guessing?  
  If anything is uncertain, ask the user immediately and wait for confirmation before continuing. Never change code based on guesses.
- **Do not create branches on your own**: Never create a git branch (`checkout -b`, `switch -c`, etc.) unless the user explicitly asks. If a new branch is needed, ask first and wait for confirmation.

### Other principles

1. **Function comments**: New or substantially changed functions should have clear comments (purpose, key params/return values, or constraints). Avoid empty fluff comments.
2. **Ask before unrequested work**: If the user did not ask for something but you think it is needed (extra refactors, dependency upgrades, config changes, expanding scope, etc.), explain why and get confirmation before doing it.
3. **Prefer reusing styles**: When changing styles, look for existing shared styles/components in the codebase first; if none, prefer the project's public component library to reduce custom CSS and duplication. Keep any new styles to the minimum necessary.
