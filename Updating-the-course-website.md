[dsc80.com](https://dsc80.com) is a Jekyll site living on the **`gh-pages` branch** of the public repo, checked out locally as `dsc80-2026-su-website`. If that sentence is surprising, read [[Repository map]] first.

---

## ⚠️ Pushing does not deploy

The site is built by a GitHub Action with **`workflow_dispatch` as its only trigger** — there is no push trigger. Your commit sits on `gh-pages` doing nothing until someone with write access opens the repo's **Actions** tab and runs the workflow by hand.

This surprises everyone at least once. If your change isn't live, check whether the deploy was ever triggered before you start debugging Jekyll.

---

## Running the site locally

Worth doing for anything more than a one-line edit:

```bash
cd dsc80-2026-su-website
bundle install            # first time, or after Gemfile changes
bundle exec jekyll serve  # live-reloading preview
```

That needs Ruby and Bundler, not Python. `bundle exec jekyll build` builds into `_site/` without serving.

---

## What's where

| You want to change | Edit |
|---|---|
| The weekly schedule | `_modules/week-NN.md` |
| Staff photos and bios | `_staffers/<lastname>-<firstname>.md` |
| Syllabus, resources, office hours, tech support | the matching `.md` at the repo root |
| The Project 4 dataset pages | `proj04.md` and `proj04-*.md` |
| Campuswire / Gradescope / GitHub links | `_config.yml`, under `urls:` |

**Use `site.urls.<name>` in templates, never a hardcoded link.** Everything external is defined once in `_config.yml`:

```yaml
urls:
  campuswire:  'https://campuswire.com/c/GFE94B1CF'
  gradescope:  'https://www.gradescope.com/courses/1341686'
  practice:    'https://practice.dsc80.com/'
  github:      'https://github.com/dsc-courses/dsc80-2026-su'
```

Referenced in a page as `{{ site.urls.campuswire }}`.

> ⚠️ The Gradescope and Campuswire URLs in `_config.yml` **disagree with the ones in the private repo's `vars.yaml`.** The website's are the ones students use, so treat those as correct and ignore `vars.yaml` for anything student-facing.

---

## The schedule

Each week is one file, `_modules/week-01.md` through `week-05.md`, front matter only:

```yaml
---
title: Week 1 – From BabyPandas to Pandas / DataFrames
weekNumber: 1
days:
- date: '2026-08-03'
  events:
  - name: LEC 1
    type: lecture
    title: Introduction, Data Science Lifecycle
    reading: '[Ch. 1](https://learningds.org/ch/01/lifecycle_intro.html)'
    html: resources/lectures/lec01/lec01.html
  - name: LAB 1
    type: lab
    title: Python, NumPy, and Pandas
    url: https://github.com/dsc-courses/dsc80-2026-su/tree/main/labs/lab01
    reading: ''
---
```

`type:` is what styles the entry — `lecture`, `lab`, `proj`, `disc`, `exam`, `canceled`.

Most of the time you're hand-editing these: adding a `url:` when a lab goes out, an `html:` when a lecture is published, or a one-off announcement. That's normal and expected.

### Regenerating weeks from the calendar

```bash
cd dsc80-2026-su-website
python scripts/generate_modules.py scripts/schedule_su26.csv
```

Run it **from the repo root**, not from `scripts/`. It reads a CSV export of the course calendar (columns `Week`, `Week Title`, `Date`, `Lecture`, `Discussion`, `Lab Due`, `Project Due`, `Readings`, …) and writes one `_modules/week-NN.md` per week.

> ⚠️ **Only run this on weeks that haven't happened yet.** It overwrites each week's file completely, and it only ever writes four keys per event — `name`, `type`, `title`, `reading`. Every `url:`, `html:`, `practice:`, and `solutions:` line is hand-added afterward, so re-running it over a past week silently deletes every link on the schedule for that week.

If you need to regenerate a mid-quarter week, copy the existing file somewhere first and paste the links back in afterward.

---

## Staff pages

One file per person in `_staffers/`:

```markdown
---
name: Jane Doe
role: Tutor
pronouns: they/them
email: jdoe@ucsd.edu
photo: assets/staff-images/doe-jane.jpg
description: 1st year Masters Student, Computer Science, Revelle
hometown: San Diego, CA
---

A sentence or two of bio.
```

`role` drives which section of `staff.md` they appear in — `Instructor`, `TA`, `Tutor`, or `Mascot`. There's a parallel `_staffersnobio/` with name-and-photo-only versions, used for the homepage banner.

---

## Troubleshooting

**My change isn't live.** Did anyone trigger the deploy? See the top of this page.

**A Liquid syntax error about `event.9am`.** Newer Liquid versions reject a digit right after a dot. In `_layouts/module.html`, change `event.9am` and `event.10am` to `event['9am']` and `event['10am']`.

**Git won't let me push.** You probably just pushed the `main` branch of the same repo. Run `git pull --no-rebase`, then push.

**The whole week's links vanished.** Someone re-ran `generate_modules.py` over a past week. Recover them from git history — `git log -p _modules/week-NN.md`.
