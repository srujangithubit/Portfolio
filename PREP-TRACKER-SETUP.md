# Prep OS — Placement Preparation Dashboard

The beginner-first DSA and Core CS tracker is available at:

- Route: /prep-tracker/

## Features
- 26-week roadmap with day-by-day completion.
- 83 staged LeetCode questions (Easy first, then Medium).
- C++, OOP, DBMS, SQL, Operating Systems, Computer Networks, LLD and basic system design checklist.
- Automatic D+1, D+7 and D+21 revision queue after a problem is marked Solved or Mastered.
- Streak, weekly completion and progress analytics.
- Local browser autosave and JSON export/import.
- Optional GitHub sync to a separate private repository.

## GitHub sync setup
1. Create a private repository, for example dsa-prep-progress.
2. Create a GitHub fine-grained personal access token with access only to that repository.
3. Grant Contents: Read and write permission.
4. In Prep OS → Settings, enter the owner, repository name and token.
5. Click Sync to GitHub. The app writes prep-os/progress.json into the private repository.
6. On another device, re-enter the token and click Pull latest.

The token is held in page memory only, not localStorage. It is sent directly from the browser to api.github.com. Never paste it into source code, a public repository, or a README.

The tracker is an isolated static page and does not change the Portfolio homepage.
