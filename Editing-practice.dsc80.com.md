[practice.dsc80.com](https://practice.dsc80.com) hosts past DSC 80 exams as browsable practice problems, with solutions. The repo is `dsc-courses/practice.dsc80.com`, and it's a static site generator built specifically for this — a Python script that turns Markdown problems into the published HTML in `docs/`.

The usual task is: an exam just finished, put it on the site.

---

## Setup

```bash
git clone git@github.com:dsc-courses/practice.dsc80.com.git
cd practice.dsc80.com
pip install beautifulsoup4 lxml pyyaml regex
```

You also need `pandoc` installed (`brew install pandoc` on a Mac).

---

## How the repo is laid out

```
problems/<quarter>-<exam>/       one .md per question
pages/exams/<quarter>-<exam>.yml the exam's config
index.md                          the front page table
docs/                             GENERATED — the published site
```

Never hand-edit anything in `docs/`. It's regenerated wholesale.

---

## Step 1: Write the problems

One Markdown file per question, named `su26-final-q01.md` and so on, in `problems/su26-final/`. If the exam shares a dataset across questions, put the description in `su26-final-data-info.md`.

If you're converting from the LaTeX exam source, most of the work is find-and-replace:

| LaTeX | Markdown |
|---|---|
| `\begin{verbatim}` | ```` ```py ```` |
| `\end{verbatim}` | ```` ``` ```` |
| `"` | `'` |
| `\_` | `_` |
| `\texttt{` | `` ` `` |
| `\textbf{` | `**` |
| `\textit{` | `*` |
| `\bubble` | `( )` |
| `\correctbubble` | `( )` |
| `\squarebubble` | `[ ]` |
| `\correctsquarebubble` | `[ ]` |
| `\begin{subprob}` | `# BEGIN SUBPROB` |
| `\end{subprob}` | `# END SUBPROB` |
| `\begin{soln}` / `\begin{responsebox}` | `# BEGIN SOLUTION` |
| `\end{soln}` / `\end{responsebox}` | `# END SOLUTION` |
| `\begin{subprobset}`, `\bigskip`, `\noindent` | delete |

**Note:** `( )` and `[ ]` need a real space between the brackets, and there must be no blank lines between answer options.

### Style rules

- **Answer:** in bold, followed by the unbolded answer. Comma-separated if it fits on one line; one per line if it doesn't.
- `( )` means choose one, `[ ]` means select all. Put a space before each option's text.
- For sub-sub-parts, number them `1.`, `2.`, and so on.

---

## Step 2: Write the exam config

`pages/exams/su26-final.yml`:

```yaml
title: 'Summer 2026 Final Exam'
instructors: Janine Tiefenbruck
context: This exam was administered in-person. The exam was closed-notes, except students were allowed to bring two two-sided notes sheets. No calculators were allowed. Students had **180 minutes** to take this exam.
show_solution: true
data_info: su26-final/su26-final-data-info
problems:
  - su26-final/su26-final-q01
  - su26-final/su26-final-q02
```

`context` is what students read at the top of the page, and it's the thing that makes the practice useful — the time limit and allowed resources are the whole point of practicing under exam conditions. Copy the phrasing from an existing exam.

---

## Step 3: Build

```bash
python run.py                          # rebuild everything, plus the index
python run.py pages/exams/su26-final.yml   # just this exam
python run.py index                    # just the front-page index
python run.py listen                   # watch files and rebuild on save
```

`listen` is the one to use while you're writing — it watches the `.yml` and all its problem files and regenerates the page each time you save. Refresh the browser to see changes.

---

## Step 4: Add it to the front page

`index.md` has a hand-maintained HTML table of quarter / instructor / exam. Add a row, following the surrounding format:

```html
<tr>
  <th scope="row">Summer 2026</th>
  <td>Janine Tiefenbruck</td>
  <td><a href='su26-midterm/index.html'>Midterm</a>
      <br>
      <a href='su26-final/index.html'>Final 🆕</a>
  </td>
</tr>
```

Move the 🆕 off whatever had it last. Then rebuild the index.

---

## Step 5: Commit and push

```bash
git add problems pages index.md docs
git commit -m "add su26 final"
git push
```

**Commit the `docs/` folder** — it's generated, but it's also what GitHub Pages serves. Leaving it out means nothing changes on the live site.

---

## Things worth explaining up front on a new exam page

The `context` field is the place for these, and the existing exams all say some version of:

- Exams are individual; collaboration is never allowed.
- `( )` is choose-one, `[ ]` is select-all. Where neither appears, students had to write out code by hand.
- "In-person" means on paper.
- Select-all questions are graded like a sequence of true/false questions, with partial credit assigned accordingly.

---

## Troubleshooting

**The page renders but the solutions don't show.** Check `show_solution: true` in the `.yml`, and that your solution blocks use `# BEGIN SOLUTION` / `# END SOLUTION` exactly.

**A question is missing from the built page.** It's probably not listed under `problems:` in the `.yml`, or the path is off — entries are `<folder>/<filename>` with no `.md` extension.

**Bubbles render as literal text.** You're missing the space: `( )` not `()`.
