# git-workflow

Branch, worktree and pull-request hygiene, for the moments where git and GitHub
quietly do something other than what everyone at the keyboard believed.

```bash
claude plugin install git-workflow@hard-won-skills --yes
```

The family resemblance: each of these failures *looks* fine from the outside.
A squash-merged branch reads as unmerged forever, so cleanup silently skips it.
A child PR keeps running checks against a branch nobody will push to again. A
screenshot renders for you (authenticated) and breaks for every reviewer. A
scheduled workflow merged to the wrong branch is simply never registered, and
nothing errors. A review bot that has spent its quota reports the same green as
one that read every line. These skills exist because someone watched each of
those happen.

## The skills

| Skill | What it does |
|---|---|
| [`branch-hygiene`](skills/branch-hygiene/README.md) | After a merge: retarget children first, rebase the open PRs, prune branches and worktrees by PR state, close the issues the keywords could not |
| [`pr-comment-loop`](skills/pr-comment-loop/README.md) | Verify review findings against the source, then answer them: one sticky comment, one row per finding, unambiguous verdicts |
| [`rewrite-pr-history`](skills/rewrite-pr-history/README.md) | Deliberate history surgery on an open PR (drop, reorder, split, reword), with the plan shown before anything moves |
| [`worktree-bootstrap`](skills/worktree-bootstrap/README.md) | Make a fresh worktree actually run: carry the gitignored config over from a donor, rebuild the per-tree dependencies |
| [`capture-pr-screenshots`](skills/capture-pr-screenshots/README.md) | From "the diff touched a UI page" to a SHA-pinned image in the PR body, without capturing the login form by mistake |
| [`github-pr-screenshot-embed`](skills/github-pr-screenshot-embed/README.md) | The one host rule that keeps an embedded image rendering for reviewers on a private repo |
| [`audit-diagram-claims`](skills/audit-diagram-claims/README.md) | Treat every diagram node as a set of claims and check each against reality before ticking "architecture updated" |
| [`coverage-pr-comment`](skills/coverage-pr-comment/README.md) | Coverage as one sticky comment with a delta and a threshold band, instead of a bare percentage nobody acts on |
| [`unblock-a-pull-request-with-no-checks`](skills/unblock-a-pull-request-with-no-checks/README.md) | Tell a pull request whose checks failed from one whose checks never existed, and unblock the second without burying the two problems that look identical |
| [`await-pr-checks`](skills/await-pr-checks/README.md) | Wait out a PR's CI at a pinned SHA and report a per-check verdict: an empty conclusion is pending, never passing |
| [`parallel-pr-fanout`](skills/parallel-pr-fanout/README.md) | Land a batch of independent fixes as file-disjoint PRs built by parallel agents, with briefs and scope fences that hold |
| [`bump-vendored-pin`](skills/bump-vendored-pin/README.md) | Move a pinned vendored dependency only with the evidence that earned the new commit |
| [`wire-scheduled-workflow`](skills/wire-scheduled-workflow/README.md) | Check a cron workflow is actually registered: GitHub only arms schedules from the default branch |
| [`close-the-release-cycle`](skills/close-the-release-cycle/README.md) | Run a release to completion: promote, tag, move the floating tag, back-merge, and prove each one happened |
| [`merge-on-go-ahead`](skills/merge-on-go-ahead/README.md) | Merge only what the user authorised, at the head they authorised, in the method the repo prefers, ordering a set that shares a file and lapsing the go-ahead of its other pull requests once one lands, waiting out the recomputation between dependent merges |
| [`attach-release-artifacts`](skills/attach-release-artifacts/README.md) | Put the built binary and its symbol map on the release page and prove each is what it claims, before the worktree holding the only copy is removed |
| [`watch-what-the-merge-triggered`](skills/watch-what-the-merge-triggered/README.md) | Watch the `on: push` run a merge starts, pinned to the merge commit: the first and only exercise of merge-time credentials |
| [`rescue-a-shared-checkout`](skills/rescue-a-shared-checkout/README.md) | Sort the uncommitted changes in a tree with more than one writer into already-safe, at-risk and still-being-written, then land the middle group minus whatever the branch already says elsewhere |
| [`stand-in-for-a-blocked-review`](skills/stand-in-for-a-blocked-review/README.md) | Tell a review that found nothing from one that never ran, and commission an independent one in its place, whether a green mark is covering for a spent quota or a red one failed before reaching the model |
| [`build-every-open-branch-at-once`](skills/build-every-open-branch-at-once/README.md) | Combine every open pull request into one throwaway build so a feature split into slices can be tried before the first slice merges, resolving the conflicts between parallel branches as unions rather than by picking a side |

Each skill's README carries its triggers and a worked example; the `SKILL.md`
beside it is the procedure the agent follows.

## If one of these misfires

Every skill here was extracted from a real session, which means it is proven
where it was written and nowhere else. Yours is a different project, so the first
report of a command that errors, a flag that has vanished or an assumption that
no longer holds will probably be yours.

- [Report a stale skill](https://github.com/damson/hard-won-skills/issues/new?template=stale-skill.yml)
- [Propose a new one](https://github.com/damson/hard-won-skills/issues/new?template=skill-proposal.yml), for
  something that went wrong and would go wrong again
- [CONTRIBUTING](https://github.com/damson/hard-won-skills/blob/main/CONTRIBUTING.md) has the bar for both
