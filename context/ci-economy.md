# CI economy's measured impact

ci-economy would run each CI job and release step only when what it checks has changed. A
measurement on 2026-12-01 kept it in the backlog: the waits it removes are short.

## Measurements

GitHub Actions runs since 2026-09-01 across the goal's 25 repositories: 1,855 runs, 98% green.
Wall time counts queueing.

- Pull request CI, which `marathon checks` waits on: median 1.3 min, p90 3.1.
- Push CI on main, which `[remote] ci` waits on before a tag: median 1.1 min, p90 4.3.
- Tag Release workflow: median 0.2 min, p90 0.5.
- docproc is the slowest, at about 4 min; every other repository's median is 3.8 min or less,
  and all but capstone-mikoshi and go-web-service are at 2.1 or less.
- webappgen's macOS workflow takes 15 min but ran twice in the period.
- 196 of 672 merged pull requests, 29%, touched only context, roadmap, records, or Markdown.

## Estimate

Skipping the check on those pull requests saves about 4 h, and reusing the pull request's
result at release instead of watching push CI saves 3–4 h: 7–8 h of session wait per quarter,
about 0.7 min per pull request, against workflow changes in 25 repositories. Revisit when CI
times grow, such as docproc's or a slow new check.
