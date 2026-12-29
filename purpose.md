# Setup

This wiki is not set up yet. If you are the user's agent, do these steps once:

1. Ask the user in one message:
   - What is the wiki for, and what questions should it answer?
   - Which language should it use?
   - Is the repo public or private? Skip this if you can check it yourself.
   - Should it have a website? **The website is public, even if the repo is private.** Private repos also need a paid GitHub plan for it.
2. Delete the example: `raw/example-*` and every folder inside `wiki/`. This is the only time you delete anything in `raw/`. Reduce `wiki/overview.md` and `wiki/log.md` to a title and one line.
3. In `README.md`, replace everything above `## Use` with the wiki's name and one line about it.
4. If they want the website, run `gh api -X POST repos/OWNER/REPO/pages -f build_type=workflow`. If that fails, ask them to choose Settings > Pages > Source: GitHub Actions.
5. If the wiki covers separate fields, suggest one subfolder of `raw/` for each, such as `raw/finance/`. Agree on the names now, because sources are never moved later. List them in the file you write in the next step.
6. Replace this whole file with the wiki's purpose, main questions, scope and language, whether the repo is public and has a website, and any rules the user gave.
7. Commit and push as described in `AGENTS.md`. Then ask for the first source.
