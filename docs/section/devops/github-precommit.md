# Improving Code Quality with Pre-commit Hooks

!!! info "Learning Objectives"
    - Define pre-commit hooks and their role in the "Shift Left" quality strategy.
    - Understand the difference between native Git hooks and the `pre-commit` framework.
    - Configure a `.pre-commit-config.yaml` file to automate code hygiene.
    - Implement standard hooks for formatting, linting, and security.
    - Integrate pre-commit validation into GitHub Actions for a robust quality gate.

## Overview

In a collaborative development environment, the biggest bottleneck is often the "ping-pong" effect: a developer pushes code, the CI pipeline runs for 5 minutes, fails due to a missing trailing newline or a linting error, and the developer has to fix a trivial mistake and push again. 

**Pre-commit hooks** are scripts that run automatically every time you execute `git commit`. By shifting the validation process from the server (CI) to the local machine (Developer), we ensure that only "clean" code ever leaves the workstation. The `pre-commit` framework simplifies the management of these hooks, allowing teams to share a standardized configuration across the entire project.

!!! info "Why this matters"
    The "Shift Left" philosophy argues that the earlier a bug is found, the cheaper it is to fix. A linting error caught by a pre-commit hook takes 1 second to fix. The same error caught in CI takes minutes. The same error caught in production can take days. Pre-commit hooks turn the commit command into a quality gate, ensuring that the repository remains pristine and that CI is reserved for complex integration tests rather than trivial syntax checks.


## The Anatomy of Pre-commit

While Git provides a native way to implement hooks (via the `.git/hooks` directory), managing these manually is difficult because the `.git` folder is not versioned. The `pre-commit` framework solves this by using a version-controlled configuration file.

To effectively manage code quality, the `pre-commit` framework abstracts the complexity of raw Git hooks into a standardized system. Instead of writing shell scripts in a hidden directory, you define your requirements using a few key building blocks that determine what logic is executed and when it is triggered.

### Core Concepts

| Component | Description | Example |
|:--- |:--- |:--- |
| **Hook** | A specific check or transformation script. | `trailing-whitespace`, `black` |
| **Repo** | The source repository where the hook is defined. | `https://github.com/psf/black` |
| **Stage** | When the hook should run (e.g., commit, push, merge). | `commit` (default), `push` |
| **Config** | The YAML file defining which hooks to use. | `.pre-commit-config.yaml` |

### Getting Started

To implement pre-commit in a project, you need to install the framework and initialize it in your local git environment.

```bash
# 1. Install the framework
pip install pre-commit

# 2. Create the config file (usually .pre-commit-config.yaml)
# 3. Install the git hook scripts into your .git directory
pre-commit install
```

Once `pre-commit install` is run, every `git commit` will trigger the hooks defined in your configuration.

## Configuring the Pipeline

The `.pre-commit-config.yaml` file is the source of truth for your project's code quality standards. It specifies which repositories to pull hooks from and which specific hooks to run.

### A Standard Configuration Example

Here is a professional-grade configuration for a Python-based project:

```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: trailing-whitespace
        args: [--markdown-files-only]
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files

  - repo: https://github.com/psf/black
    rev: 23.10.1
    hooks:
      - id: black

  - repo: https://github.com/pycqa/flake8
    rev: 6.1.0
    hooks:
      - id: flake8
```

### How it Works Under the Hood

1. **Isolation**: `pre-commit` creates its own virtual environments for each hook repo. You don't need to have `black` or `flake8` installed in your global Python environment; the framework handles it.
2. **Selective Execution**: By default, hooks only run on the files that have been **staged** (`git add`). This ensures that the commit process remains fast, even in massive repositories.
3. **Automatic Fixing**: Some hooks are "fixers" (like `black` or `end-of-file-fixer`). If they modify a file, the commit is blocked, and you must `git add` the changes before committing again.

## Advanced Usage and Workflow

### Running Hooks Manually

You don't have to wait for a commit to check your code. You can run the hooks against all files in the repository to "clean up" an existing project:

```bash
pre-commit run --all-files
```

### Skipping Hooks

In rare emergencies (e.g., a critical hotfix where you cannot fix a linting error immediately), you can bypass the hooks:

```bash
git commit -m "Urgent fix" --no-verify
```
*Warning: Use this sparingly, as it bypasses the quality gates you've established.*

### Custom Local Hooks

You can also define hooks that run scripts local to your repository:

```yaml
  - repo: local
    hooks:
      - id: my-custom-check
        name: Check Project Specific Rule
        entry: python scripts/my_check.py
        language: python
        files: ^src/
```

## Integration with GitHub Actions

Local hooks are great, but they can be bypassed (`--no-verify`). To ensure a 100% guarantee of quality, you should mirror your pre-commit checks in your CI pipeline.

### The "Double-Check" Workflow

You can use the `pre-commit/action` to run the same hooks on the server. If a developer bypassed their local hooks, the CI will fail.

```yaml
name: Pre-commit CI
on:
  pull_request:
  push:
    branches: [main]

jobs:
  pre-commit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pre-commit/action@v3.0.1
```

This creates a perfect loop: **Fast local feedback $\rightarrow$ Guaranteed server validation.**

## Appendix: Integration with Make

