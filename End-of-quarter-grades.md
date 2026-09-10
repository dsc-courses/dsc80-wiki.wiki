Finalizing grades is the one part of the grade report where mistakes are expensive and hard to undo. Do it in order, read the warnings, and check with the instructors before flipping anything.

Everything here happens in `dsc80-grades`. The weekly routine is [[Updating the grade report]].

---

## Step 1: Make sure everything is actually graded

Before you touch `end_of_quarter`, confirm on Gradescope that **every submission for every assignment has a score.** Then enable the last categories:

```yaml
final_project:
  enabled: true
exam:
  final:
    enabled: true
```

> ⚠️ **This is the single most damaging mistake available in this repo.** An ungraded submission scores 0, not "pending." Enabling Project 4 while 35 of 47 notebooks are still ungraded docks those students the entire 10% of their grade, and their reports will say so. Wait until grading is genuinely finished.

Pull fresh grades and recalculate:

```bash
./update_grades.sh
```

---

## Step 2: Flip `end_of_quarter`

```yaml
end_of_quarter: true
```

This one switch turns on three things at once:

- **Lab drops.** The lowest lab is excluded (`lab.drop: 1`).
- **Slip-day zeroing.** Late work that couldn't be covered by a slip day is set to 0, per the syllabus line about slip days being applied automatically at the end of the quarter.
- **Letter grades**, using the standard UC bins unless you've set a curve.

It also changes the wording throughout the report: engagement switches to "N weeks credited," and dropped labs are labelled as dropped.

```bash
python src/calculate_grades.py
```

Read the warnings, then read a few reports:

```bash
python src/create_grade_report.py --all
```

Look specifically at a student who used slip days, one whose lab got dropped, and one who had a midterm redemption.

---

## Step 3: Exam redemption

The "Midterm section" of the Final replaces a student's Midterm score if they did better on it. The gradebook only gives one `Final Exam` total, so that section has to be rebuilt question by question from Gradescope's **per-question export**.

Export it from the Final Exam assignment and save it as `data/final_questions.csv`, then:

```yaml
exam:
  redemption:
    enabled: true
    mode: raw
    final_questions_path: "data/final_questions.csv"
    midterm_question_numbers: [1, 2, 3, 4]
```

Each question's max points is read out of its own column header (`1.2: Question 1b (5.0 pts)`), so re-weighting a question on Gradescope needs no code change here.

Two things to verify after the run:

- **No student's midterm went down.** Redemption may only help.
- The number who improved is plausible. In Summer 2026 it was 34 of 46, with the mean midterm proportion moving from 0.590 to 0.760.

If the file is missing or nothing matches the configured question numbers, redemption is skipped entirely with a warning, which is the right behavior. Better no redemption than everyone graded off a half-read file.

---

## Step 4: Build the summary and pick a curve

```bash
python src/make_grade_summary.py
```

This writes `data/grade_summary.csv`: everyone in one table, sorted by score, with a `Diff` column showing the gap to the student above. It also prints the current letter distribution and the five largest gaps as candidate boundaries.

**How to read it:** sort by score, run down the `Diff` column, and look for a big number. That's a natural place to put a cutoff, because it separates two clusters rather than splitting one.

> ⚠️ **There is no automatic curving in this repo.** `configs.yaml` has `curving.enabled`, `gap_multiplier`, `search_window`, `min_gap`, `anchors`, `target_gpa`, and `gpa_tolerance`. **None of them are read by anything.** They're parameters for a curve-finding routine inherited from `dsc10-grades` that this pipeline never calls. The only curving key that does anything is `manual_bins`.

Once the instructors have decided on boundaries, put them in:

```yaml
curving:
  manual_bins:
    'A+': 95.7265
    'A': 92.1671
    'A-': 89.9627
    'B+': 85.5123
    'B': 82.5554
    'B-': 80.0000
    'C+': 76.1888
    'C': 72.0881
    'C-': 70
    'D': 60
    'F': 0
```

Order matters, because the letter lookup walks these top-down and returns the first cutoff the score meets. Re-run `calculate_grades.py` so the letters use the new bins, then regenerate the summary.

---

## Step 5: Incompletes

For a student granted an Incomplete:

```yaml
exceptions:
  incomplete_overrides:
    - emails: ["student@ucsd.edu"]
      note: "Incomplete: no Midterm or Final Exam submission on record."
```

Their score is still computed, so staff can see where they stood, but the reported letter becomes `I`. The `I` also beats whatever grading scale they're on, so a P/NP student with an incomplete stays `I` rather than becoming `NP`.

Related exception keys that do work: `slip_day_grants` (extra slip days for one student) and `weight_overrides` (reweighting for, say, a missed exam). `score_substitutions` is declared in the config with a commented example but **is not implemented**.

---

## Step 6: Grading options and the egrades file

Download the registrar's roster and save it as `data/roster.csv`. It's joined on **Student ID**, not email, because the roster doesn't have emails.

```bash
python src/make_egrades.py
```

Writes `data/dsc80-egrades.csv`, formatted to upload to the registrar directly. The `Final_Assigned_Egrade` column resolves each student's letter against their own grading option:

| Option | What gets submitted |
|---|---|
| `L` | the letter grade |
| `P` | `P` if C- or better, else `NP` |
| `S` | `S` if B- or better, else `U` |
| `I` | `I`, regardless of scale |

The script hard-fails if the grade column is missing or entirely blank, and it **omits and names** anyone in the gradebook who isn't on the roster. They dropped, and submitting a grade for someone who dropped is worse than leaving them out. Read that list; if a name on it shouldn't be there, fix the roster before uploading.

The report itself becomes grade-option-aware too, so a P/NP student sees "Pass" rather than a letter.

---

## Step 7: Charts for students

```bash
python src/make_charts.py
```

Writes seven PNGs to `pics/`:

| File | What it shows |
|---|---|
| `score_distribution.png` | Overall scores with the grade cutoffs marked |
| `score_distribution_plain.png` | The same histogram **without** publishing the curve |
| `letter_distribution.png` | Count per letter grade |
| `category_averages.png` | Class mean in each category |
| `final_exam_distribution.png` | Final exam scores |
| `final_project_distribution.png` | Project 4 scores |
| `projects_distribution.png` | Projects 1–3 |

These are meant to be shared with students, so they're deliberately plain: one series per chart, one color, values labelled on the bars. The three distribution charts exclude students who scored 0, since non-submitters pile into a spike at zero that squashes the actual range. The count excluded is stated in a footnote.

Use `score_distribution_plain.png` if the curve isn't public yet.

> The course name is hardcoded near the top of `src/make_charts.py` as `COURSE = "DSC 80 — Summer 2026"`. Update it next quarter.

---

## Step 8: Ship it

```bash
git add data/grades_for_grade_report.csv data/grade_summary.csv configs.yaml pics/
git commit -m "final grades"
git push
```

Then **Regrade All Submissions** on Gradescope one last time, upload `data/dsc80-egrades.csv` to the registrar, and post the distribution charts on Campuswire.

---

## Before you call it done

- [ ] Every assignment on Gradescope is fully graded.
- [ ] No student's midterm decreased after redemption.
- [ ] The warnings block is empty, or every warning is explained.
- [ ] `Max Possible Points` reconciles against the weights in `configs.yaml`.
- [ ] Nobody used more than their allotted slip days.
- [ ] Everyone omitted from the egrades file genuinely dropped.
- [ ] You've read the reports of the students immediately above and below each grade boundary.
