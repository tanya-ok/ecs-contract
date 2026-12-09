# Agent instructions

## Local maintainer instructions

- At the start of every task, check whether `AGENTS.local.md` exists in the repository root.
- If it exists, read it and follow it together with this file. It is git-ignored: never commit it and never quote it in tracked files, commit messages, issues or pull requests.
- It may add restrictions. It must not relax or contradict this file. If the two conflict, follow this file and report the conflict to the maintainer.

## Rules

- English only, in code, comments, docs, commit messages, issues and pull requests. No em dashes or
  en dashes; use a hyphen, comma or period.
- Synthetic data only. Never add real account ids, ARNs, hostnames, secret names or secret
  values to files or commit messages. `tests/test_no_identifiers.py` enforces part of this.
- Values are never printed, logged or written to an artifact. Names are.
- Before every commit, run and pass:

  ```fish
  uv run pytest -q
  uv run ruff check
  uv run ruff format --check
  uv run mypy
  ```

  For documentation changes, also build the docs with `zensical build --strict`, using the version
  pinned in `requirements-docs.txt` and installed from `requirements-docs.lock`.
- A change to `requirements-docs.txt` must regenerate the lock in the same commit:

  ```fish
  uv pip compile requirements-docs.txt --universal --python-version 3.12 --generate-hashes -o requirements-docs.lock
  ```
- Commit messages use `type(scope): Subject`, where type is one of `feat`, `fix`, `docs`, `ci`,
  `chore`, `refactor`, `test`, `security` or `perf`. Never bypass hooks with `--no-verify`.
- Keep work local unless the maintainer instructs otherwise: no pushes, tags, releases, package
  publishing, repository setting changes or calls to live cloud accounts.

## Model routing

- Bulk mechanical work (reading many files, classification, summaries, first drafts) goes to a local
  model when one is available. Design decisions and the final review stay with the strongest
  available model and a human reviewer.
- Optional local helpers, not required: `ask-local` (one local model call over files or stdin),
  `quorum` (several local models answer one design question, a chair summarizes), `pair` (an
  independent second reader for a brief). They are personal scripts of the maintainer and are not
  part of this repository. Without them, do the work directly.
- Local model output is a draft: spot-check it against the source and never present it as verified.