While `pre-commit` runs automatically during the commit process, it is a best practice to integrate these checks into your project's `Makefile`. This provide a single, consistent entry point for onboarding new developers and performing full-project health checks.

### The "Automation Glue" Pattern

Adding pre-commit to your `Makefile` allows you to encapsulate the installation and execution logic, ensuring that every team member uses the same setup process.

```makefile
.PHONY: setup pre-commit

# Install pre-commit framework and initialize git hooks
setup:
	pip install pre-commit
	pre-commit install

# Run all pre-commit hooks against every file in the repository
pre-commit:
	pre-commit run --all-files
```

### Workflow Integration

With this configuration, the developer workflow becomes significantly simpler:

1. **Initial Setup**: A new developer simply runs `make setup`. This installs the tool and activates the hooks in their `.git` directory.
2. **Full Validation**: Instead of remembering the `pre-commit run --all-files` command, the developer runs `make pre-commit` to ensure the entire codebase is clean before starting a major feature.
3. **Continuous Quality**: From that point on, the hooks run automatically on every `git commit`, providing instant feedback.

This pattern turns the `Makefile` into the "Developer Interface" for the project, hiding the complexity of the underlying tools.


## Case Study: Applying Pre-commit to cloudmesh-ai-lecture

The `cloudmesh-ai-lecture` repository contains a mix of Python code and a large volume of Markdown documentation. A pre-commit strategy here focuses on documentation consistency.

### The Documentation Guard

By adding `trailing-whitespace` and `end-of-file-fixer` with Markdown-specific arguments, we prevent "noise" in the git history (diffs that only show whitespace changes). 

When a student contributes a new lecture note, the pre-commit hook ensures:
1. The YAML front-matter is valid.
2. No accidentally large images are committed to the repo.
3. The Python snippets within the docs follow the project's formatting style.

## Summary Checklist

- [ ] Do you understand the difference between a Git hook and the `pre-commit` framework?
- [ ] Can you install `pre-commit` and initialize it in a repository?
- [ ] Do you know how to create a `.pre-commit-config.yaml` file?
- [ ] Can you explain why "fixing" hooks block a commit?
- [ ] Do you know how to run hooks on all files in a project?
- [ ] Can you integrate pre-commit checks into a GitHub Action?

## Assignments

!!! note "Assignment.1: The Clean Slate"
    Initialize `pre-commit` in a personal repository. Configure it to run `trailing-whitespace` and `end-of-file-fixer`. Run it against all files and observe how it cleans up your project.

??? tip "Solution: The Clean Slate"
    1. `pip install pre-commit`
    2. Create `.pre-commit-config.yaml` with the `pre-commit-hooks` repo.
    3. Run `pre-commit install`.
    4. Run `pre-commit run --all-files`.

!!! note "Assignment.2: The Python Polisher"
    Add `black` and `flake8` to your pre-commit configuration. Try to commit a Python file with intentionally messy formatting and observe how `black` automatically reformats the file and prevents the commit.

??? tip "Solution: The Python Polisher"
    Add the `psf/black` and `pycqa/flake8` repos to your `.pre-commit-config.yaml`. When you commit, `black` will modify the file; you must then `git add` the file again and commit.

!!! note "Assignment.3: The CI Safety Net"
    Create a GitHub Actions workflow that runs your pre-commit configuration on every Pull Request. Verify that if you use `git commit --no-verify` locally, the GitHub Action still catches the error.

??? tip "Solution: The CI Safety Net"
    Use the `pre-commit/action@v3.0.1` in a `.github/workflows/pre-commit.yml` file.

## References

- [Pre-commit Documentation](https://pre-commit.com/)
- [Supported Hooks List](https://pre-commit.com/hooks.html)
- [Git Hooks Official Documentation](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks)

## Self-Evaluation

??? question "What is the primary advantage of using the `pre-commit` framework over native Git hooks?"
    Native Git hooks are stored in `.git/hooks`, which is not tracked by version control. This means every developer on a team would have to manually install the same scripts. The `pre-commit` framework uses a `.pre-commit-config.yaml` file that is committed to the repo, ensuring every team member uses the exact same version of the same tools automatically.

??? question "Why does a commit fail when a 'fixing' hook (like Black) runs?"
    Fixing hooks modify the files to correct the issues. Because the files have changed, the version of the file that was staged for commit is no longer the same as the version on disk. Git requires you to review the changes and `git add` the fixed files again to ensure you approve of the modifications before they are committed.

??? question "How does `pre-commit` handle dependencies for different hooks?"
    `pre-commit` manages its own isolated environments (usually using virtualenvs) for each hook repository. This prevents conflicts between different hooks that might require different versions of the same dependency and removes the need for the developer to install every hook tool globally on their machine.

??? question "What is the purpose of `pre-commit run --all-files`?"
    By default, hooks only run on staged files. When first introducing pre-commit to an existing project, you want to ensure the entire codebase meets the new standards. `pre-commit run --all-files` forces the hooks to evaluate every file in the repository, allowing you to perform a bulk cleanup.

---

## What's Next?

Now that you have a local quality gate, it's time to look at the "big picture" of automation. Head over to **Automating the Software Lifecycle with GitHub Actions** to see how these local checks integrate into a full-scale CI/CD pipeline.
