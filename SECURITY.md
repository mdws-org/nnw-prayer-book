# Security

## Report a vulnerability

Report a vulnerability privately through GitHub: open the repository's Security tab and click "Report a vulnerability". The report is visible only to the maintainers. Do not open a public issue for a vulnerability.

The theme bundle (`Prayer Book.nnwtheme` and its sources in `src/`), `build.sh`, `tools/` and the workflows in `.github/workflows/` are in scope. The theme's HTML template runs inside NetNewsWire's article view; a template or stylesheet change that lets feed content escape that view is the most useful kind of report.

## Checks that run

- **Theme checks** (`.github/workflows/check.yml`, every push and pull request): the nnw-theme release gate from `dave-atx/nnw-theme`, called at a pinned commit.
- **Scorecard** (`.github/workflows/scorecard.yml`, weekly and on push to main): the OpenSSF Scorecard checks, with results on the Security tab.
- **CodeQL** code scanning, turned on in the repository settings.
- **Dependabot** (`.github/dependabot.yml`): weekly update pull requests for the pinned actions and the nnw-theme reusable workflows, 7 days after each release.

The four workflows that call `dave-atx/nnw-theme` pin the reusable workflow and its `tool-ref` input to the same full commit SHA, so a moved `v2` tag cannot change the code that runs with this repository's tokens.

## Known, accepted risks

- The nnw-theme reusable workflows install the `nnw-theme` npm package by the range `2` (their `nnw-theme-version` input's default) and resolve it to one exact version at the start of each job. A new 2.x release from the package's publisher therefore runs in the check, release and screenshot jobs without a change here. The same publisher controls the pinned workflows, so pinning the npm version as well would add upkeep without removing that trust.
