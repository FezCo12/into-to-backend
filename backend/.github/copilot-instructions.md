## Purpose

This file helps AI coding agents be immediately productive in this repository by summarizing the discovered project surface, giving precise steps for exploration, and listing repository-specific editing rules. Keep the guidance short and actionable.

## Repo snapshot (what I found)

- Only file discovered on initial scan: `backend/README.md` (contains: "this is a readme test file for backend testing").
- No existing `.github/copilot-instructions.md`, agent/Claude rules, or cursor/windsurf/clinerules were found during the scan.

If you see other manifests or source files later, update this guidance to reference them explicitly.

## Quick actions (what to do first)

1. Locate language/build manifests to determine the stack: look for `package.json`, `pyproject.toml`, `requirements.txt`, `Pipfile`, `go.mod`, `pom.xml`, `build.gradle`, etc.
2. If manifests exist, infer build/test commands from them and prefer running the project's test command. If none exist, ask the user before adding new language-specific code.
3. When making edits, keep changes minimal and include a short PR description explaining why the change is safe in this small repo.

Example PowerShell discovery commands (run locally before making assumptions):

```powershell
Get-ChildItem -Path . -Recurse -Include package.json,pyproject.toml,requirements.txt,Pipfile,go.mod,pom.xml,build.gradle
```

## Editing rules for AI agents (project-specific)

- Do not assume a language or framework when there is no manifest; ask the user instead.
- Keep README edits explanatory and minimal: reference files you actually changed.
- When creating new files under `.github/`, add a one-line comment at the top explaining why the file was added.
- If merging with an existing `.github/copilot-instructions.md`, preserve any project-specific wording and only add or adjust sections that are discoverable from the repository.

## Patterns & examples from this repo

- Example file: `backend/README.md` — currently a placeholder. Use any changes you make to expand this file with explicit build/run/test instructions discovered in the repo.

## When to ask the user

- If there is ambiguity about the project's language, test command, or desired runtime.
- If you plan to add non-trivial scaffolding (new service, framework wiring, CI workflows).

## PR and commit guidance

- Commit message style: short imperative summary (e.g. "docs: add copilot guidance"), followed by one-line ticket/issue reference if available.
- PR title: concise description + area tag (e.g. "chore(ci): add copilot instructions").

## Minimal checklist for reviewers

1. Confirm the change matches detected manifests and scripts.
2. Verify no assumptions about stack were introduced without a manifest or user confirmation.

---
If anything here is unclear or you'd like the instructions to reflect additional files (for example, a web service or DB config), tell me which files to inspect and I'll update this guidance.
