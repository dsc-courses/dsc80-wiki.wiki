The grade report is the thing students open on Gradescope to see where they stand — every category, every assignment, what's counted so far, and how many slip days they have left. It lives in [`dsc-courses/dsc80-grades`](https://github.com/dsc-courses/dsc80-grades).

Technically it's a Gradescope assignment whose "autograder" doesn't grade anything: it clones this repo, reads a committed CSV of processed grades, finds the submitting student's row, and renders their personal report as Gradescope test sections. Pushing a new CSV and hitting **Regrade All Submissions** updates everyone's report at once.

> ⚠️ **Keep this repo private.** It contains student names, emails, and grades. The built `autograder.zip` also contains a deploy key.

**Everything on this page is done once per quarter.** For the weekly routine see [[Updating the grade report]]; for finalizing grades see [[End of quarter grades]].

---

## Step 1: Clone and create your `.env`

```bash
git clone git@github.com:dsc-courses/dsc80-grades.git
cd dsc80-grades
```

Create a `.env` file at the root of the repo. It's gitignored, so it won't get committed:

```env
export email=YOUR_GRADESCOPE_EMAIL
export password=YOUR_GRADESCOPE_PASSWORD
```

These are your own Gradescope credentials — the scripts log in as you to download the gradebook and to seed submissions. Keep them in `.env`; nothing in this repo should ever have a password written into a tracked file.

---

## Step 2: Create the conda environment

```bash
bash setup/setup.sh
conda activate dsc80-grades
```

That builds the env from `setup/environment.yml` (Python 3.12, pandas, PyYAML, requests, bs4, python-dotenv).

---

## Step 3: Create the Gradescope assignment

Make a **Programming Assignment** on Gradescope called something like "Grade Report."

**Set the due date in the past.** This prevents students from uploading their own files to it, which would otherwise let them run arbitrary code with access to the report data.

Don't upload an autograder zip yet — that's Step 6.

---

## Step 4: Fill in the course and assignment IDs

Grab both from the assignment's URL. If the grade report is at

```
https://www.gradescope.com/courses/1341686/assignments/8364326/review_grades
```

then in `configs.yaml`:

```yaml
course_info:
  course_id: 1341686
  assignment_id: 8364326
```

Also confirm `github_repo` points at the right repo — the autograder clones it by name at grading time.

---

## Step 5: Set up the deploy key

The autograder needs read access to this private repo. Give it a dedicated key rather than your personal one:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/dsc80_grades_deploy -N ""
```

Add `~/.ssh/dsc80_grades_deploy.pub` to the repo on GitHub under **Settings → Deploy keys**, **read-only**.

> ⚠️ **The private key gets packaged inside `autograder.zip`, and anyone with instructor access to the Gradescope course can download that zip.** That's why it's a dedicated read-only key and not yours. `setup/build.sh` explicitly refuses to package `~/.ssh/id_rsa` for this reason.

---

## Step 6: Build and upload the autograder

```bash
bash setup/build.sh
```

That produces `autograder/autograder.zip`. Upload it to the Gradescope assignment from Step 3.

**You only ever have to do this once.** The zip clones the repo fresh every time it grades, so updated grades reach students by pushing a new CSV — not by rebuilding or re-uploading anything.

---

## Step 7: Configure the quarter

Open `configs.yaml` and work through it. The keys that change every offering:

| Key | What it is |
|---|---|
| `course_info.course_id`, `assignment_id` | From Step 4 |
| `github_repo` | This repo |
| `lab.max_labs`, `project.max_projects`, `checkpoint.max_checkpoints` | How many exist across the whole quarter |
| `engagement.max_weeks`, `lectures_per_week`, `attendance_threshold` | The engagement policy |
| `deadlines.due` | **Every assignment's due date.** An assignment with no entry here counts immediately and prints a warning |
| `assignment_weights` | Must sum to exactly 1.0, or the config loader raises |
| `final_project.enabled` | Leave **false** until Project 4 is fully graded |
| `exam.midterm.enabled`, `exam.final.enabled` | Leave false until that exam is graded |

The Summer 2026 weights, for reference:

| Category | Weight |
|---|---|
| Engagement | 5% |
| Labs (lowest dropped) | 20% |
| Projects 1–3 | 15% |
| Project 4 | 10% |
| Checkpoints | 5% |
| Midterm | 20% |
| Final | 25% |

> ⚠️ **Never enable a category before it's fully graded.** A student whose submission exists but hasn't been graded scores 0, not "pending" — so flipping `final_project.enabled` early docks everyone who isn't graded yet the entire 10%. Wait until Gradescope shows every submission scored.

### `counting_mode`

This decides which graded assignments count toward the running total:

- **`auto`** (what we use) — an assignment counts once its score is real *and* its submission window has closed, based on `deadlines.due` plus `late_window_days`. Nothing to bump weekly; assignments appear on their own as deadlines pass.
- **`manual`** — count exactly the first `num_labs` / `num_projects` / `num_checkpoints` and ignore the calendar. Use this if the deadlines aren't reliable, or to deliberately hold something back.

Engagement is always manual: `engagement.weeks_closed` is the one number you bump by hand each week, because engagement has no deadline to key off.

### Keys that look live but aren't

Worth knowing so you don't waste an afternoon:

- `curving.enabled`, `gap_multiplier`, `search_window`, `min_gap`, `anchors`, `target_gpa`, `gpa_tolerance` — **nothing reads these.** They're parameters for an automatic curve-finding routine inherited from `dsc10-grades` that this pipeline never calls. Only `curving.manual_bins` is live.
- `exceptions.score_substitutions` — declared, with a commented example, but not implemented.
- `slip_days.categories` and `slip_days.allocation` — descriptive. The eligible categories and the reverse-chronological order are both hardcoded in the code.

---

## Step 8: Seed one submission per student

The report only appears for a student who has a submission on the assignment, so seed a dummy one for everyone. Test with yourself first:

```bash
python3 utils/submit.py --dry-run              # lists who would be seeded, no login
python3 utils/submit.py --email you@ucsd.edu   # just you
python3 utils/submit.py                        # everyone in data/grades.csv
```

It needs `data/grades.csv` to exist, so run a fetch first (see [[Updating the grade report]]).

Check your own report on Gradescope. If it renders, you're set up — move on to the weekly routine.

---

## Troubleshooting

**`Gradescope login failed`** — check `.env`. The file needs the `export ` prefix on each line, and the password can't be an SSO login; the scripts use Gradescope's own email/password form.

**The autograder log shows a git clone failure.** Either the deploy key wasn't added to the repo, or `github_repo` in `configs.yaml` is wrong. The clone output is written to the log in the Gradescope autograder output.

**A category shows 0 for everyone.** Almost always a name mismatch: the Gradescope assignment isn't named exactly what `configs.yaml` expects. Compare against the column headers in `data/grades.csv`.
