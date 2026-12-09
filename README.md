# git-repo-prep

Set up GitHub repos when they're created, prepare codebases for open-source release, and audit them for openness.

## Installation

```
/plugin marketplace add 2389-research/claude-plugins
/plugin install git-repo-prep@2389-research
```

## What This Plugin Does

**New repo:** when you create a GitHub repo, private or public, it fills the About sidebar: a description and topics taken from the README, and a homepage only if a product page links to the repo. It never makes up a URL.

**Prepare** — Full lifecycle walking through 9 phases interactively:
1. Discovery (detect ecosystem, scan structure)
2. Secrets & personal info audit
3. License selection and consistency
4. Documentation (README, CONTRIBUTING, SECURITY)
5. Gitignore refinement
6. Project hardening (CI/CD, dependabot, hooks)
7. Repository metadata (GitHub About sidebar + package manifest)
8. Backlog & honesty
9. Final review

**Review** — Standalone openness audit, re-runnable anytime. Scans for secrets, personal info, license issues, missing docs, gitignore gaps, CI/CD, and metadata (GitHub About fields included). Presents findings by severity (critical/recommended/nice-to-have) and offers to fix each issue.

## Usage

```
"Create a private repo for this"                → repo + About fields
"Prepare this repo for open-source release"    → full lifecycle
"Review this repo for openness"                → standalone audit
```

## Ecosystem Support

Agnostic core with specific hints for Node.js, Python, Rust, Go, .NET, Ruby, and Java/Kotlin.

## Skills

| Skill | Description |
|-------|-------------|
| `git-repo-prep` | Router: sets up new repos, dispatches the rest |
| `git-repo-prep:prepare` | Full 9-phase open-source prep lifecycle |
| `git-repo-prep:review` | Standalone openness audit |

---

If Git Repo Prep caught something before you went public, a ⭐ helps us know it's landing.

Built by [2389](https://2389.ai) · Part of the [Claude Code plugin marketplace](https://github.com/2389-research/claude-plugins)
