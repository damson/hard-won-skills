# mobile-ui

Android / Compose screenshots, Figma components and on-device checks, against
the UI test that reports success while testing nothing.

```bash
claude plugin install mobile-ui@hard-won-skills --yes
```

Screenshot tooling has a signature failure: the run that compares no pixels
and exits 0. Run the plain unit-test task instead of the verify task and every
capture call becomes a no-op: tests pass, zero images compared, and a
refactor that changed every pixel ships clean. The same shape recurs when
recording baselines (a record run that wrote nothing still exits 0), when
rebuilding a Figma design the design system already had, and when a device
capture shows the previous screen instead of the result. These skills demand
the evidence: files written, comparisons counted, frames confirmed.

All four defer to a project-shipped skill when one exists: a repo that knows
its own build wiring wins.

## The skills

| Skill | What it does |
|---|---|
| [`android-screenshot-baseline-record`](skills/android-screenshot-baseline-record/README.md) | Record golden images and prove files were written: `git status` on the baseline directory, not the build's exit code |
| [`android-screenshot-baseline-verify`](skills/android-screenshot-baseline-verify/README.md) | Run the *verify* task, then confirm comparisons actually happened before reporting a pass |
| [`figma-to-compose-component`](skills/figma-to-compose-component/README.md) | Build a Compose component from a Figma node (after checking the design system doesn't already have it), bound to theme tokens, covered by a screenshot test |
| [`android-verify-on-device`](skills/android-verify-on-device/README.md) | When no test can hold the claim: drive a real device without trusting a stale frame, a missed tap, or a capture of the wrong screen |
| [`ship-a-fix-round`](skills/ship-a-fix-round/README.md) | When a device-testing report comes back as a list: root-cause every finding, defeat each new test before trusting it, run the repo's own gate, and hand over a build that answers all of them |
| [`verify-a-release-build`](skills/verify-a-release-build/README.md) | Start the release APK before the change that altered it merges: a build task packages one and never launches it, so an R8 regression passes every check a project has |
| [`hand-over-a-test-build`](skills/hand-over-a-test-build/README.md) | Integrate the open branches somewhere disposable, run the suite on the combination, prove each change is in the artifact by reading the compiled classes, and say what is not in it |
| [`run-on-apksim`](skills/run-on-apksim/README.md) | Run a debug build on several device profiles at once without an emulator, read the exit code as the launch verdict, and refuse to call it a release check |
| [`render-android-ui-candidates`](skills/render-android-ui-candidates/README.md) | When a look has been argued about twice: render each candidate through the project's own harness, then measure the ink in dp against the controls beside it |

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
