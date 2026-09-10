Lecture notebooks live in the private repo and get published to two places: the public repo, so students can open them on DataHub, and the website, as rendered HTML.

**Read this whole page before running anything.** The lecture tooling is the least maintained part of this course's infrastructure. Several scripts still point at a different course's folders and a previous instructor's home directory. What follows is the working path, with the traps marked.

---

## Before you start

Open three windows, on the right branches:

- `dsc80-2026-su-private` (`main`)
- `dsc80-2026-su` (`main`)
- `dsc80-2026-su-website` (`gh-pages`)

Pull all three.

---

## Step 1: Run the notebook

Open the lecture in Jupyter, **restart the kernel and run all cells**, and save.

Some cells raise errors on purpose, so run those too, since we want the traceback visible in the published version. If you hit an error that *isn't* intentional, stop and ask before publishing.

---

## Step 2: Copy it out

```bash
python scripts/copy_lec_to_public.py           # the most recently modified lecture
python scripts/copy_lec_to_public.py 12        # a specific one
python scripts/copy_lec_to_public.py --force   # regenerate even if the live copy exists
```

For each lecture, this:

- copies `lecNN/` into the public repo
- strips the `celltoolbar` line so students don't see the cell-tag bar
- creates `lecNN-live.ipynb`, the same notebook with all outputs cleared, for lecturing from
- converts both to HTML
- copies the folder to the website under `resources/lectures/lecNN/`
- prints a YAML snippet and copies it to your clipboard

> ⚠️ **Check the paths at the top of the script first.** Under the comment `# Need to edit these variables each new quarter`, it currently reads:
>
> ```python
> src_path     = Path("lectures/259r")
> public_path  = Path("../2026-q1wi-mds/lectures")
> website_path = Path("../2026-q1wi-mds-website/resources/lectures")
> ```
>
> `259r` is a different course's lecture folder; this quarter's lectures are in `lectures/su26/`. The other two point at an MDS course that doesn't exist in this workspace. **Fix all three before running**, or the script writes nothing useful (or worse, writes somewhere unexpected).

It needs `docopt`, `pyperclip`, `nbformat`, and `nbconvert` installed.

If the script is more trouble than it's worth for a one-off, copying the lecture folder by hand and converting with `jupyter nbconvert --to html lecNN.ipynb` does the same job.

---

## Step 3: Add the lecture to the schedule

Paste the YAML snippet into the right `_modules/week-NN.md` entry. The live site uses a single `html:` key per lecture:

```yaml
  - name: LEC 1
    type: lecture
    title: Introduction, Data Science Lifecycle
    reading: '[Ch. 1](https://learningds.org/ch/01/lifecycle_intro.html)'
    html: resources/lectures/lec01/lec01.html
```

> ⚠️ The script prints `blank:` and `filled:` keys, which is a format the current site doesn't use. Match the surrounding entries rather than pasting blindly.

While you're in the file, **spot-check the previous few lectures' entries.** When several people publish in the same week, entries occasionally go missing.

---

## Step 4: Push both repos

```bash
# public repo
cd dsc80-2026-su
git add lectures/lecNN
git commit -m "add lecture NN"
git push
```

```bash
# website
cd ../dsc80-2026-su-website
git add _modules resources/lectures/lecNN
git commit -m "add lecture NN"
git push origin gh-pages
```

If git makes you pull before the second push, that's expected, because they're the same repo on two branches:

```bash
git pull --no-rebase
```

Then **trigger the deploy** from the repo's Actions tab. See [[Updating the course website]].

---

## Step 5: Verify

Wait a couple of minutes, then on [dsc80.com](https://dsc80.com):

- The DataHub link opens the notebook.
- All cells run on DataHub without unexpected errors.
- The HTML version shows outputs and images.

---

## Assembling a lecture from pieces

`scripts/mklecture` builds a lecture notebook out of reusable topic fragments. You write an outline notebook containing raw cells like `include pandas-01-intro`, and each of those names a folder holding a `topic.ipynb`:

```bash
scripts/mklecture outline.ipynb path/to/includes/ path/to/output/ --header path/to/header.py
```

Cells tagged `dev` are dropped (they're for development-only imports), every other file in each include folder is copied alongside the notebook, and the `--header` file becomes the first code cell. Output is `<output_dir>/lecture.ipynb`.

> ⚠️ If two included topics contain files with the same name, **the last one listed wins and overwrites the earlier one.** Watch out for two topics that both ship a `data/example.csv`.

`scripts/clean-include-directories <notebook.ipynb> <directory>` prunes unused files from an include folder. It **deletes** any file whose name doesn't appear as a substring anywhere in the notebook's raw text, so a file referenced only through a variable will be deleted, and a file whose name is a substring of another won't be. Look at what it's about to remove.

---

## Scripts to avoid unless you've read them

- **`make lec`, `make deploy`, `make setup-lec`** in the private repo's root Makefile. `PUBLIC` and `WEBSITE` point at `../2026-q1wi-mds` and `../2026-q1wi-mds-website`, a different course, and neither directory exists here. `make deploy` also calls `make push` in the website repo, which has no Makefile at all. `LECTURES` points at `lectures/259r`, so `make setup-lec` copies the shared CSS and utils into the wrong folder.
- **`scripts/deploy-lecture`** hardcodes `PUBLIC_REPO_PATH = "/Users/eldridge/workbench/dsc80-2025-fa"`, a previous instructor's machine and a previous quarter. It also renders slides to PDF through headless Chrome, which you probably don't want by accident.
- **`scripts/remove_dsc80_links.py`** globs `lectures/259r` (wrong folder), and its docstring disagrees with what it actually strips. It also rewrites notebooks with plain `json.dump`, which reformats them wholesale and produces enormous diffs.

None of these are hard to fix; they just need their paths repointed at Summer 2026. If you fix one, please update this page.
