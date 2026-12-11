# SUMMARY – knowledgebase

## Purpose
<NAME>'s knowledgebase: docs on tools and setups used on this machine and on GitHub,
plus their learning progress. Goal: <NAME> can keep maintaining their codebases without Claude.

## Structure
- `/` (root): reference docs, flat, one file per subject. Rules and template in `README.md`.
- `learning/`: learning progress, one note per concept. Format in `learning/README.md`.
- `.claude/`: TODO.md and this SUMMARY.md, excluded via `.gitignore`.

## Repo
- Remote: https://github.com/<YOU>/knowledgebase (private), branch `main`.
- Workflow: <BOT> works on branches (`docs/<subject>`, `learning/YYYY-MM-DD`) and opens PRs,
  <NAME> reviews and merges. Squash commit = PR title + description.

## Current state
- Initial structure in place (YYYY-MM-DD).
