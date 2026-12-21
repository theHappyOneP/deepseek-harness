# Cookbook: maintaining a downstream fork

English | [中文](maintaining-a-downstream-fork.zh.md)

## Summary

Use this procedure to keep a customized DeepSeek Harness fork current without mixing upstream source, local experiments, and released downstream changes. It assumes `origin` is the downstream fork and `upstream` is `https://github.com/deepseek-ai/deepseek-harness.git`.

DeepSeek Harness is a developer preview and upstream can introduce compatibility-breaking changes. Treat every upstream update as an integration change, not as a routine pull.

## 1. Keep branch responsibilities separate

Use these branches for separate responsibilities:

| Branch | Remote | Purpose |
| --- | --- | --- |
| `master` | `upstream/master` | A clean, fast-forward-only mirror of upstream source. Do not make downstream commits here. |
| `custom/main` | `origin/custom/main` | The current, tested downstream baseline. |
| `feature/*` | `origin/feature/*` | A focused downstream change. |
| `integration/upstream-YYYY-MM-DD` | `origin/integration/*` | One candidate that merges an upstream update into the downstream baseline. |

Keep reusable product behavior in an external plugin, a profile patch, or user configuration when the documented extension point supports it. Change the Harness source only when the required behavior cannot be supplied that way. This reduces conflicts and preserves the ability to update upstream.

Before changing branches, require a clean working tree:

```sh
git status --short
```

Stash, commit, or discard only work that you own before continuing. Do not carry unrelated local files into an upstream merge.

## 2. Verify the checkout before an update

Confirm that each remote and branch has the intended responsibility:

```sh
git remote -v
git branch -vv
git status --short --branch
```

`origin` must name the downstream fork. `upstream` must name the official DeepSeek repository. If either remote differs, stop and correct the repository configuration before fetching or pushing.

Check the update size before merging it:

```sh
git fetch upstream --prune --tags
git log --oneline custom/main..upstream/master
git diff --stat custom/main...upstream/master
```

Read release notes, upgrade guides, and changes under the packages that the downstream code touches. A large change to the Agent loop, Session format, profile boot, tool execution, permissions, or plugin APIs needs a deliberate integration branch and focused verification.

## 3. Synchronize the upstream mirror

Update `master` only with a fast-forward. A failure means the mirror has downstream commits or a history mismatch; do not use `reset --hard` or force-push to conceal it.

```sh
git switch master
git fetch upstream --prune --tags
git merge --ff-only upstream/master
git push origin master
```

If the fast-forward fails, preserve the state, inspect the divergence, and resolve the branch policy before proceeding:

```sh
git log --oneline --left-right master...upstream/master
```

The expected normal result is that `master` has no downstream-only commits.

## 4. Integrate upstream through a reviewable branch

Do not merge a nontrivial upstream update directly into `custom/main`. Create an integration branch from the last tested downstream baseline:

```sh
git switch custom/main
git switch -c integration/upstream-YYYY-MM-DD
git merge master
```

Resolve only conflicts that you understand. Inspect every conflict in a source file, configuration file, lockfile, or generated record before staging it. If the conflict reveals an unclear upstream behavior change, abort the merge and investigate rather than choosing a side mechanically:

```sh
git merge --abort
```

Keep an integration commit or pull request description with these facts:

- The upstream commit before and after the update.
- Every downstream file that required a conflict resolution.
- The behavior that was rechecked and the commands that passed.
- Deferred risks or compatibility questions.

Push the integration branch and review it before merging it into `custom/main`. Use the downstream repository for that review; the official repository does not currently accept external pull requests.

## 5. Verify the candidate at the right level

Install dependencies when the lockfile or package-manager metadata changed:

```sh
corepack pnpm install --frozen-lockfile
```

Run checks that cover the changed extension points. Use `pnpm run typecheck` as the baseline after a source-level integration. Run focused tests for changed packages, and use a documented plugin or profile smoke test when the downstream behavior is a plugin or configuration change.

For this cookbook or other documentation changes, run the documentation checks required by the repository:

```sh
pnpm run doc-sync
```

Do not claim that an upstream update is safe solely because it merges cleanly. A clean merge says nothing about plugin API compatibility, session persistence, permission policy, or built application behavior.

## 6. Promote a verified integration

After the candidate passes its selected checks and review, merge it into the downstream baseline and push it:

```sh
git switch custom/main
git merge --no-ff integration/upstream-YYYY-MM-DD
git push origin custom/main
```

Keep the integration branch until the downstream CI result is known. Delete it only after the promotion is accepted and no follow-up diagnosis needs its exact merge result.

## 7. Make downstream changes safely

Start a feature from the current downstream baseline:

```sh
git switch custom/main
git pull --ff-only
git switch -c feature/short-description
```

Keep one behavior change per feature branch. Record the extension point used and the upstream packages it depends on in the change description. Before merging, verify the smallest relevant checks and preserve a migration note whenever a downstream change affects persisted Session data, public plugin configuration, or user-visible behavior.

Do not edit vendored code, generated files, lockfiles, or upstream `master` to make a local experiment work unless the change is intentional and documented. Do not put API keys, proxy credentials, or machine-specific paths in committed configuration.

## 8. Recover without destroying evidence

When an update fails, keep the failing integration branch. Capture the upstream range, failing command, error output, and affected downstream feature before trying another approach. Use `git merge --abort` or `git rebase --abort` to return to the pre-integration state.

Do not use `git reset --hard`, `git clean -fd`, a raw force-push, or an unreviewed conflict resolution as a recovery shortcut. If a branch rewrite is necessary for a branch that only you own, use `git push --force-with-lease` and first verify the remote branch has not moved.

## Further exploration

- [Architecture](../architecture.md) — the plugin, profile, bundle, Session, tool, and Agent extension model.
- [Development guide](../development.md) — setup, source-build commands, and local validation rules.
- [First plugin tutorial](../cordis-tutorial/01-first-plugin.md) — the preferred route for behavior that can remain outside the Harness core.
- [Contributing](../../CONTRIBUTING.md) — the official repository's current contribution policy.
