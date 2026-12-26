# AGENTS.md

Instructions for agents (Claude, Codex, Copilot and others) working in this repo.

## Working on find-fel-nzbdav

This Python CLI checks movie releases for Dolby Vision Profile 7 Full Enhancement Layer
(FEL). Follow the command you are changing from `src/cli.py`.

- For a title, a titles file or a resumed batch, follow `src/workflow.py` from Hydra search
  through NZBDAV import, WebDAV discovery and media probing. Keep the adapters injectable.
  Use the verdict constants and result types in `src/models.py`.
- With no title or titles file the CLI scans pending rows in an existing SQLite database.
  Check `src/db.py` and both the sequential loop and the pool callback in `src/cli.py`.
  Multiple configured endpoints select `src/parallel.py`.
- The separate `catalog` command uses `src/bluray_com.py` for discovery and cached HTML
  and `src/catalog.py` for deduplication and rendering. Keep it usable without Hydra credentials.
- Keep CLI help, `README.md`, `src/config.py` and `pool.yaml.example` consistent. Check
  the explicit `py-modules` list in `pyproject.toml` when adding modules. A source-tree
  test run alone cannot establish that a wheel contains them. Keep `CLAUDE.md` importing
  this file and leave the generated Oxide section intact.

## Setup and validation

Use Python 3.11+ and uv from the repository root. Run `uv sync` to install the project,
PyYAML and the pytest development group. Use the checked-in launcher, which runs
`src/cli.py` directly to avoid hidden editable-install path files on macOS with Python 3.14.

- Smoke-test argument parsing with `./find-fel-nzbdav --help` and
  `./find-fel-nzbdav catalog --help`.
- For batch behavior run `uv run pytest -q tests/test_workflow.py tests/test_cli.py tests/test_parallel.py`.
  For other changes select the matching test modules under `tests/`.
- Run `uv run pytest -q` for the full suite. Use fake clients, HTML fixtures,
  injected command runners and temporary databases. Retry tests can take time.
  There is no configured lint, formatter, benchmark or GitHub Actions job.
- Keep live checks separate. Get explicit authorization before live searches, scraping,
  NZB submissions, pool sampling or changing real databases with `scripts/clean_find_fel_db.py`.
  A live scan uses NZBHydra2, NZBDAV and WebDAV. Probing also needs `ffmpeg`, `ffprobe`,
  `mediainfo` and `dovi_tool` on PATH. See the README for configuration.
- Keep `.env`, `pool.yaml`, databases, logs and caches local. Exclude personal names,
  credentials, host paths, internal infrastructure and machine settings from files,
  commits and GitHub discussions. Preserve GitHub Pages and deployment settings.

## Code Review Rules

Report concrete regressions with the triggering input, affected path, impact and missing test.
Prioritize lost progress, credential leaks and incorrect verdicts.

- Distinguish zero raw Hydra hits (`unknown`) from hits with no 4K video or no eligible DV
  candidates (`not_fel`). Flag deduplication that drops alternate download links for the
  same release. A failed import or inconclusive probe should allow the next candidate.
- Match queue and history entries by job ID, bound polling and check storage path conversion
  and largest-MKV selection. Flag leaking API keys, URL credentials or authorization headers
  through HTTP errors, command summaries, JSON or logs.
- Preserve the fast RPU probe before slower sampling in `src/probe.py`. Test ambiguous
  Profile 7 results and the enhancement-layer bitrate threshold. Stop at the first definitive
  profile verdict, including MEL. Never persist an undetected profile as a negative.
- Check `should_persist_result` before upserts and keep pending rows retryable. Flag shared
  SQLite writes from worker threads, jobs sent to the wrong endpoint and work dispatched
  after a failure-streak abort. Check completion order, one JSON record per title, log flushing
  and scan exit codes (3 for abort, otherwise 0 for any definitive verdict and 2 for none).
- Check Blu-ray.com result hostnames even on protocol-relative links, duplicate detail URLs
  across pages and invalid cached responses. Test edition suffixes that resemble country
  labels and missing release dates. Preserve request delays and country-specific caching.

## Development Workflow and Definition of Done

Apply the Appz4Fun lifecycle to every repository change, including docs, dependencies, fixes,
features, refactors and performance work. Respect explicit narrower scope such as local-only,
review-only, no merge or no deployment. Within authorization own delivery end to end. Decide
routine matters independently and continue through waits, corrections and verification.

