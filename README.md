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
3. Builds with `cc -o nob nob.c && ./nob -test`. If the build or tests fail, no release is created.
4. Tags the upstream commit with the next number (`v1`, `v2`, …).
5. Publishes a release containing `tatr-vN-macos-arm64.tar.gz` and its `.sha256` checksum.

## Installing

1. Download the latest release and unpack it:
   `tar -xzf tatr-vN-macos-arm64.tar.gz`
2. Remove the macOS quarantine flag, because the binary isn't signed:
   `xattr -d com.apple.quarantine tatr-vN-macos-arm64/tatr`
3. Install it:
   `sudo cp tatr-vN-macos-arm64/tatr /usr/local/bin/`

## License

tatr is GPL-2.0-or-later. Each release tag points at the exact upstream source it was built from.
