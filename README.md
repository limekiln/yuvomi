# yuvomi – patched build

This branch (`fork`) is not a copy of yuvomi. It holds only a build workflow and
a patch. Every day the workflow takes the newest
[ulsklyc/yuvomi](https://github.com/ulsklyc/yuvomi) 2.x release, applies the
files in `patches/`, runs the screensaver tests and pushes the result as

    ghcr.io/limekiln/yuvomi:<upstream version>

The image tags match upstream, so update tools that follow upstream's version
scheme (e.g. What's Up Docker with `^2\.\d+\.\d+$`) keep working. Only
`linux/amd64` is built.

## Patches

- `0001-screensaver-next-random-set.patch`: once the photo screensaver has
  shown every photo of its random set, it loads a new random set instead of
  cycling the same one. No tracking of shown photos across sets. See
  [discussion #2984](https://github.com/ulsklyc/yuvomi/discussions/2984).

## When a build fails

The last good image stays in place; GitHub mails the failed run. Usually an
upstream change touched the patched lines. Rebase the patch on the new tag,
run the screensaver tests, replace the file in `patches/` and start the
workflow by hand (Actions → Build patched image → Run workflow).

`built-versions.txt` lists every build. Its commits also keep the repository
active, so GitHub does not disable the daily schedule.
