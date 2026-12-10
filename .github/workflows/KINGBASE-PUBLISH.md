# Prisma 5 Kingbase engine publication

Pushing Rust code, Cargo configuration, or the Kingbase build/publish scripts to
`kingbase` starts `Build and publish Prisma 5 Kingbase Engines`. It can also be
started manually with an engine commit or branch. Documentation-only changes do
not start a build.

The workflow builds Linux x64 (`debian-openssl-3.0.x`) and Windows x64 from the same
commit. Both builds must succeed. Each platform produces a schema engine, query
engine executable, and Node-API query engine library, including both KES modes.
The workflow checks all three embedded revisions and generates gzip archives
plus compressed and uncompressed SHA256 checksums.

Linux release builds keep normal compiler warnings. The Rust setup action must
not inject its default `-D warnings`: existing Prisma 5 warnings on the pinned
toolchain otherwise fail compilation. Windows retains its static CRT flags.

Configure the Actions secret `ENGINES_BINARIES_TOKEN` in
`lifeng5210/prisma-engines-v5`. It must grant Contents read/write access to
`lifeng5210/prisma-engines-binaries`. The source checkout only needs read access.
The publishing job commits verified files to the mirror's `main` branch under:

```text
all_commits/<engine-commit>/debian-openssl-3.0.x/
all_commits/<engine-commit>/windows/
```

After the mirror's Pages deployment, the download root is
`https://lifeng5210.github.io/prisma-engines-binaries/all_commits/<engine-commit>/`.
The `all_commits` directory matches the upstream downloader and Prisma 7. The
local `master` cache directory does not determine the download URL. Existing files
for a published commit cannot be replaced with different bytes. Concurrent v7
mirror updates are rebased and retried without force-pushing.

This workflow does not publish npm packages, build the schema Wasm package, or
change `prisma-v5/packages/engines-version`. Update the npm package's engine
revision only after verifying the new engine downloads. A successful native
build does not replace KES database regression tests.

For revisions previously published under `master`, run the corrected workflow
manually on `kingbase` with `enginesRef` set to the pinned engine commit. For the
current `prisma-v5` pin, use `5e7974bbe8e9bac013093142a54a207bd7a43258`.
This publishes that revision under `all_commits` without changing the Client's
engine version. Rerunning an older workflow run still uses its old publishing
scripts; start a new manual run after pushing the corrected workflow instead.

Run `python3 .github/workflows/utils/testKingbaseArtifacts.py` to verify archive
validation, immutable revisions, repeat publication, and concurrent v7 updates
using disposable local Git repositories. These checks do not publish online.
