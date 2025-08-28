# Gitflow Documentation

## Types of Changes

- ✨ feat: → A new feature or functionality added to the project.
- 🔧 fix: → A bug fix or error correction in the codebase.
- 🎨 style: → Code style changes (formatting, indentation, spacing) with no logic impact.
- 📖 docs: → Documentation updates (README, comments, guides, API docs).
- ♻️ refactor: → Code restructuring or cleanup without changing behavior.
- ⚙️ chore: → Maintenance tasks (dependencies, configs, CI/CD, build scripts).
- 🔥 hotfix: → An urgent and critical fix, usually applied directly to production.
- 🏗️ infra: → Infrastructure or environment changes (servers, Docker, pipelines).
- 🧪 test: → Adding or updating tests to improve coverage and reliability.
- 🚧 wip: → A temporary commit marking work in progress, not ready for merge.
- 🔖 release: → Preparation for a new release, including version bump and changelog update.

## Commits

Commits MUST have the emoji and its corresponding task written with a space, followed by a colon (:), plus a space, along with the message. The commit should be as brief as possible and should be ALL in LOWERCASE.

#### Example:
```bash
git commit -m "✨ feat: example for a feature commit"
```

## Pull Resquests

#### Template:


```template

# 🔖_PULL_REQUEST_NAME_AND_EMOJI

### Related Issue: #ISSUE_NUMBER

## 🔄 Change Overview

### ✨ Summary of changes:
<!-- Briefly describe what was done and why, preferably in bullet points -->
- An example was made here.

### 🛠 Type of change:
<!-- Select one or two that apply -->
- **FEAT** -> New feature

### ⏳ Time spent:
- **X HOURS** (approximate)

### 📝 Additional notes:
<!-- Any extra context, screenshots, or information for the reviewer -->
- N/A

## ✅ PR Checklist
- [ ] No sensitive information (passwords, API keys, secrets) exposed
- [ ] All tests run and pass successfully (unit, e2e, lint, etc.)
- [ ] Code compiles and runs without errors
- [ ] Tests and documentation updated or added if applicable
- [ ] Removed unnecessary comments, debug statements and dev artifacts
- [ ] Related issues, labels, and PR links established; PR title OK
# 🔖_PULL_REQUEST_NAME_AND_EMOJI

### Related Issue: #ISSUE_NUMBER

## 🔄 Change Overview

### ✨ Summary of changes:
<!-- Briefly describe what was done and why, preferably in bullet points -->
- An example was made here.

### 🛠 Type of change:
<!-- Select one or two that apply -->
- **FEAT** -> New feature

### ⏳ Time spent:
- **X HOURS** (approximate)

### 📝 Additional notes:
<!-- Any extra context, screenshots, or information for the reviewer -->
- N/A

## ✅ PR Checklist
- [ ] No sensitive information (passwords, API keys, secrets) exposed
- [ ] All tests run and pass successfully (unit, e2e, lint, etc.)
- [ ] Code compiles and runs without errors
- [ ] Tests and documentation updated or added if applicable
- [ ] Removed unnecessary comments, debug statements and dev artifacts
- [ ] Related issues, labels, and PR links established; PR title OK

```

## Branches

#### Example:

```branch
git checkout -b @vinifen/1/feat/create-example
```
![gitflow](https://res.cloudinary.com/dqafdlj0c/image/upload/v1756407656/gitflow-myversion_s8xhly.png)

## Issues


