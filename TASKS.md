# Issue tracking for Kasvimuseo

Rules for TASKS.md usage are at the bottom of the file.
This file is for the maintainer and the contributors who pick up work.
It sets the order of the open work.
The maintainer verified the proposals of the repository review of 2026-10-04 on 2026-10-06.
Tasks 10, 11, 12, and 14 come from the integration of the deployment split and the Django 6.0 upgrade.
Task 13 carries over the open iPad checks of issue 056.
On 2026-10-07 the maintainer decided that the iframe loader deduces the catalogue origin without `data-site-url`; task 5 carries that.

## Unverified proposals

- [19] Remove the orientation work-around after the photologue fix (issue 089)
  <!-- hai:{"updatedAt":"2026-10-19T15:28:58.741Z"} -->

## Ordered backlog

## Scheduled

## In Progress

- [~] [*] Apply vault 475 completion rules and retire finished records
      <!-- hai:{"id":"simple-9231a565-7056-4ad6-aebe-73318be68e6b","createdAt":"2026-11-29T18:02:09.933Z","updatedAt":"2026-11-29T18:02:09.933Z"} -->

## Completed / Accepted

- [x] [24] Strip location data from uploaded originals
    - Depends on: [21], [22]

      <!-- hai:{"id":"simple-647892a7-9c66-41f8-bdea-a096264e4054","labels":["steward","security"],"createdAt":"2026-10-25T16:25:00.669Z","updatedAt":"2026-11-08T20:06:47.998Z"} -->

- [x] [23] Check the message origin in the iframe loader
    - Depends on: [21]

      <!-- hai:{"id":"simple-3794ce84-142d-4940-ad49-71e5a16d6149","labels":["steward","security"],"createdAt":"2026-10-25T16:25:00.519Z","updatedAt":"2026-11-04T07:00:34.219Z"} -->

- [x] [22] Move Pillow, Django and sqlparse past their published advisories
    - Depends on: [21]

      <!-- hai:{"id":"simple-e60a3f3f-8c9c-45a9-b248-71443be0c346","labels":["steward","security"],"createdAt":"2026-10-25T16:25:00.354Z","updatedAt":"2026-11-14T19:21:11.712Z"} -->

- [x] [21] Make the app and browser suites run on NixOS with PostgreSQL tools from
  Nix
      <!-- hai:{"id":"simple-fa9542b6-11e5-4cfd-9fd9-cbb4bfebd78b","labels":["steward"],"createdAt":"2026-10-25T16:25:00.185Z","updatedAt":"2026-10-25T17:56:28.695Z"} -->

- [x] [20] Security scan of the kasvimuseo app: login, authorization, uploads,
  templates, settings and dependencies
      <!-- hai:{"id":"simple-6d11db1d-3c0a-4a28-a9da-b87e6809c7ec","labels":["steward","security"],"createdAt":"2026-10-25T14:33:47.150Z","updatedAt":"2026-10-25T16:22:15.997Z"} -->

- [x] [18] Turn uploaded originals upright before photologue stores them (issue 089)
  <!-- hai:{"updatedAt":"2026-10-15T20:24:41.424Z"} -->

- [x] [17] Fix the intermittent chromium label merge failures
  <!-- hai:{"id":"simple-b467c2b06b2151b8","updatedAt":"2026-10-15T08:14:02.732Z"} -->

- [x] [13] Finish the iPad label checks (issue 056)
  <!-- hai:{"updatedAt":"2026-10-12T13:21:45.480Z"} -->

- [x] [*] Send machine-specific agent memories to private memory
  <!-- hai:{"id":"simple-c33f461b-afc6-4256-bcad-1d9e800b8b9f","createdAt":"2026-10-11T20:52:49.339Z","updatedAt":"2026-10-12T13:16:26.931Z"} -->

- [x] [12] Decide how to handle the rotation regression in photo effects (issue 089)
    - Depends on: [10]
  <!-- hai:{"updatedAt":"2026-10-15T07:27:15.120Z"} -->

- [x] [9] Integrate and publish the public cleanup
    - Depends on: [1], [2], [3], [4], [5], [6], [7], [8]
  <!-- hai:{"updatedAt":"2026-10-14T13:33:27.153Z"} -->

