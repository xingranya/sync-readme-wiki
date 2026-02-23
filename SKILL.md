---
name: sync-readme-wiki
description: Sync README.md and wiki documentation from concrete code changes or a specific git commit hash. Use when asked to update README/wiki, write changelog entries from commits, sync docs with recent changes, or document feature commits. Apply this skill for commit-driven documentation updates, wiki navigation/index synchronization, and API doc alignment.
---

# Sync README Wiki

## Inputs

- Require at least one scope source: commit hash/range, explicit changed file list, or concrete feature list.
- Ask for missing scope only when required to avoid documenting the wrong change.

## Workflow

### 1. Inspect change scope

- Run `git show --name-only --stat <commit>` for a single commit.
- Run `git diff --name-only <base>..<head>` for a commit range.
- Stop searching after affected modules and behaviors are clear.

### 2. Map changes to documentation targets

- Always evaluate `README.md`.
- For wiki-style docs, evaluate:
  - changelog entry pages under `wiki/`
  - changelog index page under `wiki/`
  - `wiki/Home.md`
  - `wiki/_Sidebar.md`
  - API docs under `wiki/**`
- Edit only files tied to actual code changes.

### 3. Preserve project style

- Reuse existing heading levels, tables, link format, and tone.
- Keep edits scoped to real changes from commit history.
- Avoid rewriting unrelated sections.

### 4. Implement documentation updates

- Update README feature/API sections when behavior or endpoints changed.
- Add a dated changelog page for notable features or architecture updates.
- Sync wiki index/navigation links:
  - changelog index page
  - `wiki/Home.md`
  - `wiki/_Sidebar.md`
- Sync API docs when request/response/route behavior changed:
  - Endpoint path and method
  - Required fields and optional fields
  - Response schema and status codes
  - Special behaviors (partial success, async trigger, limits)

### 5. Validate consistency

- Verify every new wiki page is reachable from index or sidebar.
- Verify endpoint names and field names match code/OpenAPI.
- Verify no duplicate "recent update" links.
- Verify no dead relative links introduced by new files.

### 6. Report outcome

- List changed doc files with one-line purpose each.
- State assumptions clearly (for example, chosen doc tree when multiple trees exist).
- Mention skipped areas if code changed but docs were intentionally not updated.

## Fast Checklist

- [ ] Change scope captured
- [ ] README synchronized
- [ ] Changelog page added or updated
- [ ] Wiki index/home/sidebar synchronized
- [ ] API docs synchronized when API changed
- [ ] Link and naming consistency verified

## Guardrails

- Do not run app servers or long-running runtime tasks for documentation-only requests.
- Do not document behavior not present in code.
- Do not revert unrelated working tree changes.
