This is the routine you'll run every week or so, once the grade report is set up. If it isn't set up yet, start at [[Grade report essentials]].

The whole loop is: pull new grades from Gradescope → recalculate → commit → hit **Regrade All Submissions**. The autograder clones this repo every time it grades, so pushing a new CSV is the entire delivery mechanism. You never rebuild or re-upload the zip.

---

## The short version

```bash
cd dsc80-grades
conda activate dsc80-grades
./update_grades.sh
python src/create_grade_report.py someone@ucsd.edu   # eyeball one report
git add data/grades_for_grade_report.csv configs.yaml
git commit -m "update grades"
git push
```

Then, on Gradescope: **grade report assignment → Regrade All Submissions.**

---

## The long version

**1. Fetch the gradebook**

```bash
./update_grades.sh
```

This logs into Gradescope with the credentials in your `.env`, downloads the gradebook to `data/grades.csv`, and then runs `src/calculate_grades.py`.

> ⚠️ The fetch script uses hardcoded relative paths and only works when `utils/` is the current directory. `update_grades.sh` handles that for you. Don't call `python utils/fetch_csv.py` from the repo root; it'll fail confusingly.

No `.env`? Export the gradebook by hand from the Gradescope dashboard ("Download Grades" at the bottom), save it as `data/grades.csv`, and run `python src/calculate_grades.py` directly.

---

**2. Bump `engagement.weeks_closed` if a week has closed**

This is **the one number you have to update by hand.** Everything else is deadline-driven, but engagement has no deadline, so nothing in the data can tell the script that a week's Friday interviews are finished.

```yaml
engagement:
  weeks_closed: 5
```

Only closed weeks count toward the grade, and they count identically for everyone. An open week contributes 0/0 to every student. Someone who's already secured it sees it marked secured but not yet scored, and someone still short isn't penalized for a week that isn't over.

Re-run `python src/calculate_grades.py` after changing it.

---

**3. Read the warnings**

The run ends with a `WARNING` block. Don't skip it. Most warnings are routine: assignments not yet released, a student with no engagement record. These are the ones that mean something's actually wrong:

- **Redemption max-points mismatch.** `Lab N Redemption - Max Points` doesn't equal `Lab N - Max Points`. It's a resubmission of the same lab, so it has to be out of the same points; when it isn't, the proportion is computed against the wrong denominator and can exceed 100%, quietly inflating the lab average. This has happened; Lab 8's redemption was set to 44 instead of 65. Fix the point value on Gradescope and re-fetch.
- **Possible catastrophes.** A student has a submission timestamp but a score of exactly 0. That's the signature of an autograder import failure, not of someone who genuinely submitted nothing. Look at the submission before letting the zero stand.
- **A student in the gradebook who isn't on the roster** (or the reverse). Usually a late drop or add.

---

**4. Spot-check a report**

```bash
python src/create_grade_report.py someone@ucsd.edu
```

Prints one student's report to your terminal, exactly as they'd see it. Check that the assignments listed as counted match where the quarter actually is.

To regenerate all of them as text files under `data/reports/` (useful for looking at edge cases in bulk):

```bash
python src/create_grade_report.py --all
```

`--all` has to be the first argument, because the argument parsing is hand-rolled.

---

**5. Commit, push, regrade**

```bash
git add data/grades_for_grade_report.csv configs.yaml
git commit -m "update grades"
git push
```

Short, lowercase messages. Then go to Gradescope and click **Regrade All Submissions**. Until you do, students still see the old report.

---

## How "what counts" gets decided

Under `counting_mode: auto`, an assignment counts once its **last possible submission window has closed**, because until then the score can still change:

| | Visible to students | Counted toward the grade |
|---|---|---|
| Labs | at the deadline | 2 days later (redemption window) |
| Projects and checkpoints | 1 day after the deadline | 1 day after the deadline (slip day) |

Labs are deliberately visible but uncounted during the redemption window, which is precisely when a student needs to see the score to decide whether to resubmit.

Before an assignment is released, its columns are **physically stripped** from the published CSV, so a student can't dig the score out of the report even if it exists in the gradebook.

If a due date is missing from `deadlines.due`, that assignment counts immediately and the run warns about it. That's usually not what you want.

---

## Things students ask about

**Lab redemption.** Resubmitting a lab averages the new score with the original (`mode: average`). Set it to `improvement` if you'd rather a worse resubmission never lower a score.

**Slip days.** Three per student, usable on **projects and project checkpoints only**, never labs, since labs have redemption instead. One per deadline, so nothing more than 24 hours late can be covered at all. When a student runs out, days are allocated in *reverse-chronological* order, which protects the Final Project rather than zeroing it.

There's a two-minute grace period, and it matters more than it looks: Gradescope records lateness to the second, so without it a submission one second past the 24-hour mark rounds up to two days, blows the one-per-deadline cap, and gets zeroed, while a second earlier costs one slip day and is fine.

Slip days only actually *zero* anything once `end_of_quarter: true`, matching the syllabus line about them being applied automatically at the end of the quarter.

**Drops.** The lowest lab is dropped, but only at the end of the quarter. Mid-quarter reports show every lab counted.

---

## Troubleshooting

**A whole category reads 0 for everyone.** Column-name mismatch. Compare the headers in `data/grades.csv` against what `configs.yaml` expects. A Gradescope assignment renamed to `Lab 01` or `Lab 1 (Pandas)` won't be found.

**A student's score dropped after an update.** Check whether a category got enabled, or whether an assignment just crossed its counting deadline with that student ungraded. Both are legitimate; both are worth an explanation on Campuswire.

**`ValueError` about weights.** `assignment_weights` has to sum to exactly 1.0.

**I want to test without waiting for a deadline.** Uncomment `deadlines.as_of` in `configs.yaml` to freeze "now" at a fixed timestamp. Comment it back out before committing.
