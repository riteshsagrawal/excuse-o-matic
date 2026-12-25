# Excuse-O-Matic 3000

A one-page excuse generator in plain HTML and JavaScript, with a CI/CD pipeline on GitHub Actions.
Built by following Zachary Huang's video "Give Me 27 Minutes, I'll Make CI/CD Click Forever"
(https://www.youtube.com/watch?v=ySw7u7Zn_P4). Code from https://github.com/zachary62/excuse-o-matic.

## Run

- Open `index.html` in a browser.
- Run the tests with `node --test` (Node 22 or later).

## Pipeline (`.github/workflows/ci.yml`)

| Event | `test` | `deploy` to GitHub Pages |
|---|---|---|
| Pull request into `main` | runs | skipped |
| Push to `main` | runs | runs only if `test` passes |

## One-time GitHub settings

1. Settings > Pages > Source: **GitHub Actions**.
2. Settings > Rules (or Branches), for `main`: require a pull request before merging, and require
   the status check `test` to pass.

## Rollback

Use **Revert** on the merged pull request, or `git revert <commit>` on a branch. The revert goes
through the same pipeline.
