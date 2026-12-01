# zed-eval-cli-dist

Prebuilt static `eval-cli` binaries (x86_64-unknown-linux-musl) built from
[zed-industries/zed](https://github.com/zed-industries/zed) `crates/eval_cli`,
for use with the Harbor adapter in
[this gist](https://gist.github.com/) — see the adapter docstring.

## Important: upstream bug patch

Zed v1.30.2's eval-cli cannot complete a run as shipped: the user-settings
template in `crates/eval_cli/src/main.rs` ends in `}}"` and the trailing quote
lands inside the generated JSON, so settings migration fails with
"trailing characters at line 14 column 18" on every run. The binaries here are
built with that stray quote removed (see `.github/workflows/build.yml`); the
rest of the source is the unmodified pinned tag. The same patch is needed on
`main` at time of writing.

## Contents

- `.github/workflows/build.yml` — reproducible Docker-based musl static build
- GitHub Releases — `eval-cli` (xz-compressed) + SHA256 per pinned zed tag

Zed is licensed GPL-3.0-or-later (with AGPL/Apache-licensed components); see
the upstream repository for license texts. eval-cli documentation:
https://github.com/zed-industries/zed/tree/main/crates/eval_cli
