# AGENTS.md — AI guidance for this Fooocus fork

This file is the owner's own guidance for AI agents working in this
repository. It is a new file added by the fork; upstream has no AGENTS.md.
Keep it that way: if upstream ever adds its own AGENTS.md, move this
guidance to a separate file instead of fighting over the same path.

## What this repo is

- This is the owner's personal fork of Fooocus (an SDXL image generator).
- `origin` is the owner's fork: https://github.com/hneilpro/Fooocus
- `upstream` is the original project: https://github.com/lllyasviel/Fooocus
- Upstream is in limited long-term support: bug fixes only, no new model
  architectures. Upstream merges should therefore be small and rare.
- The fork's own customisations are listed in `docs/AI-CUSTOMISATIONS.md`.
  Read that registry before touching any file it names.
- See `SOURCE.md` for the source layout, run location, and port.

## Least upstream conflict — the standing rule

- Keep the owner's existing custom commits intact. Never rewrite, squash,
  or drop them during an upstream merge.
- Never reformat, re-indent, or whitespace-churn an upstream file. A diff
  that touches lines it did not need to touch is a defect.
- Never move or rename upstream files or folders.
- Put new custom work in new, separate files or folders wherever possible
  (new modules, new docs, new tests). Touch an upstream file only when the
  feature cannot work any other way, and keep that touch as small as
  possible.
- The known high-conflict files are the ones the existing customisations
  already touch (currently `javascript/zoom.js` and `css/style.css`).
  Changes there must be minimal, additive, and easy to re-apply by hand.

## Merge workflow (upstream -> fork)

1. Start from a clean working tree. Never commit on a dirty tree; stash or
   finish unrelated work first.
2. `git fetch upstream`
3. `git merge upstream/main` into the fork's `main`. Do not rebase the
   fork's custom commits onto upstream — merge, so history stays stable.
4. Resolve conflicts in custom files first (the registry files), then look
   at what is left. If a conflict is in an upstream file the fork has never
   customised, take upstream's version.
5. Run the test suite (see below) and a launch smoke test.
6. `git push origin main` — updates flow upstream -> local merge -> fork,
   never the other way round.

## Privacy — hard rule

- This is a public repository. Never commit personal or private
  information: no real names, no email addresses, no account details, no
  local private data, no generated images of real people, no chat logs.
- In repo docs and commit messages, say "the user" or "the owner" — never
  a personal name.
- Generic layout paths that are already the owner's public pattern on
  other forks (for example `H:\AI-Workspace` and `H:\AI-Models`) are fine.
  Anything more specific to a private machine or account is not.

## Organisation and cleanliness

- Logs go in a `_logs` folder inside the working folder. A log is raw
  machine output, not history.
- Backups go in one `_backups` subfolder per folder, named
  `<file>.<YYYYMMDD-HHMM>.bak`, keeping at most the 2 newest.
- Temporary and staging files go in one temp pile only:
  `H:\AI-Workspace\_temp` or the repo's own `_temp`. Never in a user
  profile root or home folder.
- Trash the temp pile when the work is done (recoverable trash, not a
  permanent delete).
- Closing sweep before calling any work done: one final deliverable in
  its right place, temp pile trashed, no duplicates or scattered copies
  left behind, and the result verified — not just intended.

## Models

- Models live in the shared store `H:\AI-Models`, never duplicated into
  this repo's `models` folder. `config.txt` (gitignored, machine-local)
  maps `path_checkpoints` and `path_loras` to the shared store first and
  the repo-local folder second.
- The only files that belong in the repo-local `models` folder are
  Fooocus's own small support downloads (prompt expansion, VAE approx,
  inpaint patch) that Fooocus fetches itself on first use.
- If a default model is missing, note it by name. Do not silently
  download multi-GB files.

## Feature work and tests

- Every feature gets proper tests, following the existing `tests/`
  layout (Python `unittest` files, e.g. `tests/test_utils.py`).
  JavaScript features get a runnable harness test in the same spirit,
  kept with the feature, not a one-off script that is thrown away.
- Every test must be traceable to the feature it protects — name the
  feature in the test file or test case.
- Never delete or weaken an assertion without first classifying the
  breakage as one of: (a) intentional/expected — an approved decision
  changed the behaviour; update the test to protect the new behaviour and
  name the decision; (b) regression — a previously requested feature
  silently broke; fix the code, keep the test; (c) test bug — the test
  itself is wrong; fix the test and say why. Record the classification
  with the change.

## UI validation

- Every UI change gets a real rendered screenshot, viewed by the agent —
  DOM numbers or markup inspection alone do not count.
- Write a harsh-critique pass of the screenshot, including expanded and
  open states (toolbars open, canvases loaded, dialogs up), not just the
  collapsed default view.
- Fix the defects the critique finds in the same pass, before calling
  the work done.

## Local run (reference only — machine-local files are gitignored)

- Runs from `H:\AI-Workspace\Repos\Fooocus` in the `fooocus_env` virtual
  environment (Python 3.10), launched with `launch.py`.
- Default local port: 7865. With `--listen` it binds beyond localhost
  for tunnel access.
- Transitive dependency pins that this Fooocus version needs on a modern
  pip resolver are recorded in `docs/AI-CUSTOMISATIONS.md`.
