# flutter-pi for ByteHomeDash

This fork's `master` is upstream [flutter-pi](https://github.com/ardera/flutter-pi)
`master` (based on `release/1.1.1`, the version `flutterpi_tool` 0.12.0
bundles for Flutter 3.44.6) plus the changes the
[ByteHomeDash](https://github.com/jgvsaramago/bytehomedash) kiosk needs,
on top. One commit per change, each explaining why:

| Commit | What | Why |
|---|---|---|
| gstreamer video player: make live RTSP streams play | live sources report `initialized`, start in PLAYING, 1080p system-memory frames upload, `setVolume` works | the kiosk shows the door camera's live RTSP stream |
| Add a WPE WebKit web view plugin | `src/plugins/wpe_webview.c`, `-DBUILD_WPE_WEBVIEW_PLUGIN=ON` | the kiosk's in-app browser, zero-copy GPU frames |
| platformchannel: fix quotes in strings sent to Dart | the JSON encoder wrote `"` as `\t` | page titles and JSON-in-strings arrived garbled |
| wpe webview: fix a crash when closing a page that's drawing | the texture is freed only after WebKit stops delivering frames | closing the browser during a video segfaulted the app |
| wpe webview: fix a double free when closing a page | WebKit owns the view backend (destroy notify); dispose no longer destroys it again | closing the browser segfaulted the app a few seconds later |
| window: commit frames on their own thread | the raster thread waits only for the previous frame, not for its own to reach the screen | on a Raspberry Pi 4 at 1080p, scrolling was stuck at 30 fps; now 60 |
| Wait for a display at start | looks for a connected display for up to 30 s before giving up | at boot a screen can be late, and the kiosk failed and restarted |
| Turn the display signal off and on | `setSignal` on the `bytehomedash/display` channel (`drmdev_set_display_power`); frames are dropped while it's off | with nobody in the room the panel can sleep and use less |
| Draw smaller than the display | `--render-scale 0.75` draws at that share of the mode and the display controller scales it up | a Raspberry Pi Zero 2 W's GPU is too slow for 1080p |

## Build

```sh
git clone https://github.com/jgvsaramago/flutter-pi.git
cd flutter-pi && mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_WPE_WEBVIEW_PLUGIN=ON ..
make -j"$(nproc)"
```

A screen that only shows one room needs neither the web view nor video:
`-DBUILD_WPE_WEBVIEW_PLUGIN=OFF -DBUILD_GSTREAMER_VIDEO_PLAYER_PLUGIN=OFF
-DBUILD_GSTREAMER_AUDIO_PLAYER_PLUGIN=OFF`.

ByteHomeDash's `device/setup.sh` does this and installs the binary to
`/usr/local/bin/flutter-pi`.

## Updating from upstream

Rebase these commits onto upstream's `master` (`git pull --rebase
https://github.com/ardera/flutter-pi.git master`), check the kiosk still
builds and runs, then push.
