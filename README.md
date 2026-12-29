# tatr — macOS arm64 release builds

This is a fork of [tsoding/tatr](https://github.com/tsoding/tatr). It publishes
prebuilt macOS arm64 binaries of upstream on the
[Releases](https://github.com/karukenert/tatr/releases) page.

## Branches

- **`ci`** (default branch): holds only the release workflow. It must stay the
  default branch, because GitHub only runs scheduled workflows from the default branch.
- **`main`**: an unmodified copy of upstream `main`. It has no changes of its own,
  so syncing with upstream never conflicts.

## How releases work

[`.github/workflows/release.yml`](.github/workflows/release.yml) runs twice a week, on Monday and Thursday at
03:00 UTC. You can also start it from the Actions tab: choose the `ci` branch.

1. Checks out the latest `tsoding/tatr` `main`.
2. If a `vN` tag already points at that commit, stops without doing anything.
3. On a Linux runner, builds and tests natively with `cc -o nob nob.c && ./nob -test`,
   then cross-compiles the macOS arm64 binary by running `./nob` with `cc` pointing at
   `zig cc -target aarch64-macos`. If the build or tests fail, no release is created.
4. Tags the upstream commit with the next number (`v1`, `v2`, …).
5. Publishes a release containing `tatr-vN-macos-arm64.tar.gz` and its `.sha256` checksum.

## Installing

Each release's notes end with an **Install** section: a command that downloads that
release, checks it against its `.sha256` file and installs it to `/usr/local/bin`.
Copy it into a terminal.

## License

tatr is GPL-2.0-or-later. Each release tag points at the exact upstream source it was built from.
