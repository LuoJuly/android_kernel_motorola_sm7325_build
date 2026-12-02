# android_kernel_motorola_sm7325_build

GitHub Actions for building xpeng LineageOS 24.0 kernel with [ReSukiSU](https://github.com/ReSukiSU/ReSukiSU), then packing:

1. Official LineageOS `boot.img` with replaced kernel
2. [AnyKernel3](https://github.com/osm0sis/AnyKernel3) zip (latest upstream) for flashing on any ROM

Before building, the kernel branch is merged with the latest LineageOS upstream commits.

## Source

- Kernel: https://github.com/LuoJuly/android_kernel_motorola_sm7325 (`lineage-24.0-ReSukiSU`)
- Upstream: https://github.com/LineageOS/android_kernel_motorola_sm7325 (`lineage-24.0`, merged at build time)
- Device: xpeng (moto g200 5G)
- AnyKernel3: https://github.com/osm0sis/AnyKernel3 (`master`, fetched at build time)

## Upstream sync

Every run fetches the newest LineageOS upstream branch and merges it into the checked-out
kernel branch before the ReSukiSU submodule is updated and the kernel is compiled.
By default the upstream branch is derived from the local branch by stripping the
`-ReSukiSU` / `-SUSFS` suffix (`lineage-24.0-ReSukiSU` -> `lineage-24.0`).

| Variable | Default | Meaning |
|----------|---------|---------|
| `UPDATE_UPSTREAM` | `true` | Merge upstream before building |
| `UPSTREAM_REPO` | `https://github.com/LineageOS/android_kernel_motorola_sm7325.git` | Upstream repository |
| `UPSTREAM_BRANCH` | derived from current branch | Upstream branch to fetch and merge |
| `UPSTREAM_CONFLICT_POLICY` | `ours` | `ours` keeps custom kernel changes on conflict, `theirs` prefers upstream, `stop` fails the build |

The merge result (upstream branch, commit, number of new commits) is written to
`RELEASE_NOTES.md` and exposed as `UPSTREAM_SHA` / `UPSTREAM_NEW_COMMITS` for later steps.

## Schedule

Runs on the 20th of each month at 00:00 UTC (08:00 Beijing time), and can be triggered manually from the Actions tab. When triggering manually, uncheck `update_upstream` to build the branch as-is.

## Release assets

- `boot-xpeng-ReSukiSU-<version>-LOS-<date>.img` — fastboot flashable boot image
- `AnyKernel3-xpeng-ReSukiSU-<version>-LOS-<date>.zip` — recovery / kernel-flasher zip
- `Image` — raw kernel image
