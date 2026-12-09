---
name: git-repo-prep
description: Use when creating a new GitHub repo (private or public), setting a repo's description, topics or homepage, making a repo public, open-sourcing a project, auditing for secrets or missing documentation, or reviewing a repo for openness.
---

# Git Repo Prep

## Overview

Sets up repositories when they are created, prepares them for public release, and reviews them for openness.

## New repo (any visibility)

When you create a GitHub repo, fill its About sidebar in the same pass: run `gh repo edit` with `--description`, `--add-topic` (one per topic) and `--homepage`. Take the description and topics from README text, product-page text and the repo's language. Set the homepage only to a product page that links to this repo (for 2389 repos, check https://2389.ai/research/products/). Otherwise leave it empty, and never build a URL from the repo name. If the README doesn't say what the project is and how to use it, say so.

## Routing

**Prepare signals:** "prepare", "open source", "make public", "get ready for release", first-time release
**Review signals:** "review", "audit", "check", "what's missing", "gaps", already partially prepared

- Preparing for first-time release → `git-repo-prep:prepare`
- Reviewing/auditing existing repo → `git-repo-prep:review`
- Ambiguous → AskUserQuestion: "Full preparation" vs "Review/audit"

Invoke via Skill tool, then hand off. Router's job is done.
