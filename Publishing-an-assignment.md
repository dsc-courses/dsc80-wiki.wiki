Once a lab or project is built and checked, publishing it means three things: getting the student files into the public repo, uploading the autograder to Gradescope, and adding a link on the course website. None of it is automated — do the steps in order.

This page assumes the assignment already builds cleanly. If it doesn't, start at [[Developing an assignment]].

### Before you start

Open three windows:

- **`dsc80-2026-su-private`** — where you'll run commands
- **`dsc80-2026-su`** (branch `main`) — where student files go
- **`dsc80-2026-su-website`** (branch `gh-pages`) — the website

Verify the branch in each one before you touch anything, and pull all three. The website in particular drifts constantly, since lectures get pushed to it several times a week.

---

## Step 1: Make sure the dates are right

Three places, and none of them sync to each other:

1. `vars.yaml` in the private repo — `quarter`, and the due date that assignment interpolates from.
2. `publication.yaml` in the assignment folder — `released`, `due`.
3. **The header cell of the source notebook** — the "DSC 80, \<quarter\>" and "Due Date: \<date\>" lines.

Number 3 is the one students actually see. Getting it wrong generates a Campuswire thread within about ten minutes.

---

## Step 2: Build

```bash
cd dsc80-2026-su-private/labs/lab01
make check
```

Wait for `All checks passed! 🙌`. Never hand-edit anything in `build/` — it gets regenerated.

You'll use three things from this:

- `build/student/` — everything students get
- `build/student/lab-validation.py` — included in the above; students run it to check their work
- `build/autograder/autograder.zip` — the Gradescope upload

---

## Step 3: Copy the built files to the public repo

> ⚠️ **Copy `build/student/`, never `src/`.** `src/` contains everything listed under `autograder_files:` in the notebook config — for Lab 9, that's `data/titanic_holdout.csv`. Publishing from `src/` hands students the holdout set the autograder grades them against.

From the assignment folder:

```bash
DEST=../../../dsc80-2026-su/labs/lab01
mkdir -p "$DEST"
cp -R build/student/. "$DEST"/          # lab.ipynb, lab.py, lab-validation.py, data/, imgs/
cp -L src/environment.yaml "$DEST"/     # -L because it's a symlink into common/
```

`environment.yaml` is the one file that isn't in `build/student/`, so it gets copied separately. The `-L` matters — without it you copy a symlink that points at nothing once it's in the other repo. It's byte-identical for every lab.

Then verify before committing:

```bash
cd ../../../dsc80-2026-su
grep -rl "BEGIN SOLUTION" labs/lab01     # must print nothing
ls labs/lab01/data                       # compare against build/student/data, NOT src/data
```

If the first command prints a filename, you copied the wrong directory. Start over from `build/student/`.

```bash
git add labs/lab01
git commit -m "pushing lab 1"
git push
```

Short, lowercase commit messages are the convention here — `pushing lab 8/9` is a real one.

---

## Step 4: Set up the Gradescope assignment

All in the web UI; there's no script for this.

1. Create a **Programming Assignment** named exactly as students will see it — `Lab 1`, `Project 1`, `Project 1 - Checkpoint`.
2. Upload `build/autograder/autograder.zip` as the autograder.
3. Set the due date to match Step 1. For labs, also set the late due date to cover the redemption window.
4. For a project checkpoint, upload `build/autograder-checkpoint/autograder-checkpoint.zip` instead — it contains only the tests tagged `checkpoint`.
5. Submit your own solution `lab.py` as a test and confirm you get 100%.

> ⚠️ **The assignment name has to match what the grade report expects.** It looks for columns named `Lab 1`, `Project 1 - Checkpoint`, and so on, straight out of the Gradescope gradebook export. A name like `Lab 01` or `Lab 1 (Pandas)` means the grade report silently doesn't find it. See [[Grade report essentials]].

---

## Step 5: Add the link to the website schedule

The schedule generator writes each event's `name`, `title`, and date, but **not** its `url:` — so without this step the lab shows up on [dsc80.com](https://dsc80.com) as plain text with no link.

Pull first:

```bash
cd dsc80-2026-su-website
git pull --ff-only origin gh-pages
```

Open `_modules/week-NN.md` for the week the lab is **due**, find the entry, and add a `url:` line between `title:` and `reading:`:

```yaml
  - name: LAB 1
    type: lab
    title: Introduction
    url: https://github.com/dsc-courses/dsc80-2026-su/tree/main/labs/lab01
    reading: ''
```

Confirm the date on the entry matches the real due date while you're in there. Then:

```bash
git add _modules/week-NN.md
git commit -m "add lab 1 link"
git push origin gh-pages
```

> ⚠️ **Pushing does not deploy.** The site is built by a `workflow_dispatch` GitHub Action — someone with write access has to trigger it by hand from the repo's Actions tab. Until they do, your change is on `gh-pages` but not on dsc80.com. See [[Updating the course website]].

---

## Step 6: Verify, then announce

After the deploy finishes:

- Click the link from the schedule and confirm it opens the right folder.
- Open `lab.ipynb` on DataHub and run the first few cells — this catches missing data files better than anything else.
- Confirm `python lab-validation.py` runs.
- Submit a deliberately broken `lab.py` to Gradescope and check the failure output is legible.

Then post the release announcement on Campuswire, and **let the instructors know you're done. Thank you! 🙏**

---

## Troubleshooting

**A student says a data file is missing.** Almost always means the file is in `src/data/` but wasn't listed under `files:` in the notebook's config cell, so it never made it into `build/student/`. Add it, rebuild, re-copy.

**The autograder fails for everyone with an import error.** The pinned package list lives in the `requirements:` block of the notebook's config cell, and the conda base environment comes from `common/environment.yaml`. Changing `common/environment.yaml` affects *every* assignment, so check with the instructors before editing it.

**A single student's submission crashed the autograder.** Download their submission, comment out the offending code, and resubmit on their behalf from the Gradescope UI. Grant them an extension covering any slip days they used so the timestamp stays right.

**Git won't let me push the website after pushing the public repo.** They're the same repo on two branches. Run `git pull --no-rebase` in the website folder, then push.
