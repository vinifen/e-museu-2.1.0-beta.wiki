## Types of Changes

Commit types with emojis to indicate the purpose of a change in commits, pull requests, or version control history, making it easier to understand the context of each update at a glance.

**Types:**

- ✨ feat: - A new feature or functionality added to the project.
- 🔧 fix: - A bug fix or error correction in the codebase.
- 🎨 style: - Code style changes (formatting, indentation, spacing) with no logic impact.
- 📖 docs: - Documentation updates (README, comments, guides, API docs).
- ♻️ refactor: - Code restructuring or cleanup without changing behavior.
- 🚀 perf: - Code change that improves performance.
- ⚙️ chore: - Maintenance tasks (dependencies, configs, CI/CD, build scripts).
- 🏗️ infra: - Infrastructure or environment changes (servers, Docker, pipelines).
- 🧪 test: - Adding or updating tests to improve coverage and reliability.
- 📈 enhancement: - Incremental improvements to existing functionality (not a new feature).
- 🚧 wip: - A temporary commit marking work in progress, not ready for merge.
- 🔖 release: - Preparation for a new release, including version bump and changelog update.
- 🔥 hotfix: - An urgent fix, usually applied directly to production; must update version.

## Commits

Commits must always be written in English and begin with the task emoji, followed by a space, a colon (:), another space, and a short lowercase message.

**Example:**
```commit_example
git commit -m "✨ feat: example for a feature commit"
```


## Pull Requests

HOTFIX and RELEASE pull requests must include the version that will be updated in the commit message.  
Pull requests to the MAIN branch must always be done as a normal pull request, without squash or rebase.
Pull request to DEVELOP branch generally should be squash.

**Title Example:**

```pr_title_example
✨ feat: example for a feature pull request
```

**Template:**


```PULL_REQUEST_TEMPLATE.md
# 🔖_Pull_Request_Title

### Related Issue: #ISSUE_NUMBER
<!-- Use: "Related Issue: N/A" if no issue -->

## 🔄 Change Overview

### ✨ Summary of changes:
<!-- Briefly describe what was done and why, preferably in bullet points -->
- nothing_to_say

### 🛠 Type of change:
<!-- Select one or two that apply -->
- **TYPE**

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
## Issues

Issues are used to request a task and to report problems or bugs that may exist.

We have two types of issues, one to request tasks and another to report errors/bugs/any problem.

**Task Development Title Example:**

```task_development_title_example
[TASK: FEAT] Add new user functionality
``` 

**Task Development Template (1_development_task.md):**

```1_development_task.md
---
name: "🛠️ Development Task"
about: "Template for requesting a development task, feature, improvement, fix, etc."
title: "[task: type] "
labels: ["task"]
assignees: ["dxf"]
---

# 🛠️ Issue_Title

### ✨ Description / Context:
<!-- Any details, context, or notes to help understand the work -->
- nothing_to_say

### 🛠 Type of task:
<!-- Select one or two that apply -->
- **feat**

### 🛠 Implementation / Steps:
<!-- For bugs: steps to reproduce; for features/refactors: hints or guidance -->
- nothing_to_say

### ⏳ Estimated Time:
- **X HOURS** (approximate)

### 📝 Additional Notes:
- N/A

### 🔗 Related: 
<!-- List other issues or PRs that are dependencies of this task -->
- N/A
```

**Bug Title Example:**

``` bug_title_example
[BUG] Add new user functionality
``` 

**Bug Template (2_bug_report.md):**

```2_bug_report.md
---
name: "🐛 Bug Report"
about: "Template for reporting problems or bugs found"
title: "[bug] "
labels: ["bug"]
assignees: ["dxf"]
---

# 🐛 Issue_Title

### ✨ Description / Context:
<!-- A clear and concise description of what the bug is -->
- nothing_to_say

### 🛠 Steps to Reproduce:
<!-- Steps to reproduce the behavior -->
- nothing_to_say

### ✅ Expected Behavior:
<!-- A clear and concise description of what you expected to happen -->
- nothing_to_say

### ❌ Actual Behavior:
<!-- A clear and concise description of what actually happened -->
- nothing_to_say

### 🌍 Environment:
<!-- Please complete the following information -->
- **OS**: [e.g. Windows, macOS, Linux, or N/A if not applicable]
- **Browser**: [e.g. Chrome, Safari, Firefox, or N/A if not applicable]
- **Version**: [e.g. 22, or N/A if unknown]

### 📝 Additional Notes:
- N/A

### 🔗 Related: 
<!-- List other issues or PRs that are dependencies of this task -->
- N/A
```

**Suggestion Title:**

```suggestion_title:
[SUGGESTION] A suggestion example
```

**Suggestion Template:**

```3_suggestion.md
---
name: "💡 Suggestion"
about: "Template for sharing ideas or suggestions for improvement"
title: "[suggestion] "
labels: ["suggestion"]
assignees: []
---

# 💡 Issue_Title

### ✨ Description / Context:
<!-- Any details, context, or notes to help understand the suggestion -->
- nothing_to_say

### 🎯 Why is this useful:
<!-- Explain why this would be helpful or beneficial -->
- nothing_to_say

### 📝 Additional Notes:
- N/A

### 🔗 Related: 
<!-- List other issues or PRs that are dependencies of this task -->
- N/A
```
**Config Template:**

```config.yml
blank_issues_enabled: false
contact_links:
  - name: 📚 Documentation
    url: https://github.com/vinifen/issue-test/wiki
    about: Check the documentation for help
```

## Branches

**Branches Rules:**
- There are two permanent branches: MAIN (production) and DEVELOP.
- All branches (except HOTFIX) must be created from DEVELOP or another related branch.
- DEVELOP must always be up to date with MAIN (production) and may stay ahead, since new features are developed there.

**Working branches (created from DEVELOP or a related branch):**
- Must include: developer’s @, task type, issue number (if applicable), and a short descriptive name.
- Format: ``@developer/task-type-issue/short-name``
- Should be deleted after merging when the developer is comfortable.

**RELEASE and HOTFIX branches:**
- Do not require the developer’s @.
- Must include: task type, issue number, branch name, and the version being released.
- Should be deleted after merging when the developer is comfortable.

**Workflow:**

![gitflow](https://res.cloudinary.com/dqafdlj0c/image/upload/v1756429136/gitflow-e-museu_glhfyg.png)

**Examples:**

```branch
git checkout main
```

```branch
git checkout -b hotfix/1/fix-example-v1.1
```

```branch
git checkout -b release/1/v1.2
```

```branch
git checkout develop
```

```branch
git checkout -b @vinifen/feat/2/create-example
```

```branch
git checkout -b @vinifen/fix/3/fix-example
```




