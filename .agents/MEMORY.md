# Project memory (max 250 lines, prune every session)

Updated: 2026-12-03 | Version: 0.1.0 (released) | Phase: 7 done

Live state for the next session. Keep it short and current; git keeps the history.
Decisions go to `.agents/decisions/`, reusable knowledge to `.agents/KNOWLEDGE.md`.

## Current state (max 20)

- Phases 0 to 7 done. 0.1.0 published on 2026-11-27 (tag `v0.1.0` at d8898d4) after the owner's approval:
  release with both archives, documentation at https://scobjuan.github.io/ticketboost/.
- Published asset checked: both archives identical and equal to the build checked before merging; clean install
  on GLPI 11.0.12 and 12.0.1, logo in the plugin list, e2e 196 passed, no plugin lines in the PHP log,
  uninstall left no table, setting or right.
- Listed in the GLPI plugin catalog (owner checked on 2026-12-03); not yet in the in-app marketplace.
- `main` is protected by a ruleset (pull request, 10 required checks, linear history, squash only).
- Facts the code relies on: two bundles (ADR 0019); use `Rights::has()` (int in GLPI 11, bool in 12).
- Commits carry no `Co-Authored-By` trailers and PR texts no tool footer (RULES.md), even when a tool
  suggests them; commit scopes are limited to the commitlint list.

## In progress (max 10)

- Branch `docs/release-0.1.0`: these notes. Local commit; push and merge it with the owner's approval.

## Next steps (max 20)

1. Owner chose option A on 2026-12-03: push and merge `docs/release-0.1.0` (PR title
   `docs(agents): record the 0.1.0 release and the catalog listing`), merge PR #25 (Dependabot replaced #23 with it
   on 2026-12-03: 10 minor and patch development updates, 10 checks passing), delete the merged branches on GitHub
   (`docs/release-ready`, `build/plugin-logo`, `ci/stylelint`, `test/group-assignment`, `docs/pre-release`). The
   agent's permission check refused the push: the owner allows it or runs the push, then the rest follows.
2. Catalog listing done (2026-12-03). The owner asks for the marketplace by email to glpi@teclib.com (steps
   in KNOWLEDGE, "Tooling learnings"; English draft given again on 2026-12-03). Optionally set the repository
   homepage to the documentation site.
3. After 0.1.0, candidates: skip the bootstrap request on the login page (it answers 401); delete the
   preference row when a user is purged; `ActorSearch` scans at most 100 users and the assignee check
   ignores account validity dates; solution templates (ADR 0022).

## Blockers and waiting on owner (max 10)

- Permission to push for "Next steps" 1; the owner's marketplace email, then Teclib's answer ("Next steps" 2).

## Open questions (max 10)

- None. Settled 2026-11-25: Ctrl+N and Ctrl+P held together run the browser action by design (tap Ctrl,
  release, then the letter); the repository stays public; the quick close takes free text only.

## Environment status (max 15)

- Host: Arch Linux (kernel 7.3.4), Node 24, pnpm 12.16.1, podman 6.1.4, podman-compose 1.6.0, msgfmt, ffmpeg; no
  PHP, no Docker. Development containers running since 2026-12-03; GLPI 12 also holds announcement demo data
  outside the seed (users `laura`, `martin`, `carlos`, five tickets requested by `carlos`): `make reset` drops it.
- Throwaway containers `tbrel-glpi11`, `tbrel-glpi12`, `tbrel-db`, `tbrel-docs` (ports 8111 to 8113) and
  network `tbrel`, used for the owner's manual review, still running on 2026-11-27: the owner removes them.
- Images pulled: mariadb:10.11, glpi/glpi:11.0.12 and 12.0.1, githubactions-glpi-apache php-8.2-glpi-11.0.x
  and php-8.3-glpi-12.0.x, githubactions-mariadb:10.11, playwright:v1.65.1-noble, mkdocs-material:9.8.1,
  actionlint:1.7.12.
- Playwright browsers on the host: chromium, firefox (webkit needs `make e2e-container`).
- Agent shells have no SSH agent socket: push over HTTPS with
  `git -c credential.helper= -c credential.helper='!gh auth git-credential' push https://github.com/scobjuan/ticketboost.git <branch>`.
- A local agent link exists (created with `pnpm agents:link`, excluded via `.git/info/exclude`).

## Session log (max 40)

- 2026-11-25 Release preparation in PR #18, checked on clean GLPI installs. Stopped at: owner ended the
  session before merging. Next: "Next steps" 1.
- 2026-11-27 Merged #18 and #20 to #22, protected `main`, accepted ADR 0023 and 0024, checked the final
  package on clean installs. Stopped at: release not published.
- 2026-11-27 Owner reviewed the package by hand and approved: merged PR #3, published 0.1.0, checked the
  published asset, explained the catalog submission. Stopped at: owner ended the session; notes only in
  the local branch. Next: "Next steps" 1.
- 2026-12-03 Owner confirmed the catalog listing; gave the marketplace email draft and an announcement post
  draft (outside the repository). Stopped at: waiting on the owner. Next: "Next steps" 1.
- 2026-12-03 Owner chose option A; push refused by the agent's permission check. Made the 27 s announcement
  video outside the repository. Stopped at: push not allowed. Next: "Next steps" 1.

## ADR index

- See `.agents/decisions/README.md`.
