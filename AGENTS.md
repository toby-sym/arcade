# Arcade development workflow

## Branches, commits and checks

- Use `main` for development integration and `release` for production. Never make development commits directly on either branch.
- Start each separate change from the latest `origin/main` on a focused `story/`, `capability/`, `defect/`, or, when it fits, `feature/` branch. Publish the topic branch when created. Never name a branch `codex` or use a `codex/` prefix.
- Make small, logical commits with fully written, descriptive English messages. Do not use Conventional Commit prefixes such as `feat:` or `fix:`. Preserve existing user changes and keep unrelated work separate.
- Run `npm run check` and the relevant production container build and smoke checks before merging. Verify the topic branch's CI. Use direct Git merges into `main`, not pull requests. Do not bypass branch protection or required checks; report a blocker instead.

## Releases and Coolify

- Treat a push to `main`, including a push after merging a topic branch, as a potential production release. Normal direct merges can proceed after checks; the automatic release is expected. Do not manually dispatch an additional release or push directly to `release` unless Toby requests it.
- After a successful `main` push, the **Arcade checks and release** Actions workflow checks the app and container, then runs `scripts/promote-release.sh`. The script merges `main` into the existing `release` branch, writes `release-version.txt`, and pushes the versioned branch and tag atomically. The workflow then publishes the GitHub Release. Keep production-specific branch differences intact; never force-update or replace `release` with `main`.
- A patch bump is the default. For a requested larger bump on an automatic promotion, use the supported `Release-Bump: minor` or `Release-Bump: major` trailer on the commit that lands at the tip of `main`. Manual dispatch from `main` can also select the bump. Use the existing workflow; do not hand-bump versions on topic branches.
- Coolify deploys from the `release` push webhook, not from topic branches or `main` directly. Verify the Actions result and release tag, then verify the live deployment separately if access is available. Do not present a GitHub release as proof that Coolify finished.
