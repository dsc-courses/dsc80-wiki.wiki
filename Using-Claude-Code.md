Two of the routine jobs on this wiki have been packaged as [Claude Code](https://claude.com/claude-code) **skills** — a skill is just a Markdown file of instructions that Claude loads when you ask for that task by name. They cover the boring, repeatable path: releasing a lab whose content is already finished, and pushing out a mid-quarter grade update where nothing about the setup has changed.

**They are deliberately narrow.** Both skills stop and hand back to you the moment something needs a judgment call — a failing build, an ungraded category, a curve, anything that would change someone's grade. That boundary is the point. Use them to save yourself the fifteen minutes of copying directories and remembering which flag `cp` needs; don't use them to decide anything.

You do not need to use any of this. Every page here works fine typed by hand.

---

## Installing the skills

They're checked into this repo under `skills/`, and they belong in the repo where the work happens:

```bash
# assignment publishing -> the private repo
mkdir -p dsc80-2026-su-private/.claude/skills
cp -R dsc80-wiki/skills/publish-assignment dsc80-2026-su-private/.claude/skills/

# grade report updates -> the grades repo
mkdir -p dsc80-grades/.claude/skills
cp -R dsc80-wiki/skills/update-grade-report dsc80-grades/.claude/skills/
```

They may already be there — check `.claude/skills/` first. Start `claude` from that repo's root and type `/` to see them listed.

**Note:** the private repo gitignores `.claude/`, so your copy of `publish-assignment` is local to your machine and everyone installs their own. `update-grade-report` *is* committed in `dsc80-grades`, so you get that one just by cloning. Either way, the copies in this wiki's `skills/` folder are the canonical ones.

---

## `/publish-assignment`

Run from `dsc80-2026-su-private`. Covers Steps 2 through 6 of [[Publishing an assignment]]: build, copy `build/student/` to the public repo, verify no solutions leaked, commit, and add the `url:` line to the website schedule.

```
> publish lab 5
```

What it will not do: write or fix questions, change due dates, upload the autograder zip to Gradescope, or trigger the website deploy. The last two are web UI actions — it'll remind you they're outstanding.

**Still check yourself before the deploy goes out:**

```bash
cd dsc80-2026-su
grep -rl "BEGIN SOLUTION" labs/lab05     # must print nothing
```

The skill runs this too, but it's thirty seconds and it's the mistake that matters most.

---

## `/update-grade-report`

Run from `dsc80-grades`. Covers [[Updating the grade report]]: fetch the gradebook, recalculate, read the warnings back to you, spot-check a report, commit, and remind you to hit **Regrade All Submissions**.

```
> update the grade report
```

It'll ask whether another engagement week has closed, because nothing in the data can tell it that.

What it will not do: enable a category, touch the curve or letter bins, flip `end_of_quarter`, or change weights and deadlines. Everything in [[End of quarter grades]] is off-limits to it by design — those decisions are worth a person's attention, and a wrong one is visible on 47 students' reports within a minute of the next regrade.

---

## Other things it's genuinely good for

Not skills, just asking:

- **"Why does this student's test fail?"** — paste their code. Much faster than reading it cold at 11pm.
- **"What changed in this student's grade since last week?"** — it can diff the two CSVs and explain the delta in plain English.
- **"Draft a Campuswire post announcing Lab 5 grades."** — then edit it. The tone always needs a pass.
- **Explaining the tooling.** "What does `mkassignment check` actually run?" is answered faster by asking than by reading the script.

---

## Where it's a bad idea

- **Anything that changes a grade** without a person reading the result. Enabling a category, applying a curve, resolving a slip-day edge case.
- **Writing exam or assignment questions from scratch.** It's fine for a first draft you then rewrite, but questions need to match the course's actual difficulty and phrasing, and it doesn't know either.
- **Anything with student data leaving the machine.** Don't paste names, emails, or PIDs into a chat window. Student code for a debugging question is fine; a roster is not.
- **Publishing without looking.** Read the diff before every push. This holds whether a person or a model staged it.

---

## If you improve a skill

The copies under `.claude/skills/` in each repo are the ones that run; the copies in this wiki's `skills/` folder are the reference. If you fix one, update both, and mention it on Campuswire so nobody's running a stale version.