1. **Claim before implementation.** Search GitHub issues, existing work, branches and PRs.
   Coordinate with the current owner and avoid duplication. Reuse an appropriate issue or create
   one with a meaningful title, problem, expected behavior, acceptance criteria and reproduction
   steps for bugs where applicable. Comment that you are working on it. Claim only the current
   queue item and reference it throughout delivery.
2. **Start current.** Inspect `git status`, preserve all unrelated and uncommitted work, fetch
   origin and create a dedicated branch following repository naming conventions from the latest
   `origin/main`. Isolate concurrent or unrelated work in a separate worktree. Never interfere
   with another contributor's branch or push development changes directly to main.
3. **Plan and implement.** Check acceptance criteria against the implementation, tests, downstream
   dependencies and compatibility risks. For complex work plan implementation and validation first.
   Fix the root cause. Follow existing architecture and conventions with straightforward, maintainable
   production code. Avoid unrelated refactors and unnecessary dependencies. Preserve compatibility
   unless a break is explicitly authorized. Handle edge cases and failures, preserve observability,
   privacy, security and data integrity, update affected docs and examples and remove debug code.
4. **Validate locally.** Run applicable formatting, lint, static and type checks, builds, unit,
   integration, end-to-end, regression, coverage, platform and performance checks above or in the
   affected component. Add or update tests. For bugs reproduce and show the regression test failing
   before the fix where practical, then passing. Test features with normal, invalid, boundary and
   failure inputs and existing integrations. For performance compare baseline and candidate with
   equivalent hardware and inputs, measure improvement and check correctness and resource use.
   Investigate unexpected failures, distinguish pre-existing problems, fix regressions and rerun
   affected checks. Report skipped, unavailable and failed checks accurately.
5. **Self-review before committing.** Read the entire diff against acceptance criteria. Check for
   unintended behavior, unrelated files, sensitive data, generated artifacts and missing tests or
   documentation. Run `git diff --check` and correct issues. Stage only task changes.
6. **Commit and publish.** Use descriptive messages following repository conventions. Sign
   commits when required or configured. Push the branch to GitHub and verify the expected
   remote commits and head. Never overwrite anyone else's work.
7. **Open a focused PR to main.** Use a descriptive title and link the issue. Explain the problem,
   implementation, architectural decisions, validation, compatibility and remaining risks. Include
   measurements for performance work and screenshots or demos for visual changes.
8. **Obtain independent review.** Request Codex review on the published head unless automatic or
   existing review already covers it or is running. Avoid duplicate requests. Run review and CI
   concurrently when practical. Wait for completed review and verify the exact SHA. Self-review,
   timeouts and silence never count. Only if Codex is demonstrably unavailable, malfunctioning or
   out of tokens, use an independent cleanroom reviewer in a fresh context. Give them the original
   issue and criteria. Have them read applicable instructions, inspect the full changes, surrounding
   code and tests, independently assess correctness and regressions and report actionable findings
   without the implementer's conclusions. Record the fallback reason and results in the PR.
9. **Address every human and automated comment.** Investigate each. Fix valid findings, add
   regression coverage where applicable, revalidate, commit and push, then reply directly explaining
   the fix. Verify disputed behavior and reply with supporting evidence. Resolve each thread only
   after addressing it. Acknowledge general comments even when GitHub offers no resolution control.
   After each push verify the remote head, obtain fresh independent review and repeat until the
   latest revision is reviewed, all findings addressed, all comments answered and all threads resolved.
10. **Require green CI/CD.** Monitor every applicable check to successful completion. Read actual
    failure logs, investigate flakiness instead of blind retries, fix causes, revalidate and push
    corrections through review. Resume after monitoring timeouts. Never weaken tests, skip required
    checks or bypass protections or approvals.
11. **Recheck immediately before merge.** Fetch origin, verify the branch includes latest main
    and check for conflicts. If main moved, update the branch, resolve conflicts carefully, rerun
    affected local checks and repeat publication, independent review and CI. Repeat if another PR
    lands first. Confirm the current head is the reviewed and validated SHA, all feedback is handled,
    checks are green, required approvals and protections are satisfied and the PR is mergeable.
12. **Squash through GitHub.** Use server-side Squash and merge into main via GitHub UI, API or CLI
    with a meaningful title and description. Never squash locally, push a local merge to main or
    use administrative overrides. Confirm GitHub reports the PR merged.
