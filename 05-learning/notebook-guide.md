---
id: LEARN-001-GUIDE
status: approved
approved_by: Camilo
approved_at: 2026-12-29
---

# Notebook guide

## Purpose

Set how lesson notebooks are named, written and committed, so that every lesson of LEARN-001 works the same way.

## Quick path

1. Copy `_template.ipynb` to the folder and name of the lesson.
2. Write the seven sections.
3. Check that each unsolved exercise stops at its own `assert`.
4. Show it to Camilo. Once approved, update the folder map of `README.md` and the LEARN-001 row of `STATUS.md`.
5. Clear the outputs and commit.

## Names

| Item | Rule |
|------|------|
| Lesson | `l<phase>-<theme>/l<phase>-<nn>-<topic>.ipynb` |
| Phase test | `l<phase>-<theme>/l<phase>-test.ipynb` |
| Style | Lower case, hyphens, English |
| Number | It is the lesson ID of the index. It never changes |
| Folders | `l1-architecture`, `l2-api`, `l3-postgresql`, `l4-security`, `l5-contract-core`, `l6-offline-sync`, `l7-ci-operations`, `l8-react`, `l9-react-native`. A folder is created with its first notebook |
| Template | `_template.ipynb`. Copy it to start a lesson |

## Lesson structure

A notebook has no YAML front matter: its header cell does that job, and the folder map of `README.md` holds its
approval state.

| # | Section | Content |
|---|---------|---------|
| 1 | Header | Lesson ID and title, goal, track, essential or optional, time (about 2 h), REQ/ADR IDs, official pages |
| 2 | Before you start | What you must know |
| 3 | From VB.NET (in L8, From Vue) | Comparison table |
| 4 | Exercises | At most six. Each one builds on the previous one |
| 5 | The real code | Links at a fixed commit, and what is different from the exercise |
| 6 | When not to use it | Cases where the idea costs more than it gives |
| 7 | Judgement questions | The learner writes the answers in the notebook |

## Exercise format

Each exercise has three cells.

| Cell | Type | Content | Tag |
|------|------|---------|-----|
| Task | Markdown | What to do | none |
| Code | Code, only one | Starter code, then the check line, then the `assert`s | `exercise-<n>` |
| Help | Markdown | Two folded blocks: Hint and Solution | `solution-<n>` |

| Rule | Detail |
|------|--------|
| Check line in Python | `# --- check: do not edit below ---` |
| Check line in TypeScript | `// --- check: do not edit below ---` |
| Solution | One fenced code block. It replaces everything above the check line (TypeScript: everything between the `%%script` line and the check line), so copying it always works |
| Starter code | Returns `...` (Python) or `undefined` (TypeScript). Unsolved, the cell stops at its own `assert` with an `AssertionError`, never at another error |
| Messages | Every `assert` says what is wrong in plain words |

A folded block is `<details><summary>Hint</summary>`, a blank line, the content, a blank line and `</details>`.
The Solution block is the same with `Solution` in the summary.

## Python cells

Standard library only, unless the lesson is about a library. Functions have types. Temporary files go through
`tempfile`. No network, no Docker, no secrets, no local paths.

## TypeScript cells

- The first line is exactly `%%script node --input-type=module-typescript -`.
- Import asserts with `import assert from 'node:assert/strict';`.
- Each cell is a separate program. It shares nothing with other cells, so it repeats what it needs.
- When an `assert` fails, Node prints the `AssertionError` and Jupyter then adds a `CalledProcessError`.
- Node removes the types and does not check them: a wrong type runs without a warning (checked with Node 24).
  Lessons about types check them with `tsc`. The first of them, L1-04, adds and checks the exact command.
- This mode rejects `enum` and JSX (checked with Node 24). The first React lesson, L8-01, sets the format of its cells.

## Django cells (from L2-03)

A notebook kernel already runs an event loop, so the synchronous ORM raises `SynchronousOnlyOperation`. The first
code cell allows it before using the ORM. Do this in notebooks only, never in the API
([official page](https://docs.djangoproject.com/en/5.2/topics/async/#envvar-DJANGO_ALLOW_ASYNC_UNSAFE)).

```python
import os

import django
from django.conf import settings

os.environ["DJANGO_ALLOW_ASYNC_UNSAFE"] = "true"

if not settings.configured:
    settings.configure(
        DATABASES={"default": {"ENGINE": "django.db.backends.sqlite3", "NAME": ":memory:"}},
        USE_TZ=True,
    )
django.setup()
```

The kernel needs the Django version pinned in ADR-016. L2-03 adds the exact way to start it. PostgreSQL lessons
say in their header what database they need.

## Phase test and real code

A phase test uses the same exercise format, but no hints. After the exercises comes the written part of the lesson
index. The last section holds the solutions, folded, in the same order as the exercises.

Real code is linked at a fixed commit, never at `main`. The exercise has its own small version: it is not a copy of
the API.

## Commits

Solve in the same notebook and commit it solved, without outputs and without execution counts. A traceback can
publish a local path, and this repository is public.

```bash
python -m jupyter nbconvert --clear-output --inplace <notebook>
```

A new lesson is `docs(learning): add the <topic> notebook`. A solved lesson is `docs(learning): solve L<phase>-<nn>`.
Put the IDs in the commit body.

## Next step

Write the next notebook of the lesson index, L1-02.
