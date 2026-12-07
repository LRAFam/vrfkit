# UpForge fork of vrfkit

This is UpForge's fork of [yakisoba0728/vrfkit](https://github.com/yakisoba0728/vrfkit)
(Apache-2.0; see LICENSE and NOTICE.md). Everything else in this repository is
upstream's work.

## Why the fork exists

UpForge's AI service parses VALORANT replays with vrfkit. Every VALORANT patch
changes the replay payload transform, and a replay from a patch vrfkit does not
know fails with `unsupported replay branch`. Upstream merges new patches when it
can; this fork lets UpForge ship a new patch the day it is verified, without
waiting.

- Branch `upforge/13.11`: upstream `main` (868dcda) plus upstream PR #90
  (13.11 support by uesugi6111, ported from the MIT ValorantReplayParser).
- The AI service Dockerfile pins an exact commit of this fork (`VRFKIT_REF`).
- Keep the diff from upstream small. Prefer taking an upstream PR's commits over
  writing our own, so a later sync is a no-op.

## Adding a new patch (e.g. 13.12)

Follow upstream's CONTRIBUTING.md and docs/BUILD_VERIFICATION.md; in short:

1. **Transform row.** Add one row to the registry in
   `crates/vrf-transform/src/lib.rs`, next to the previous build:
   `V1312 V13_12 "13.12" <seed> <bits>: <steps>;`
   Values come from an upstream PR, an upstream issue, or ValorantReplayParser
   (MIT; credit it in NOTICE.md). Add its test vectors under
   `crates/vrf-transform/tests/data/` and wire them into `tests/golden.rs`.
2. **Layouts.** Decide which array layouts and measured routes the build reuses
   (`crates/vrfkit/src/sink/mod.rs`, `sink/measured_routes.rs`, `sink/rpc.rs`).
   Reuse the previous build's layouts only after measuring; leave routes empty
   (`&[]`) if not measured.
3. **Validate.** Build with the pinned toolchain and check real replays from the
   new patch, plus a regression check on older ones:
   ```
   cargo +1.86.0 build --release -p vrfkit --locked
   target/release/vrfkit validate <new-patch.vrf>          # must exit 0
   target/release/vrfkit export <new-patch.vrf> --out <dir> --checkpoints
   python tools/verify_build_corpus.py --exe target/release/vrfkit --corpus <dir-of-new-replays> --work-dir <tmp> --output report.json
   ```
   Export an older replay with the old pin and the new build: every Parquet
   table must be byte-identical (only `elapsed_ms` in manifest.json may differ).
   Then run the pre-PR sweep in CONTRIBUTING.md.
4. **Ship.** Push the branch, set `VRFKIT_REF` in the AI service Dockerfile to the
   new commit SHA, redeploy the AI service, then re-queue failed replays on the
   API: `php artisan valorant-replays:reparse --game-version 13.12`.

The AI service reports a replay from an unknown patch as error
`unsupported_patch` (with the branch), so `valorant-replays:health` shows a new
patch on its own line.

## Syncing upstream

```
git remote add upstream https://github.com/yakisoba0728/vrfkit.git   # once
git fetch upstream
git checkout -b upforge/<next> upstream/main
git cherry-pick <our commits not yet upstream>   # skip any upstream has merged
```

Re-run the regression check above, push, and move the Dockerfile pin. Never
force-push a branch the Dockerfile pins: a pinned SHA must stay fetchable.
