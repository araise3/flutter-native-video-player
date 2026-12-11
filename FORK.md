# About this fork

Fork of [tommyxchow/flutter-native-video-player](https://github.com/tommyxchow/flutter-native-video-player)
(itself a fork of `better_native_video_player`), used by the iPhone build of
[araise3/frosty](https://github.com/araise3/frosty). Frosty pins the
**`frosty-patches`** branch, which is this repository's default branch.

## Changes

### iOS: fixed qualities load directly (instant, locked switches)

`ios/Classes/Handlers/VideoPlayerMethodHandler.swift`, `handleSetQuality`.

Upstream sets `preferredMaximumResolution` on the master-playlist item when a
fixed quality is chosen. AVPlayer only applies that cap from its next
segment fetch, so the buffered seconds keep playing at the old quality, and
it's only a ceiling: adaptive bitrate can still drop below it.

This fork replaces the player item with the chosen variant's media playlist
(the same thing upstream already did for audio-only):

- the switch happens after a short reload (~0.5–2 s) instead of after the
  buffer drains, and the quality stays fixed;
- **Auto** reloads the master playlist, so adaptive bitrate works as before;
- choosing the quality that's already loaded is a no-op.

Supporting changes:

- The master URL, its HTTP headers and whether an audio-only variant is
  loaded are kept per controller in `SharedPlayerManager`
  (`PlaybackSource`), so a recreated view (e.g. Dart fullscreen) can still
  return to Auto, and replacement items keep the original headers.
- `VideoPlayerView` uses that audio-only flag for its "seek to live edge on
  foreground" check. It used to infer audio-only from "current URL ≠ master
  URL", which is now also true for fixed qualities.

Android is unchanged.

### iOS: DVR playback of a growing recording

`setDvrPlayback(true)` on the controller (Dart), `handleSetDvrPlayback` and
`reportedDurationSeconds` in `VideoPlayerMethodHandler.swift`, the
`dvrControllers` set in `SharedPlayerManager`.

Frosty's Stream Rewind plays a live broadcast's archive while it's still
being recorded: an HLS EVENT playlist. AVPlayer gives such an item an
indefinite duration, which upstream treats as "live": no position or
duration events, and a jump to the live edge after a stall, returning to
the foreground or an audio interruption. With DVR playback on:

- `timeUpdate` events carry the position and, as the duration, the end of
  the seekable range (the newest recorded point, growing as it records);
- the foreground and interruption paths don't snap to the live edge.

Also, for every item that isn't live (VODs included), stall recovery now
resumes in place instead of seeking to 2 s before the end of the seekable
range, which for a VOD is the end of the video.

Android is unchanged (the method isn't implemented there).

### Daily sync with upstream

`.github/workflows/sync-upstream.yml` merges upstream's `frosty-patches`
into this branch every day at 05:00 UTC (and on manual dispatch). If the
merge conflicts, the run fails and GitHub notifies the repository owner;
resolve locally:

```
git fetch https://github.com/tommyxchow/flutter-native-video-player.git frosty-patches
git merge FETCH_HEAD
git push origin frosty-patches
```

An hour later, the Frosty fork's SideStore workflow bumps its
`pubspec.lock` to this branch's newest commit and builds a new IPA.
