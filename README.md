# yuvomi – patched build

This branch (`fork`) is not a copy of yuvomi. It holds only a build workflow and
patches. Every day the workflow takes the newest
[ulsklyc/yuvomi](https://github.com/ulsklyc/yuvomi) 2.x release, applies the
files in `patches/`, runs the patches' tests and pushes the result as

    ghcr.io/limekiln/yuvomi:<upstream version>

The image tags match upstream, so update tools that follow upstream's version
scheme (e.g. What's Up Docker with `^2\.\d+\.\d+$`) keep working. Only
`linux/amd64` is built.

## Patches

0001–0004 change only the Immich photo screensaver; 0005 changes the CalDAV
calendar sync.

- `0001-screensaver-next-random-set.patch`: once the screensaver has shown
  every photo of its random set, it loads a new random set instead of
  cycling the same one. No tracking of shown photos across sets. See
  [discussion #2984](https://github.com/ulsklyc/yuvomi/discussions/2984).
- `0002-screensaver-slide-seconds.patch`: how long a photo stays on screen.
- `0003-screensaver-crossfade.patch`: the next photo fades in over the
  current one instead of fading out to black first. Either way the current
  photo stays until the next one has loaded.
- `0004-screensaver-infinite-switch.patch`: makes 0001 switchable.
- `0005-caldav-move-across-accounts.patch`: a synced event can move to a
  calendar of **another** CalDAV account (upstream: only within its own
  account, the save is refused otherwise). The next sync pass creates the
  event in the destination through the destination account, then deletes it
  in the source through the source account, and the event then belongs to
  the destination account. The copy is the original calendar object with
  Yuvomi's changes applied, so UID, attendees, alarms and categories stay.
  Failures follow upstream's rules for moves within an account (a refused
  delete in the source is retried, an unreachable destination makes the move
  wait, a vanished destination calendar drops it).

Settings (server environment, e.g. in `.env`; a container restart applies
them, invalid values fall back to the default and are logged once):

| Variable | Default | Values |
|---|---|---|
| `SCREENSAVER_SLIDE_SECONDS` | `30` | whole seconds, 5 to 3600 (upstream: fixed 20) |
| `SCREENSAVER_CROSSFADE` | `true` | `false`/`0`/`no`/`off` switches at once instead |
| `SCREENSAVER_INFINITE` | `true` | `false`/`0`/`no`/`off` cycles the first random set until the screensaver closes (upstream behaviour) |
| `CALDAV_MOVE_ACROSS_ACCOUNTS` | `true` | `false`/`0`/`no`/`off` allows calendar changes only within an event's own account (upstream behaviour) |

Devices that ask for reduced motion get no fade in either case.

Patches are applied in file-name order with `git apply`. To change one,
work on a branch based on the upstream tag and regenerate them all with
`git format-patch <tag>`.

## When a build fails

The last good image stays in place; GitHub mails the failed run. Usually an
upstream change touched the patched lines. Rebase the patches on the new tag,
run the patches' tests, replace the files in `patches/` and start the
workflow by hand (Actions → Build patched image → Run workflow). An already
built version is rebuilt only with *force*.

`built-versions.txt` lists every build. Its commits also keep the repository
active, so GitHub does not disable the daily schedule.
