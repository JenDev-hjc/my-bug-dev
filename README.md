# my-bug-dev

`my-bug-dev` is a Codex skill for bug diagnosis before repair.

It is designed for fullstack bug work where the user wants:

- screenshots, API responses, and bug context collected first
- a plain Chinese explanation that is easy to understand
- no code changes until the user explicitly confirms the diagnosis
- the smallest repair after confirmation

## Usage

Example prompt:

```text
用 my-bug-dev 查这个 bug，先别修，只文字告诉我原因。
```

The skill asks for missing bug materials, investigates the likely cause, explains the issue simply, and waits for confirmation before editing code.

## Files

- `SKILL.md`: main skill instructions
- `agents/openai.yaml`: Codex app UI metadata

