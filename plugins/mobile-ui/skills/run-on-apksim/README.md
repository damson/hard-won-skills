# run-on-apksim

Runs a debug build on the Android CLI's apksim simulator, across device profiles and
without an emulator, and reports what each profile showed. Its first move is to refuse the
question it cannot answer: a launch that survives on apksim is not a release check, because
the simulator ships no Play Services and fakes most system services.

It came from an app that drew its first frame on apksim in under five seconds, then died a
second later on a Google SDK's own background thread. Consent had let the ads SDK
initialise, and the saved answer made every later launch crash the same way. A debug-only
seam keyed on `Build.DEVICE` fixed it. Keying it on the model would have missed the tablet
profile, which reports a different one.

Read [SKILL.md](SKILL.md) for the procedure. This file is what it looks like in use
and how to reach it.

## Using it

Ask for the outcome:

- "run the debug build on a phone, a foldable and a tablet"
- "does it still launch"
- "show me the tablet layout without starting the emulator"

It stays out of release questions, performance, and anything needing Google services, and
says where to take them instead.

## Example

Three profiles side by side, exit code first, captures after:

```console
$ for p in phone foldable tablet; do
>   ( ANDROID_CLI_APKSIM=1 android apksim -- app-debug.apk --headless --timeout 30 \
>       --instance myapp-$p --profile $p > $p.log 2>&1; echo "$p exit=$?" ) &
> done; wait
tablet exit=124
foldable exit=124
phone exit=124
```

`124` is alive at the timeout. Before the seam, the same run on an instance holding a
saved consent answer exited `1` in two runs of three, with `signal 11` on the `AdWorker`
thread in `last_crash.txt`.

The launch queue and the React Native crash are measured in a
[public set of run logs](https://gist.github.com/damson/5a127c8558c99f670e2bd69be8dbd0eb),
and the script that launches a batch and samples its memory.