13. **Verify delivery.** Record the squash SHA, fetch remote main and verify the commit, GitHub
    signature and expected content there. Monitor applicable post-merge workflows through success.
    Investigate and address failures through this workflow. Do not initiate extra deployments
    outside scope or claim deployment without verifying it.
14. **Close the issue.** Even after automatic closure, comment on the original issue with the
    change, cause where relevant, how it works, validation results, behavior or performance impact,
    PR link, squash SHA and follow-ups. Close it after verification and confirm closed status.

### Definition of Done

Check every applicable item before declaring delivery complete.

- [ ] Issue identified and claimed by comment. Dedicated branch started from current main.
- [ ] Implementation and acceptance criteria complete. Tests and docs updated as needed.
- [ ] Local validation passed and entire diff self-reviewed. Commits pushed and PR linked.
- [ ] Latest head independently reviewed. Findings addressed, comments answered and threads resolved.
- [ ] Latest main included, CI/CD green, protections and required approvals satisfied.
- [ ] GitHub squash merged, SHA and changes verified on remote main and post-merge checks passed.
- [ ] Completion posted and issue confirmed closed.
- [ ] Final report delivered with issue and PR URLs, changes, tests and results, independent review
      outcome, findings and resolutions, CI/CD status, squash SHA, merge verification, issue status
      and remaining limitations or follow-ups.

If genuinely blocked, report completed work, the blocker, attempts, remaining work and required
intervention. Keep ownership through routine waits and never report incomplete work as done.

<!-- oxide:start -->
## Design system (Oxide)

This project is part of [Appz4Fun](https://github.com/Appz4Fun) and follows its shared design system,
**[Oxide](https://appz4fun.github.io/design-system.html)**. Every docs site, README, web UI, picture and diagram here uses it.
This section is generated by `tools/agents_section.py` in
[Appz4Fun/appz4fun.github.io](https://github.com/Appz4Fun/appz4fun.github.io), so change it there, not here.

- **Identity:** product id `find-fel`, metal **Chrome cyan**. The accent is `#0b6578` in the light theme
  and `#6fcbe0` in the dark theme. Use it only for links, the primary action and this product's mark.
- **Base palette:** paper `#f7f4ef` / `#12100e`, surface `#ffffff` / `#1b1714`, ink `#1c1916` / `#f1eae2`,
  muted `#5c534b` / `#b3a79b`, lines `#e4dcd2` / `#352e28` (light / dark).
- **State colors mean the same in every product:** patina `#1d6f60` / `#6cc9b4` healthy or done, steel
  `#3d5a73` / `#9ab8d1` note or reference, amber `#8a5a00` / `#e3b45a` needs attention, ember `#b02a1f` /
  `#f2867a` failure or danger. Don't use the product accent for state, and don't add other accent colors.
- **Contrast:** every text color must pass WCAG AA (4.5:1) on its background in both light and dark themes.
- **Web pages and docs sites:** link `https://appz4fun.github.io/oxide/oxide.css` and set `data-product="find-fel"` on `<html>`.
  Use `var(--accent)`, `var(--accent-soft)` and the semantic tokens instead of hard-coded hex values. On MkDocs
  Material or VitePress, set the theme's primary/brand color to the accent pair above instead of a stock palette.
- **Type and shape:** the system font stack for text and `ui-monospace` for labels, eyebrows, tags and code.
  Radius 10 px for panels and 6 px for controls, 1 px borders, and shadows only on hover or floating panels.
- **Mark:** the hexagon glyph at `https://appz4fun.github.io/assets/glyphs/find-fel.svg` (`find-fel-dark.svg` on dark backgrounds).
  Use it as the favicon and masthead logo. Don't redraw it or invent a new logo.
- **README:** the product card is `https://appz4fun.github.io/assets/cards/find-fel-light.svg` and `-dark.svg` (small). Embed it with
  `<picture>` and `width="49%"` as shown in the design-system docs. Color shields with the light accent,
  for example `https://img.shields.io/badge/docs-site-0b6578`.
- **Diagrams:** Mermaid `classDef`s and charts use the accent for the main path, the state colors for outcomes
  and muted ink for everything else.
- **Writing:** plain and functional, using GitHub alert syntax (`> [!NOTE]`, `> [!WARNING]`) for callouts.
- **Changing the name, tagline, metal or card:** edit `oxide/products.json` in Appz4Fun/appz4fun.github.io and
  run `python3 tools/build.py`. It regenerates the cards, CSS and org READMEs, and fails on AA contrast.
<!-- oxide:end -->
