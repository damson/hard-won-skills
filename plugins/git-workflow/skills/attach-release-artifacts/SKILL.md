---
name: attach-release-artifacts
description: >
  Use when a release page should carry the build it describes: the binary people
  install, and the symbol map its crash reports need. Fires on "attach the
  artifacts", "upload the build to the release", "add the APK to the tag", "the
  release has no assets", and immediately before removing or reusing the worktree
  a release was built in, which is usually the only place its symbol map exists.
  Do NOT fire for an artifact a workflow already publishes on every tag, for
  source archives the forge generates itself, or to decide whether to cut the
  release, which is close-the-release-cycle.
---

# Attach release artifacts

A release page that describes a build nobody can download is half a record, and
the half that goes missing first is not the binary. It is the symbol map: the
file that turns an obfuscated crash report back into method names. Nothing
uploads it by default, most release pipelines actively exclude it, and it exists
in exactly one directory that a routine cleanup deletes.

The failure this prevents is not a missing file. It is a *present* one: a symbol
map rebuilt months later, attached to the release, indistinguishable from the
original, and wrong. Every stack trace it decodes is plausible.

## Procedure

1. **Establish where the artifacts are before you need them.** A release build
   writes them under the build directory of whatever tree produced it, and that
   tree is often a throwaway worktree. Read what is there, and read what each
   file claims to be rather than trusting the path:

   ```bash
   # the binary's own metadata, not the directory it sits in
   aapt2 dump badging "<artifact>" | head -1        # Android
   unzip -p "<artifact>" META-INF/MANIFEST.MF       # a JVM jar
   ```

   A build left on a feature or integration branch reports the **previous**
   version wherever the version bump lives only on the release branch. So a
   found artifact is evidence of nothing until its version string matches the
   release. Checking four of them on one machine: every one reported the prior
   version, because the bump had never been merged back.

2. **Copy them out before anything is removed.** This is the step whose omission
   is unrecoverable, and it costs one command:

   ```bash
   mkdir -p "<somewhere durable>" &&
     cp "<build dir>/<binary>" "<build dir>/<symbol map>" "<somewhere durable>/" &&
     cmp "<build dir>/<binary>" "<somewhere durable>/<binary>" &&
     cmp "<build dir>/<symbol map>" "<somewhere durable>/<symbol map>" &&
     echo "both copied" || echo "STOP: a copy is missing or differs; remove nothing yet"
   ```

   Do it before the worktree is removed, before the branch is deleted, and
   before a second build overwrites the directory. A minifier's output is not
   reproducible in practice: the same commit rebuilt on a different toolchain,
   or the same toolchain on a different day, produces a different map. Once the
   directory is gone the map for that exact binary does not exist anywhere.

3. **Decide what each file actually is, and say so in its name.** Two cases,
   and they get different filenames:

   - **Kept from the build that shipped.** Name it plainly.
   - **Rebuilt from the tag afterwards.** Name it so nobody can mistake it:
     `<name>-rebuilt-from-tag.<ext>`. A rebuilt binary is usually fine, since it
     is the same source and the same signing key. A rebuilt symbol map is the
     dangerous one, because it cannot be shown to correspond to the binary
     already in users' hands.

   Where the original is gone, check whether the distribution channel kept the
   map. If it did, name where on the page. If it did not, say on the page that
   no authoritative map exists, and attach no rebuild as the map.

4. **Upload, then prove the round trip by hash.** A byte count and an
   `uploaded` state both survive a truncated or swapped upload. List what the
   release already holds first, and stop before uploading if either name is
   there. Leave the map out of the upload where the STOP below on a security
   control applies. Run the block as one script, since it defines `tmp` and a
   helper the last line uses:

   ```bash
   gh release view "<tag>" --json assets --jq '.assets[].name'
   gh release upload "<tag>" "<binary>" "<symbol map>"           # no --clobber: an existing name fails
   tmp=$(mktemp -d)
   gh release download "<tag>" -D "$tmp"
   # compare, do not eyeball
   sha256() { if command -v sha256sum >/dev/null; then sha256sum "$@"; else shasum -a 256 "$@"; fi; }
   sha256 "$tmp/<file>" "<local>/<file>" | awk '{print $(1)}' | uniq -c
   ```

   Repeat the last line for each uploaded file. A count of `2` on one line is
   the pass. Two lines is a mismatch, whatever the sizes said.

