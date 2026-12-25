# Windward Media — operating contract

Operating contract for AI work in this repo; the global `~/AGENTS.md` still applies. Work here follows the CONVERGE cycle and delivery discipline in `FLEET.md` (windwardline/windwardline) — find → refute → verify yourself → fix → re-rank → test → update → report; enumerate the gates rather than counting them, stage explicit paths, validate before mutating, preserve standing claims, derive populations rather than curating them, and never let a harness failure read as the subject refusing. `FLEET.md` governs where it and this summary differ. The production division masthead — renamed from Windward Creative; first works in development. Live at media.windwardline.com. Zero-dependency static HTML.

## Commands

Any static server for preview. CI-equivalent: `npx --yes html-validate@9 index.html` · JSON-parse `vercel.json`.

## Gates

CI (`ci.yml`, on pushes and PRs to main) is html-validate on `index.html` plus the `vercel.json` parse. `schedule.html` and `script.js` are not checked. Push to main deploys production. A parallel `security.yml` (PRs, pushes, weekly cron; a daily cron runs only the production headers probe) gates Semgrep and secret scan; a post-deploy job asserts the production security headers. The required `Secret scan` job also runs the pinned `actions/verify-action-pins` step; a mutable third-party `uses:` reference or a full-SHA/immutable-tag comment mismatch fails that required check. An advisory Claude review runs on every eligible same-repo pull-request event via `claude-review.yml` when `github.event.pull_request.user.login` — the PR author, stable across reruns — is not `dependabot[bot]` and the base equals the repository's dynamic default branch; forks and events without the `CLAUDE_CODE_OAUTH_TOKEN` secret skip by design. Its `Review finished` job always reports and is a required check, so a merge waits for the review to end; read the review before arming auto-merge. The caller deliberately uses the fleet reusable at `@main`, so one merge updates every repo; reviews bill the owner's Claude subscription, not Console credits. `dependabot-auto-merge.yml` merges nothing itself: on a Dependabot PR it arms GitHub's native auto-merge so the `main-requires-green-ci` ruleset stays the only thing that decides, and it asserts that a gate exists first — a repo with `allow_auto_merge` off or no required check is a hold, because `gh pr merge --auto` would otherwise merge immediately. It holds for major bumps, a release that changed maintainers, pre-1.0 packages, the `no-automerge` label, empty or unverifiable metadata, and an unrecognised update type, withdrawing an already-armed merge when a rebase breaks compliance. Empty or unverifiable metadata and an unrecognised update type are distinct holds. `dependabot.yml` groups this repo's GitHub Actions updates into one PR; `fetch-metadata` reports the highest semver change across the whole grouped PR, so one held member holds the group and the arm-or-hold decision applies to that grouped PR. Majors that reach classification are labelled `deferred-major`. It mints a fleet GitHub App token from `FLEET_AUTOMERGE_APP_ID` and `FLEET_AUTOMERGE_PRIVATE_KEY` — Dependabot secrets, not Actions secrets, since a Dependabot run reads the latter as empty — and degrades to `GITHUB_TOKEN` when they are absent; a `GITHUB_TOKEN` merge fires no push workflows, so on that path `security.yml`'s push-triggered `Headers live` probe never runs after an auto-merge. Its job id carries no `name:` so the check renders exactly `dependabot-auto-merge`, and it must never become a required check — it is the lane that arms the gate, not one of the gates. The file is byte-identical in every fleet repo that takes it.

## Laws

- Koalendar slug `windward-media` is hardcoded in `schedule.html`; CSP `frame-src https://koalendar.com` in `vercel.json`; change both together or the iframe silently blanks.
- The Kilo flag ("I wish to communicate with you") is inline SVG in both HTML files with hardcoded fills (`#c9a25e` left, `#202e4d` right) — only the mount stroke is themed. A palette change touches the SVGs by hand.
- Four `:root` blocks (base, `@media` dark, `[data-theme="light"]`, `[data-theme="dark"]`) — an accent change needs all four. `--gold #c9a25e` is constant across themes; `--gold-ink #8a6b39` goes dark `#d9bd85`.
- `fonts/` carries its own license. EB Garamond ships under the SIL OFL 1.1, `fonts/OFL.txt` holds the upstream copyright line and the verbatim license text, and `LICENSE` excepts `fonts/` from the proprietary notice. Adding or replacing a family adds its copyright line to `fonts/OFL.txt` in the same change set.
- Never commit `.env.local` — `vercel link` drops an OIDC token there.
- `cleanUrls: true` maps `/schedule` → `schedule.html`. `.vercelignore` excludes `docs/`.

## Declared gates

The machine-readable gate set. `scripts/fleet-conformance.sh` requires this block
and the workspace done-gate hook runs every `gate:` line before a session may
finish, so what runs is what is written here rather than what a hook guessed from
`package.json`. Each key states its own boundary: `gate:` runs at session end and
must be local and quick; `release:` runs before a pull request and may be slow;
`cadence:` is scheduled or needs the live machine and is run by neither.

```fleet-gates
gate: npx --yes html-validate@9 index.html
gate: jq -se 'length == 1 and (.[0] | type) == "object"' vercel.json
```