- [x] [16] Move the images and the locks to Python 3.13
    - Depends on: [10], [11]
  <!-- hai:{"updatedAt":"2026-10-11T20:57:32.291Z"} -->

- [x] [8] Refresh public documentation after the repository split
    - Depends on: [2], [3], [5], [6], [7], [10]
  <!-- hai:{"updatedAt":"2026-10-12T13:20:48.438Z"} -->

- [x] [14] Close the runtime upgrade programme (issue 036)
    - Depends on: [10]
  <!-- hai:{"updatedAt":"2026-10-11T20:54:38.935Z"} -->

- [x] [6] Declare the project license
  <!-- hai:{"updatedAt":"2026-10-11T16:05:28.965Z"} -->

- [x] [5] Deduce the catalogue origin in the iframe loader
  <!-- hai:{"updatedAt":"2026-10-11T16:01:58.915Z"} -->

- [x] [11] Move the browser tests to Playwright 1.63
  <!-- hai:{"updatedAt":"2026-10-11T14:29:38.572Z"} -->

- [x] [3] Replace operational data and personal examples
    - Depends on: [10]
  <!-- hai:{"updatedAt":"2026-10-11T20:52:31.026Z"} -->

- [x] [4] Track exclusions for private local state
  <!-- hai:{"updatedAt":"2026-10-12T13:19:50.781Z"} -->

- [x] [10] Integrate the Django 5.2 and 6.0 upgrade
  <!-- hai:{"updatedAt":"2026-10-10T18:41:43.157Z"} -->

- [x] [7] Preserve vendored dependency license notices
  <!-- hai:{"updatedAt":"2026-10-12T13:18:01.202Z"} -->

- [x] [1] Exclude private settings from release packages
  <!-- hai:{"updatedAt":"2026-10-12T13:16:55.964Z"} -->

- [x] [2] Keep contributor memories portable
  <!-- hai:{"updatedAt":"2026-10-11T16:05:02.635Z"} -->

- [x] [15] Use `main` base branch
  <!-- hai:{"id":"simple-62a534f6-9f9d-4252-8c7a-eb3b68ad8167","priority":"none","labels":[],"createdAt":"2026-10-06T19:33:17.859Z","updatedAt":"2026-10-10T09:18:34.698Z"} -->

[1]: docs/tasks/01-exclude-private-settings-from-packages.md
[2]: docs/tasks/02-keep-contributor-memory-portable.md
[3]: docs/tasks/03-replace-operational-data-and-personal-examples.md
[4]: docs/tasks/04-track-private-state-exclusions.md
[5]: docs/tasks/05-document-and-test-iframe-origin-configuration.md
[6]: docs/tasks/06-declare-project-license.md
[7]: docs/tasks/07-preserve-vendored-license-notices.md
[8]: docs/tasks/08-refresh-public-documentation.md
[9]: docs/tasks/09-integrate-and-publish-public-cleanup.md
[10]: docs/tasks/10-integrate-the-django-5-2-and-6-0-upgrade.md
[11]: docs/tasks/11-move-the-browser-tests-to-playwright-1-63.md
[12]: docs/tasks/12-decide-the-photo-effect-rotation-regression.md
[13]: docs/tasks/13-finish-the-ipad-label-checks.md
[14]: docs/tasks/14-close-the-runtime-upgrade-programme.md
[15]: docs/tasks/15-use-main-base-branch.md
[16]: docs/tasks/16-move-the-images-and-locks-to-python-3-13.md
[18]: docs/tasks/18-turn-uploaded-originals-upright.md
[19]: docs/tasks/19-remove-the-orientation-work-around.md
[*]: TASKS.md

<!-- hai:reserved-numbers:1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24 -->

---

[17]: docs/tasks/17-fix-the-intermittent-chromium-label-merge-failures.md

[20]: docs/tasks/20-security-scan-of-the-kasvimuseo-app-login-authorization-uploads-templa.md

[21]: docs/tasks/21-make-the-app-and-browser-suites-run-on-nixos-with-postgresql-tools-fro.md

[22]: docs/tasks/22-move-pillow-django-and-sqlparse-past-their-published-advisories.md

[23]: docs/tasks/23-check-the-message-origin-in-the-iframe-loader.md

[24]: docs/tasks/24-strip-location-data-from-uploaded-originals.md

## Rules

Here are the rules for TASKS.md usage:

### TASKS.md maintenance sessions

