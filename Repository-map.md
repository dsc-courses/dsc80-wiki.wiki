Before you touch anything, you need to know which repository you're in. DSC 80 spans **four GitHub repos**, and one of them gets cloned twice. Nearly every "wait, why did my change disappear?" moment traces back to this page.

## The repos

| Local folder | GitHub repo | Branch | What it's for |
|---|---|---|---|
| `dsc80-2026-su-private` | `dsc-courses/dsc80.git` | `main` | **Source of truth.** Assignment source with solutions, lecture source, build tooling, exam archives. Private, and reused across quarters — you'll see leftover `fa25` and `wi26` folders in here. |
| `dsc80-2026-su` | `dsc-courses/dsc80-2026-su.git` | `main` | The **public student repo**. Released labs, projects, and lectures. This is what students clone onto DataHub. |
| `dsc80-2026-su-website` | `dsc-courses/dsc80-2026-su.git` | `gh-pages` | The **live course website** ([dsc80.com](https://dsc80.com)), a Jekyll site. |
| `dsc80-grades` | `dsc-courses/dsc80-grades.git` | `main` | The **grade report** — the code behind students' Gradescope grade report. |
| `practice.dsc80.com` | `dsc-courses/practice.dsc80.com.git` | `main` | Past exams, published at [practice.dsc80.com](https://practice.dsc80.com). |

Clone all of them as **siblings in one folder**. Several scripts walk between them with relative paths like `../../../dsc80-2026-su`, so a different layout will break things in confusing ways:

```
summer_dsc80/
├── dsc80-2026-su-private/
├── dsc80-2026-su/
├── dsc80-2026-su-website/
├── dsc80-grades/
└── practice.dsc80.com/
```

---

## ⚠️ The one that catches everyone

> `dsc80-2026-su` and `dsc80-2026-su-website` are **the same GitHub repository**, checked out twice on two different branches (`main` and `gh-pages`). They are not two repos that happen to have similar names.

That means:

- **Never merge or copy files between those two folders as if they were unrelated.** They share history. Copying `_modules/` into the `main` branch, or `labs/` into `gh-pages`, makes a mess that's annoying to unwind.
- If you push one and then can't push the other, that's normal. Run `git pull --no-rebase` in the second one and push again.
- When someone says "push to the website," they mean the `gh-pages` checkout.

Always check where you are before committing:

```bash
git rev-parse --abbrev-ref HEAD    # which branch
git remote -v                      # which repo
```

---

## Which direction content flows

```
dsc80-2026-su-private   (you edit here)
        │
        ├──── built + copied ────>  dsc80-2026-su        (students clone this)
        │
        └──── converted to HTML ─>  dsc80-2026-su-website (students read this)
```

The private repo is upstream of both. **Edits you make directly in the public repo or the website will be silently overwritten** the next time someone publishes that lab or lecture. The only exception is the website's `_modules/`, `_staffers/`, and standalone pages like `syllabus.md`, which have no upstream and are meant to be hand-edited.

`dsc80-grades` and `practice.dsc80.com` are independent — nothing flows into them.

---

## Setting up the private repo

```bash
git clone git@github.com:dsc-courses/dsc80.git dsc80-2026-su-private
cd dsc80-2026-su-private
conda env create -f environment.yml
conda activate dsc80
```

There's also a `uv` path (`uv sync`) and a Nix flake for the maintainer's full setup with LaTeX and the `automata` CLI. You don't need Nix to build or publish an assignment.

> ⚠️ **If you use `uv`, read this.** `uv sync` will *uninstall* packages that aren't declared in `pyproject.toml`'s main dependency list, including several the scripts import. After syncing, run:
>
> ```bash
> uv pip install colorful pyperclip lxml jupyterlab-rise jupyterlab-mathjax3
> ```
>
> Without `colorful`, `scripts/mkassignment` dies immediately with `ModuleNotFoundError`.

Sanity-check the environment by building one lab (see [[Developing an assignment]]), or by running the test suite:

```bash
pytest -n auto
```

---

## About `vars.yaml`

`dsc80-2026-su-private/vars.yaml` holds per-offering settings — quarter name, lecture times, Gradescope and Campuswire links, the first lab's due date. Assignment metadata interpolates from it with `${ vars.labs.due_datetime_of_first }` and similar.

Its header comment says it's only used by one instructor and can be ignored. **That's not true anymore** — the `publication.yaml` files read from it. Treat it as live.

> ⚠️ Parts of `vars.yaml` are still Fall 2025: `start_of_first_week`, `lectures.datetime_of_first`, and the `exams:` dates. The Summer 2026 lab and project due dates in it *are* current. The Gradescope and Campuswire URLs in `vars.yaml` also **disagree with the ones in the website's `_config.yml`** — the website's are the correct ones. Check with the instructors before trusting either for anything student-facing.
