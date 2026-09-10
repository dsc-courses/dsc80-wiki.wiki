Here's what you need to know when you're asked to write or update a lab or project. **If it's your first time, read this whole page before you start editing anything.**

Everything happens in the private repo, `dsc80-2026-su-private`. Make sure you've read [[Repository map]] and have a working environment first.

## Technical background

DSC 80 assignments are Jupyter notebooks, but students don't submit the notebook — they submit a `.py` file. The flow is:

- You write **one source notebook** containing the questions, the solutions, and every test (public and hidden).
- `mkassignment` splits that one notebook into a student version (solutions stripped) and an autograder version (everything intact).
- Students work in `lab.ipynb` on DataHub, but their answers live in `lab.py`, which is what they upload to Gradescope.
- Gradescope grades `lab.py` with [otter-grader](https://otter-grader.readthedocs.io/en/latest/).

The important consequence: **you only ever edit the source notebook.** Anything in `build/` is generated and will be blown away.

**Note:** we're pinned to `otter-grader==3.1.4` and use the v1 assignment format. Otter's current docs describe v2 syntax in places, so when in doubt, copy the pattern from an existing DSC 80 lab rather than from the docs.

---

## Step 1: Find the assignment folder

Each assignment lives in its own folder:

```
labs/lab01/
├── Makefile              -> symlink to ../common/Makefile
├── publication.yaml      metadata (due date, topic, number)
└── src/
    ├── lab.ipynb         the source notebook — this is what you edit
    ├── environment.yaml  -> symlink to ../../../common/environment.yaml
    ├── util.py           a real copy of common/util.py (only in labs that use it)
    ├── data/
    └── imgs/
```

Projects look the same, with `src/project.ipynb`.

If there's a `build/` folder left over from last quarter, delete it — you'll regenerate it later:

```bash
cd labs/lab01
make clean
```

---

## Step 2: Edit the source notebook

Open `src/lab.ipynb`. A few things to know about how it's structured.

**The first cell is a raw cell starting with `# ASSIGNMENT CONFIG`.** This is otter's configuration. The two keys you'll actually touch:

```yaml
files:
    - data/stocks.csv          # shipped to students AND the autograder
autograder_files:
    - util.py                  # autograder only — students never see these
```

> ⚠️ **`autograder_files:` is how holdout data stays secret.** Lab 9 lists `data/titanic_holdout.csv` there. If you add a holdout dataset, it goes under `autograder_files:`, never `files:`.

**Cells tagged `to-py`** are the ones that get moved into `lab.py` — the answer templates. Each one must be *immediately preceded* by a cell whose **first line** contains something like "Question 3". That's how the banner comment in `lab.py` gets its name, and if it's missing the build fails with a long error about not finding "Question".

**Cells tagged `hidden`** are stripped from the student notebook only.

**Questions and tests** are delimited by raw cells:

```
# BEGIN QUESTION
name: q3
# BEGIN TESTS
...
# END TESTS
# END QUESTION
```

Individual tests are configured inline in the test cell:

```python
""" # BEGIN TEST CONFIG
hidden: true
points: 2
failure_message: Check the shape of your DataFrame.
""" # END TEST CONFIG
```

**Solutions** go between `# BEGIN SOLUTION` and `# END SOLUTION` markers, which are seded out of the student version.

### Writing good tests

The rule of thumb, same as DSC 10: **the public test checks that the answer is the right *kind* of thing; the hidden test checks that it's right.** A public test that gives away the answer defeats the purpose of the assignment.

- Public: type checks, shape checks, value in a plausible range.
- Hidden: `np.isclose` with a sensible tolerance for floats, exact equality for integers and strings, and for DataFrames, check a few specific cells rather than comparing whole frames — students' column order and extra columns usually don't make them wrong.
- If an answer involves randomness (a permutation test, a simulation), run the solution 100 times and build a generous interval — roughly 4 standard deviations either side of the mean.

### `util.py`

`common/util.py` holds helpers the private autograder uses — mainly `check_loops`, which inspects a student's source and complains if they used a loop where they shouldn't have.

> ⚠️ **`util.py` must be a real copy in `src/`, not a symlink.** Otter packages files by following the directory listing and won't resolve the link. It also has to be listed under `autograder_files:` in the config cell. `environment.yaml`, by contrast, *is* a symlink — that one's fine.

---

## Step 3: Run every cell

Before building, **restart the kernel and run all cells**, then save.

This isn't optional housekeeping. Otter takes the *outputs* of your solution cells as the reference answers, so an unexecuted notebook produces an autograder with no answers in it. `mkassignment` checks for this and refuses to build:

```
Source notebook has not been run; re-run all cells before trying again.
```

---

## Step 4: Build and check

From the assignment folder:

```bash
cd labs/lab01
make check
```

`make check` builds first and then validates, so it's the only command you need. It produces:

```
build/
├── student/       what students get: lab.ipynb, lab.py, lab-validation.py, data/, imgs/
└── autograder/    the full version, including autograder.zip for Gradescope
```

Projects also get `build/autograder-checkpoint/autograder-checkpoint.zip`, containing only the tests tagged `checkpoint` — that's what you upload to the "Project N Checkpoint" Gradescope assignment.

The check step is thorough. For both the student and autograder notebooks it confirms otter is imported, confirms `from lab import *` is uncommented, then actually runs the autograder against the solution `.py` and requires a score of `100.000%`, then runs `python -m doctest lab.py`. When it's happy:

```
All checks passed! 🙌
```

**What `build/student/lab-validation.py` is for.** Students write answers in `lab.py` but experiment in the notebook, and it's very easy to have working code in the notebook that isn't in the file they submit. Running `python lab-validation.py` re-runs every public `grader.check` in a fresh process using only `lab.py`, which catches exactly that. They can also check specific questions:

```bash
python lab-validation.py q1 q4 q7
```

It's generated automatically during the build. It must ship to students — the last cell of the lab notebook tells them to run it.

---

## Step 5: Beta-test it

Build alone doesn't tell you whether the assignment is *good*. Before it goes out:

1. Open `build/student/lab.ipynb` and work through it as a student would, without looking at your solutions.
2. Time yourself. If it took you 40 minutes, budget considerably more for students.
3. Deliberately submit a wrong answer to a few questions and read the failure messages. "Test failed" with no explanation is a bad experience; add a `failure_message`.
4. Check that every dataset the notebook references is actually in `build/student/data/`.

---

## Step 6: Update the metadata

`publication.yaml` in the assignment folder:

```yaml
metadata:
    number: 1
    released: 2026-08-02
    due: ${ vars.labs.due_datetime_of_first }
    topic: Introduction
artifacts: {}
```

Projects also have `checkpoint_released` and `checkpoint_due`.

Then update the header cell of the notebook itself — the "DSC 80, \<quarter\>" and "Due Date: \<date\>" lines. **This is the one students actually read**, and it does not update automatically from `publication.yaml`. Rebuild after changing it.

---

## Step 7: Commit

Only one person should work on an assignment at a time, and we push straight to `main` on the private repo. Keep messages short:

```bash
git add labs/lab01
git commit -m "update lab 1"
git push
```

Commit the `build/` folder too — it's tracked, and having it in the repo makes it easy to see what was actually released.

When you're ready to put it in front of students, go to [[Publishing an assignment]].

---

## Troubleshooting

**`ModuleNotFoundError: No module named 'colorful'`** — you're on the `uv` path and `uv sync` removed it. See the callout in [[Repository map]].

**`Could not find 'Question' in the first line...`** — a cell tagged `to-py` isn't immediately preceded by a cell whose first line names the question. Either fix the preceding cell or remove the stray tag.

**`Ensure that first cell of source notebook has "init_cell: True"`** — the config cell is missing `init_cell: true`, so otter never injected the `import otter` cell.

**The build doesn't pick up my edits.** The Makefile builds `build/.sentinel` and only rebuilds when something is newer. Force it:

```bash
touch src/lab.ipynb && make check
```

**`make check` fails in a project but works in a lab.** The project Makefile is slightly different from the lab one: it uses `fd` to list dependencies and calls a bare `mkassignment` rather than the full path. If `fd` isn't installed or `scripts/` isn't on your `PATH`, it breaks. Building the lab-style way works:

```bash
../../scripts/mkassignment build --with-checkpoint src/project.ipynb build/
```

Let the instructors know if you hit this — it's a bug in the Makefile, not something you did.