- In `## Completed / Accepted`, `- [ ] [N] summary` or `- [ ] [*] summary` means
  completed work awaiting user acceptance. `- [x] [N] summary` or `- [x] [*] summary`
  means the user has accepted it. Only user acceptance, or the steward's under its acceptance policy, changes `[ ]` to `[x]`;
  completion, tests and deployment do not.
- Move newly completed issues into `## Completed / Accepted` with `[ ]`.
- During the next maintenance run, remove only `[x]` issues from this section, plus
  their unused description files and reference-style links. Keep `[ ]` issues and any
  files or links still referenced by another issue.
- Each issue must retain either
    - a numbered reference-style link (e.g. `[1]`) to a description file, or
    - `[*]` to indicate no description file is needed for a simple task.
- `[~]` marks an issue that is actively in progress. When the issue is complete, move it
  to `## Completed / Accepted` with `[ ]`, pending user acceptance.
- Link references are listed between `## Completed / Accepted` and `## Rules`.
- Keep summaries concise. Move detailed requirements, rationale, examples and acceptance
  criteria into `docs/tasks/N-issue-description.md`; preserve simple tasks inline. Reuse
  an existing description for the same issue.
- For a new description, use the first unused number, checking both this file and
  description filenames in available Git history. Do not reuse numbers of accepted
  issues.
- Preserve Hai metadata comments during manual edits, including the reserved-number
  ledger that prevents identifier reuse after cleanup without Git history.
- The section records work status; the checkbox in `## Completed / Accepted` records
  user acceptance. Completed descriptions retain historical requirements, paths and
  validation results; they are not current implementation instructions. Date later
  corrections and distinguish regressions from earlier work.
- Any completed tasks which haven't yet been moved from `## In Progress` to
  `## Completed / Accepted` should be moved there.
- Any in progress tasks which haven't yet been moved from `## Ordered backlog` or
  `## Scheduled` to `## In Progress` should be moved there.
- Ensure there are no duplicate sections, and that they are in the correct order:
  `## Unverified proposals` -> `## Ordered backlog` -> `## Scheduled` ->
  `## In Progress` -> `## Completed / Accepted` -> `## Rules`.

### Modifying issues

- Ensure dependencies between issues are correctly updated.
- State dependencies using
    - indented `- Depends on: [N]` bullets in TASKS.md, and
    - YAML frontmatter in description files.
- Ensure backlog order respects dependencies.
- When you move an issue, preserve its identifier, text and line wrapping. Change only
  the status checkbox when completion or user acceptance requires it. This keeps moves
  identifiable in Git and reduces avoidable conflicts.

### Workflow for new issue completion

`## Ordered backlog` and `## Scheduled` are the pacer's launch queue.
An agent or person doing the work itself must create or move the issue straight
to `## In Progress` on `main`, commit that change, then create the worktree branch
from there. `## Scheduled` is only for issues the heartbeat hands to the pacer.

Git operations below apply only when this directory is a Git repository. Without Git,
use the working files, skip branch/commit/rebase/merge steps, and preserve the same
scheduling, implementation, validation, and acceptance transitions. Do not initialize a
repository just to satisfy these rules.

Below, `<filename>@<branch>` means operate on the file in the specified branch.

1. Choose issue and schedule work

- Pick the first issue in `TASKS.md@main` with no dependency on uncompleted work.
- Move it from `## Ordered backlog` to `## Scheduled` in `TASKS.md@main`, and commit
  when the Git workflow applies.

2. Work on the issue

- Move the issue to `## In Progress` in `TASKS.md@<worktree-branch>`, mark it `[~]`, and
  ensure no copy is left in the backlog or scheduled section.
- Create or update, review and refine `docs/tasks/N-issue-description.md` if the plan
  needs more than a concise bullet. Link a new description with a new `[N]`.
- Reword the summary if needed. Commit the description and tracker when applicable.
- Implement, test, review, and refine the work in the feature worktree when available.

3. Merge and deploy

- When Git applies, rebase the feature branch on `main`, resolve conflicts, and merge it.
- Keep the worktree and branch after merging. Remove them only when the user
  explicitly requests it.
- Move the issue to `## Completed / Accepted` with `[ ]`, pending user acceptance, and
  commit when applicable.
- Follow any release steps in `README.rst`.
