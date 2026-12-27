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

0001–0004 and 0007–0010 change only the Immich photo screensaver; 0005 changes
the CalDAV calendar sync; 0006 adds a per-list item memory to the shopping list.

- `0001-screensaver-next-random-set.patch`: once the screensaver has shown
  every photo of its random set, it loads a new random set instead of
  cycling the same one. 0009 keeps shown photos out of the next sets. See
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
- `0006-shopping-item-memory.patch`: each shopping list remembers every item
  that was put on it, with the category and quantity it last had, also after
  the item was cleared or deleted (upstream suggests only items still on some
  list). Typing in quick add suggests that list's known items, the exact name
  first, then names starting with the text, then names containing it, each
  by how often it was used; the category shows next to each suggestion, and
  × (or Shift+Delete on the highlighted one) forgets a name. A known name
  that is typed instead of picked gets its remembered category unless one was
  chosen by hand; a category chosen by hand is remembered for next time. The
  default category, or one that no longer exists, never overwrites a
  remembered one when it comes from elsewhere (imports, sync, other clients).
  Category renames and deletions carry over. The memory is a table of its own
  outside upstream's migrations, fed by connection-only (TEMP) triggers that
  check themselves against the schema at startup; if they do not fit (an
  upstream change to the shopping tables) or the database comes from a newer
  version, the memory stays off and the shopping list works as upstream's.
  Upstream's schema history is untouched; going back to the upstream image
  only leaves an unused table behind. Items added while the memory is off
  (switch off, upstream image) are remembered once they are added again.
  Three upstream test suites that read the source rather than run the app
  differ with this patch whatever the switch says: `test-table-ownership`
  (the fork table has no owner line in `server/table-owners.ts`),
  `test-openapi-coverage` and `test-openapi-reasons` (the fork's forget route
  is not in the OpenAPI document). The fork's CI does not run them. With the
  switch on, more upstream suites differ by design: `test-router-table`,
  `test-validate-request-coverage` and `test-path-id-bound` (the forget route
  is registered without an OpenAPI operation), `test-openapi-client-responses`
  and `test-shopping-documents-answers` (the items answer carries the extra
  field `item_memory`, which a client that rejects unknown JSON fields would
  trip on as well). CI runs the first one with the switch off, where it must
  pass.
- `0007-screensaver-exclude-album.patch`: the screensaver leaves out every
  photo of one Immich album, whose ID is set in
  `IMMICH_SCREENSAVER_EXCLUDE_ALBUM_ID`. Needs Immich 3.2 or newer (the
  `filter` of the random search); the API key needs no further permission. If
  the exclusion cannot be applied (album deleted, invalid ID, Immich refuses),
  there is no screensaver instead of an unfiltered one, and a running one
  closes at its next set. Only the photos in the album are left out, not
  similar shots of a burst or duplicates. Together with "only this album"
  (`IMMICH_SCREENSAVER_ALBUM_ID`) a shared album also shows photos other
  people added to it.
- `0008-screensaver-hide-button.patch`: a button on the screensaver puts the
  photo in front into that album and offers Undo for a few seconds. Needs 0007
  with an album set, and `albumAsset.create` and `albumAsset.delete` on the
  Immich API key. Anyone at the screen can hide photos, paired wall displays
  included (only while the screensaver is switched on for them); later, take
  the photo out of the album in Immich. Other devices leave it out from their
  next set on; with `SCREENSAVER_INFINITE=false` only after the screensaver
  was closed. While the button is active, upstream suites that compare the
  routes with the OpenAPI document or pin the photo answer differ by design.
- `0009-screensaver-no-repeats.patch`: a photo does not come again until the
  library has been shown. The server asks Immich for 1000 random photos per
  set and passes on up to 30 that were not shown yet; once all of them were,
  a new pass starts. A photo counts as shown when its image was delivered to
  any device. Since each set is a random sample, a few photos can miss a pass.
  A photo whose image Immich cannot deliver is skipped until the next pass or
  a restart. The shown photos' IDs are kept in `screensaver-shown.txt` next to
  the database; to start over, stop the server, delete the file and start it
  again. If the file cannot be used, the list lives in memory only. Choosing
  another album can start a new pass. Two devices running at the same time can
  each show the same photo, and right after a new pass starts a recently shown
  photo can come again. Near the end of a pass sets get smaller;
  with `SCREENSAVER_INFINITE=false` such a small set is then cycled. Builds on
  0007.
- `0010-screensaver-skip-broken.patch`: a photo that cannot be loaded (e.g. a
  damaged file Immich has no preview for) is skipped and the next one follows
  at once; upstream closes the screensaver. Three failures in a row still
  close it (Immich down, display switched off), and it starts again after the
  idle time.

Settings (server environment, e.g. in `.env`; a container restart applies
them, invalid values fall back to the default and are logged once):

| Variable | Default | Values |
|---|---|---|
| `SCREENSAVER_SLIDE_SECONDS` | `30` | whole seconds, 5 to 3600 (upstream: fixed 20) |
| `SCREENSAVER_CROSSFADE` | `true` | `false`/`0`/`no`/`off` switches at once instead |
| `SCREENSAVER_INFINITE` | `true` | `false`/`0`/`no`/`off` cycles the first random set until the screensaver closes (upstream behaviour) |
| `CALDAV_MOVE_ACROSS_ACCOUNTS` | `true` | `false`/`0`/`no`/`off` allows calendar changes only within an event's own account (upstream behaviour) |
| `SHOPPING_ITEM_MEMORY` | `true` | `false`/`0`/`no`/`off` turns the item memory off: suggestions, categories and routes as upstream's (an existing table stays, unused) |
| `IMMICH_SCREENSAVER_EXCLUDE_ALBUM_ID` | empty | ID of the Immich album whose photos the screensaver leaves out; empty = upstream behaviour. An invalid ID gives no screensaver |
| `SCREENSAVER_HIDE_BUTTON` | `true` | `false`/`0`/`no`/`off` removes the hide button and its routes; without an exclusion album there is none either |
| `SCREENSAVER_NO_REPEATS` | `true` | `false`/`0`/`no`/`off` draws every set at random from all photos, shown or not |
| `SCREENSAVER_SKIP_BROKEN` | `true` | `false`/`0`/`no`/`off` closes the screensaver when one photo cannot be loaded (upstream behaviour) |

Devices that ask for reduced motion get no fade in either case.

Patches are applied in file-name order with `git apply`. They fit the upstream
version of the last build in `built-versions.txt`; since 2.102.0 (the
screensaver page became TypeScript) they no longer apply to older versions. To change one,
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
