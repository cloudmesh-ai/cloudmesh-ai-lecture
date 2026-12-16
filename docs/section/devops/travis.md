# Testing and CI with Travis CI

!!! info "Learning Objectives"
    - Define Travis CI and its historical role in the open-source ecosystem.
    - Implement a `.travis.yml` configuration file from scratch.
    - Master the lifecycle of a build: `install` $\rightarrow$ `env` $\rightarrow$ `script`.
    - Implement a build matrix to test across multiple environments.
    - Compare Travis CI with modern native alternatives like GitHub Actions.

## Overview

Travis CI is a hosted continuous integration service that became the industry standard for the open-source community for over a decade. By providing a free tier for public repositories and deep integration with GitHub, Travis CI enabled thousands of projects to implement automated testing without needing to maintain their own build servers.

!!! info "Why this matters"
    Travis CI popularized the **"Configuration as Code"** philosophy. Before Travis, CI was often configured via complex web UIs that were hidden from the project's version control. Travis introduced the `.travis.yml` file—a transparent, version-controlled document that defines the build environment. This meant that when a contributor forked a project, they didn't just get the code; they got the entire testing infrastructure, making the build process reproducible and auditable.

## Infrastructure: Where does Travis CI actually run?

A common point of confusion for beginners is the relationship between GitHub and Travis CI. Unlike GitHub Actions, which is a native feature of the GitHub platform, Travis CI is a **separate third-party service**.

### The Webhook Mechanism

Travis CI does not live "inside" GitHub. Instead, they communicate via **Webhooks**. 

1. **The Event**: You perform a `git push` to your GitHub repository.
2. **The Notification**: GitHub sends an HTTP POST request (a "Webhook") to Travis CI's servers, saying: *"The repository 'cloudmesh-ai-lecture' just received a new commit."*
3. **The Execution**: Travis CI receives this notification, spins up a fresh Virtual Machine (VM) in its own cloud, clones your code, and executes the instructions found in your `.travis.yml`.

### The "Local Execution" Problem

One of the biggest challenges with Travis CI is that **you cannot run a `.travis.yml` file locally**. There is no "travis-local" command that perfectly replicates the cloud environment on your laptop.

This creates a "Trial and Error" loop:
$\text{Edit YAML} \rightarrow \text{Push to GitHub} \rightarrow \text{Wait for Travis} \rightarrow \text{Fail} \rightarrow \text{Repeat}$

### The Professional Solution: The Makefile Bridge

To avoid the slow "Push-and-Pray" cycle, professional DevOps engineers use the **Makefile Pattern**. Instead of putting complex shell scripts directly in the `.travis.yml` file, they move the logic into a `Makefile`.

*   **Local**: You run `make test`.
*   **Travis**: The `.travis.yml` simply calls `script: - make test`.

By doing this, you ensure that the code being tested in the cloud is identical to the code you just tested on your machine, effectively simulating the CI environment locally.

## The Anatomy of `.travis.yml`

A Travis configuration is a YAML file located at the root of the repository. It acts as a set of instructions for the Travis virtual machine.

### A Minimal Example

For a simple Python project, a basic configuration might look like this:

```yaml
language: python
python:
  - "3.10"
  - "3.11"

script:
  - pip install -r requirements.txt
  - pytest
```

### Detailed Breakdown of the Build Lifecycle

Travis executes builds in a specific sequence of phases:

| Phase | Purpose | Example Usage |
|:--- |:--- |:--- |
| **Environment Setup** | Defines the OS, language, and version. | `language: python`, `dist: jammy` |
| **Install Phase** | Prepares the system (system libs, OS updates). | `apt-get install -y pandoc` |
| **Env Phase** | Sets environment variables for the build. | `env: PATH_TO_BIN: /usr/local/bin` |
| **Script Phase** | The core test execution. Fail/Pass is decided here. | `make test` or `pytest` |
| **After-Success** | Cleanup or deployment after a passing build. | `npm publish` or `git push` |

### Advanced Pattern: The Build Matrix

One of Travis CI's most powerful features is the **Build Matrix**. Instead of writing separate configurations for every version, you define a list, and Travis spawns a separate VM for every combination.

```yaml
language: python
python:
  - "3.8"
  - "3.9"
  - "3.10"
dist:
  - xenial
  - bionic
  - jammy
```
*In this example, Travis will run $3 \times 3 = 9$ independent builds to ensure the code works across different Python versions and Ubuntu distributions.*

