---
name: commit
description: >-
  Commits the current staging area with a commit message consisting of a title line only — no body,
  no trailers. Before committing, adds and stages a code comment at each spot that seems to need an
  explanation, without asking by default. With --ask-comments, asks the user first and adds only the
  approved comments. Otherwise never stages, unstages, or modifies files; it commits exactly what is
  staged.
argument-hint: "[--ask-comments]"
when_to_use: >-
  Use whenever the user explicitly asks to commit, whether by invoking /git:commit or by asking in
  plain words (e.g. "commit this"), instead of the default commit procedure. Never invoke it on your
  own initiative, e.g. right after finishing a task, without the user asking to commit. Pass
  --ask-comments only when the user asks to be consulted about code comments before the commit.
allowed-tools:
  - Bash(git status*)
  - Bash(git diff --cached*)
  - Bash(git diff --name-only*)
  - Bash(git log*)
  - Bash(git add -- *)
  - Bash(git commit -m *)
  - Edit
  - AskUserQuestion
---

# Commit

## Why the message is a title only

A commit message is a poor place to describe anything: it lives apart from the code it explains, and
readers of the code rarely look it up. Nevertheless, AI agents do read commit messages (e.g. through
`git log` or `git blame`) and are affected by them. Since the user rarely reads commit messages, a
description in one easily contains something the user doesn't know about (e.g. a body an agent
drafted that nobody reviewed), and such a description can steer a later agent in ways the user can
neither anticipate nor trace, producing unexpected results. When something is worth
noting, the developer describes it directly around the target code (e.g. as a comment) instead. The
commit message therefore only needs a title that identifies the change.

## Using Arguments

Invoke as `/git:commit [--ask-comments]`. The arguments given are: `$ARGUMENTS`

| `--ask-comments` | Behavior |
| --- | --- |
| Absent (default) | Add a code comment at every spot that needs one, without asking |
| Present | Ask which spots get a code comment, then add only the approved ones |

## Steps

1. Run `git diff --cached --stat` and `git diff --cached` to read what is staged.
   - If nothing is staged, stop and tell the user so. Never run `git add` or any other command that
     changes the staging area on the user's behalf, except for the comments added in step 2.
2. Look for spots in the staged diff that a future reader would need explained, and handle them as
   described in "Spots that need a comment" below before going on. If there are none, skip this step.
3. Run `git log --oneline -10` to match the repository's existing title style (language, casing,
   prefixes such as Conventional Commits if the history uses them).
4. Write one title line for the staged change:
   - Imperative mood, e.g. `Add retry to webhook delivery`, not `Added ...` or `Adds ...`
   - 50 characters at most
   - No trailing period
   - Describes what the change does as a whole, not a list of touched files
   - If the change cannot be identified within 50 characters, do not abbreviate or cram it in. The
     staging area most likely mixes multiple changes, so stop without committing and suggest to the
     user how to split it into separately staged commits.
5. Commit with exactly that one line:

   ```bash
   git commit -m "<title>"
   ```

   - Pass only a single `-m`. Never add a second `-m`, a body, or trailers such as `Co-Authored-By`.
   - Never pass `--amend`, `--no-verify`, or `-a`/`--all`.
6. If a pre-commit hook fails, report the hook's output to the user and stop. Never retry with
   `--no-verify`.
7. Report the resulting commit (`git log --oneline -1`) to the user, together with the file, line,
   and text of every comment added in step 2, so that no comment enters the code unnoticed.

## Spots that need a comment

A spot needs a comment when the staged diff contains something a future reader would need explained,
such as either of the following:

- A non-obvious workaround
- A reason behind a choice that the code alone doesn't show

Never put that explanation into the commit message. Instead, put it into the code as a comment, through
the following all steps:

1. Draft the comment text for each spot, in the language and comment style the file already uses. State
   only what the diff or the conversation supports; never guess a reason. If the reason is unknown,
   add no comment there and mention the spot in the final report. Then choose the spots to comment
   depending on `--ask-comments`:
   - Absent: choose every drafted spot, without calling `AskUserQuestion`.
   - Present: ask the user with `AskUserQuestion`. Use one multi-select question listing the spots, at
     most 4 per question (ask further questions for more spots). Each option names the file and line,
     and its description shows the drafted comment. Choose only the spots the user approves.
2. For each chosen spot, check first that its file has no unstaged changes:

   ```bash
   git diff --name-only -- <file>
   ```

   - If this prints the file, staging it would also stage the user's unrelated unstaged edits. Do not
     edit or stage that file; tell the user the comment you would have added, and leave it to them.
3. Add the comment to the chosen spot with `Edit`. Change nothing else in the file.
4. Stage only the files you edited, naming each one:

   ```bash
   git add -- <file>
   ```

   Never use `git add .`, `git add -A`, `git add -u`, or a directory path.
5. Run `git diff --cached` again to confirm the staged diff now contains the comments and nothing else
   new, then continue with step 3 of "Steps" above.

If no spot is chosen, commit without changing anything.
