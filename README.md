# CSC 374: Interdisciplinary Coding (Spring 2027)

Course website for CSC 374 D01 at Dakota State University, January 11 to May 7,
2027. The site is built with Hugo and the
[Console theme](https://github.com/DSU-Digital-Sound-Design/t-console-theme).
It has no slide decks.

```bash
git submodule update --init --recursive
hugo server
```

## Where things go

| What | Where |
|---|---|
| Week-by-week plan | `content/schedule.md` |
| Topic menu | `content/topics.md` |
| Discussion-leader guide | `content/leading.md` |
| Meeting plans for weeks 1 and 2 | `content/meetings/` |
| Project briefs, with due dates and rubrics in the front matter | `content/projects/` |
| Syllabus | `content/syllabus.md` |
| Colors, menu, course facts | `hugo.toml` |

## Changing the schedule

`## 1/18` starts a dated entry. This course has no fixed meeting day, so each
week is written under its Monday and shows as "Week of 1/18". Deadlines go under
their own dates.

To move a topic, move its `[topic]` line and the indented question under it.
Anything tied to a project stays where it is. When someone signs up to lead,
replace "open" on the `[leader]` line. This repository is public, so get
students' permission before posting names, or keep the sign-up list in D2L.

If a deadline moves, change it in the schedule, the project's front matter and
body, and the table in `content/projects/_index.md`.

Merging to `main` publishes the site through GitHub Actions.