## Travis CI vs. GitHub Actions

With the arrival of GitHub Actions (GHA), many projects have migrated. Understanding the trade-offs is key to choosing the right tool.

| Feature | Travis CI | GitHub Actions |
|:--- |:--- |:--- |
| **Integration** | Third-party (requires OAuth/Account) | Native (built into GitHub) |
| **Configuration** | Single `.travis.yml` | Multiple `.github/workflows/*.yml` |
| **Event Triggers** | Primarily Push/PR | Extremely flexible (Issues, Releases, Cron) |
| **Execution** | Mostly Hosted VMs | Hosted VMs + Self-Hosted Runners |
| **Marketplace** | Limited | Massive (Thousands of community Actions) |

**Verdict**: While Travis CI is still a robust tool, GitHub Actions is generally preferred for new projects due to its tighter integration and superior extensibility.

## Case Study: Automating Documentation for `cloudmesh-ai-lecture`

In this project, Travis CI was used to automate the complex process of transforming Markdown notes into a polished digital book. This requires more than just running a Python test; it requires a specific system environment.

### The Configuration

```yaml
language: python
python: 3.11

# The Install Phase: Preparing the system for document generation
install:
  - sudo apt-get update
  - sudo apt-get install -y pandoc texlive-latex-extra

# The Env Phase: Ensuring custom binaries are discoverable
env:
  GLOBAL:
    CUSTOM_BIN_PATH: "/home/travis/bin"

# The Script Phase: Leveraging the Makefile as the "Glue"
script:
  - make build-docs
  - make verify-links
```

### Technical Analysis
1.  **System Dependencies**: Since `pandoc` and `texlive` are not installed by default in the Python image, they are added in the `install` phase.
2.  **Path Management**: The `env` section ensures that the build scripts can find specialized tools regardless of the VM's default paths.
3.  **The Makefile Abstraction**: Notice that the `script` section is incredibly thin. By calling `make build-docs`, we move the complex shell logic into the `Makefile`. This allows developers to run the exact same build command locally as Travis does on the server.

## Self-Assessment

Test your knowledge by expanding the questions below.

??? question "How does Travis CI implement 'Configuration as Code'?"
    Travis CI uses a `.travis.yml` file in the root of the repository. This means the build environment—OS, language, dependencies, and test commands—is versioned alongside the code. Anyone who forks the repo gets the exact same CI setup.

??? question "What happens if a command in the `script` phase fails?"
    If any command in the `script` phase returns a non-zero exit code, Travis marks the entire build as **FAILED**. This alerts the developer immediately via the GitHub UI (red X) that the commit broke the build.

??? question "Why is a build matrix useful for open-source projects?"
    OSS projects are used by people on many different platforms. A build matrix allows the maintainer to automatically verify that a change doesn't break compatibility for users on older Python versions or different Linux distributions without having to manually test each one.

??? question "When would you choose Travis CI over GitHub Actions?"
    While GHA is the modern standard, you might choose Travis CI if you require specific legacy environment support or if your project's workflow is already deeply integrated into the Travis ecosystem. However, for most new projects, GHA's native integration makes it the superior choice.

## Assignments

!!! note "Assignment 1: The Migration Challenge"
    Take the Case Study `.travis.yml` provided above and "translate" it into a GitHub Actions workflow. You will need to use `ubuntu-latest`, `actions/checkout`, and a `run` step for the `apt-get` and `make` commands.

!!! note "Assignment 2: Matrix Master"
    Design a `.travis.yml` configuration for a project that must be compatible with Python 3.8, 3.9, and 3.11, and must be tested on both Ubuntu Jammy and Ubuntu Bionic.

!!! note "Assignment 3: The Dependency Guard"
    Write a configuration where the `install` phase checks if a specific tool (e.g., `git-lfs`) is installed. If it's missing, it should install it; otherwise, it should skip the installation to save build time.

## Resources

- Travis CI Official Documentation: [docs.travis-ci.com](https://docs.travis-ci.com/)
- Comparing CI Tools: [GitHub Actions Documentation](https://docs.github.com/en/actions)

---

## What's Next?

Now that you understand the evolution of CI from standalone services like Travis to integrated platforms like GitHub Actions, it's time to see these principles in a cloud-native context. Head over to **DevOps on AWS** to see how these automation patterns scale in a professional cloud environment.

Visit the [Local Lab](/section/devops/local-lab.md) for instructions on how to run Travis CI locally.
