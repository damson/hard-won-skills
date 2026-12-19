# attach-release-artifacts

Puts the built artifacts on the release page that describes them, and proves
each one is what it claims. The failure it prevents is not a missing file: it is
a symbol map rebuilt long afterwards, attached as though it were the original,
decoding every crash report into plausible and wrong method names.

Read [SKILL.md](SKILL.md) for the procedure. This file is what it does and how
to reach it.

## Using it

Say any of these; the skill fires on the intent, not on a command:

- "attach the artifacts"
- "upload the build to the release"
- "add the binary to the tag"
- "the release has no assets"

It also fires **before a release worktree is removed or rebuilt over**, which is
the moment the symbol map stops existing. It stays quiet where a workflow
already publishes assets on tag, since a manual upload there is a race rather
than a gap.

## The three failures it exists for

**The symbol map deleted by a tidy-up.** Nothing uploads it by default and most
release pipelines exclude the upload step deliberately, so it lives only in the
build directory of the tree that produced it. Removing that worktree is an
ordinary cleanup and it destroys the file. The skill copies the artifacts out
before anything is removed, because that is the one step with no recovery.

**A rebuild passed off as the shipped build.** A minifier's output is not
reproducible in practice, so the same commit rebuilt later yields a different
map that cannot be shown to match the binary already installed. The skill names
a reproduction in its filename and on the page, and points readers at the
distribution channel's own copy as the authoritative one.

**An upload verified by its size.** A byte count and an uploaded state both
survive a truncated or swapped file. The skill downloads each asset back and
compares hashes, which is the only check that distinguishes the file you meant
from a file of the same length.

A fourth, smaller one: amending release notes replaces the whole body, so a note
about the attachments written from memory deletes everything else on the page.
The skill reads the body first and appends to it.

## Example

```
> upload the build to the release

The worktree that built this is still here, so these are the shipped files
rather than a rebuild. Copied both out before touching it.
Uploaded 2 assets. Downloaded them back: sha256 matches on both.
The binary reports version 1.1.0 and is signed by certificate ab12cd34...
Appended an Attachments section; the original 20 lines diff clean and both
assets survived the edit.

One thing for you: nothing in this pipeline uploads the symbol map anywhere,
so this release asset is now the only copy of it.
```

## What it will not do

It will not attach a rebuilt symbol map without labelling it, will not attach a
map at all where the obfuscation it undoes is a security control, will not
overwrite an asset already on the release, will not report an upload verified
when only the sizes matched, and will not decide whether a
binary carrying a credential or an internal endpoint should be published, which
belongs to whoever owns the release.

It also reports a signing identity by certificate fingerprint rather than by the
subject's name, since the fingerprint identifies it just as well without
spreading personal data into a page, a log or a chat transcript.

## Related

- `close-the-release-cycle` (this plugin): cuts and tags the release these assets
  attach to. Run it first; an asset on a draft or a mistyped tag is invisible
  without being absent.
- `prove-the-change-shipped` (if installed): the same question asked of the code
  rather than of the file, and the same refusal to accept a signal that has not
  been read.
- `pre-publication-sweep` (data-safety plugin, if installed): what to check
  inside an artifact before it reaches a page whose audience can widen.
