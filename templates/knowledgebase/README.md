# Knowledgebase

Notes on the subjects and tools used for development on this machine and on GitHub.
The goal: <NAME> can maintain their codebases on their own, also without Claude.

## Structure

- `/` (root): reference docs about tools, setups and how-tos, one file per subject.
- `learning/`: <NAME>'s learning process (concepts, progress, open questions).

## Rules for the root docs

- **Flat for now:** one file per subject in the root, no folders yet.
  A folder structure can be introduced later, when the number of docs asks for it.
- **File names:** the subject, lowercase, words separated by hyphens: `git-identities.md`, `gh-cli.md`.
- **One subject per PR:** each new or changed doc gets its own branch `docs/<subject>` and its own PR.
  <NAME> reviews and merges.
- **When to write a doc:** Claude suggests one after something has been set up or solved;
  <NAME> decides whether it's worth it. Claude also suggests updates when a doc turns out to be outdated.
- **Template:** every doc follows this layout:

  ```markdown
  # <Subject>
  What it is and why we use it (2–3 sentences).

  ## How
  Steps / commands / configuration.

  ## Verify
  How to check that it works.

  ## Pitfalls
  What went wrong or can go wrong, and how to fix it.

  ---
  Last verified: YYYY-MM-DD
  ```