5. **Amend the notes by reading them first, never by writing over them.**
   `--notes-file` replaces the whole body, so a note about the attachments
   written from memory silently deletes everything else on the page:

   ```bash
   body=$(mktemp)                    # never a fixed name: the redirect truncates it first
   gh release view "<tag>" --json body --jq .body > "$body"
   lines=$(wc -l < "$body")          # capture BEFORE appending, or the check is circular
   cat >> "$body" <<'EOF'
   ... the attachments section ...
   EOF
   gh release edit "<tag>" --notes-file "$body"

   # prove both halves: the original text survived, and the assets did
   gh release view "<tag>" --json body --jq .body | head -n "$lines" | diff - <(head -n "$lines" "$body")
   gh release view "<tag>" --json assets --jq '.assets[].name'
   ```

   The assets check is the one people skip. Editing notes does not drop them,
   but a `--notes-file` habit carried over from a tool that *does* drop
   attachments is worth one command to retire.

   The section itself carries what a reader cannot recover: the hash of each
   file, what the binary reports about itself, the signing identity **by
   fingerprint rather than by the certificate's subject name**, and, for a
   rebuild, that it is one.

6. **Say whether this page is the only copy.** Where the map was attached and
   the pipeline excludes the symbol-map upload, the release asset now *is* the
   archive, and a reader who
   deletes it has no second source. One sentence in the notes, and the same
   sentence to whoever owns the release, because they are the one who might tidy
   it away.

## Sharp edges

- **A symbol map defeats the obfuscation it describes.** On a private repository
  the asset inherits that privacy, but the repository's visibility can change
  later and the asset goes with it. Where the obfuscation is a security control
  rather than a size optimisation, the map belongs in the distribution channel's
  own store, not on a page whose audience can widen.
- **A signed binary carries its signer's identity in the clear.** Report it as a
  certificate fingerprint; reproducing the subject's name into a page, a log or a
  chat transcript spreads personal data the fingerprint identifies just as well.
- **Size in decimal and binary megabytes differ by 5%.** Pick one and say which,
  or two honest reports of the same file read as two files.

## When to STOP

- **A rebuilt symbol map would be presented as the shipped one.** Label it, or
  do not attach it. An unlabelled reproduction is worse than an absent file,
  because the absent file sends the reader to the authoritative source.
- **The artifact's own version string does not match the release.** It is a
  build of something else; attaching it labels the wrong code with this tag.
- **An asset of the same name is already on the release.** Replacing it may
  overwrite the one authoritative copy. Find out what it is first; never reach
  for `--clobber` to make the upload go through.
- **The obfuscation the symbol map undoes is a security control**, or the
  repository could later become readable by people the map should not reach.
  Keep the map in the distribution channel's own store and attach the binary
  alone.
- **A copy out of the build tree failed or differs from its source.** Remove
  nothing until both durable copies compare equal.
- **The artifacts cannot be located and the tree that built them is gone.** Say
  the artifacts are unavailable, and name where the authoritative copy lives,
  or say that none was kept.
  Rebuilding and attaching silently is the failure above.
- **The binary embeds a credential**, a signing key or an internal endpoint.
  That is a publication decision, not an upload, and it belongs to whoever owns
  the release.
- **A workflow already attaches these assets on tag.** A manual upload then
  races it, and `--clobber` resolves the race in favour of whichever finished
  last. Fix the workflow instead.
- **The release does not exist yet.** Cut and tag it first;
  `close-the-release-cycle` owns that, and an asset on a draft or a mistyped tag
  is invisible without being absent.
