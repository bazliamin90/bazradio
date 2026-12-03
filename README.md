# Baz Radio (Android)

An Android version of the Baz Radio handheld app, with the same pixel "Pea Soup" look as Baz Quran.
It installs alongside Baz Quran (its own app ID: `com.baz.radio`).

## Build
1. Unzip, then in Android Studio choose **File > Open** and pick the `BazRadio` folder.
2. Let Gradle sync. If Studio offers to upgrade the Android Gradle Plugin, accepting is fine.
3. Copy `keystore.properties` and `baz-release.jks` from your BazQuran folder into this folder,
   so Baz Radio is signed with the same key (see RELEASING.md).
4. Plug in your phone and press **Run**, or **Build > Build App Bundle(s) / APK(s) > Build APK(s)**.

## Lists
Station lists load live from radio-browser.info (a free public directory) and are saved on the phone,
so they appear instantly next time. They refresh by themselves twice a day.
- MALAYSIA, QURAN, NASYID & ISLAMIC, CHILL & LO-FI, JAZZ, NEWS, WORLD TOP 100
- FAVOURITES and MY STATIONS (kept on the phone)
- SEARCH: appears after you use MENU > Search stations

## Controls
- Swipe sideways, or tap `<` / `>`, to change list. Tap the list name to pick from all lists.
- Tap a station to play it; tap it again to stop. Long-press a station for its menu.
- Footer: `<STN` / `STN>` play the previous / next station in the list, PLAY / STOP, MENU.
- The bottom panel shows the station, the song title (when the station sends it) and how long you've listened.
- Tap the bottom panel to jump to the playing station.
- MENU: add / remove favourite, choose list, search stations, add my station (a link on the
  clipboard is filled in for you), edit / delete my station, copy stream link, refresh this list,
  sleep timer (15 / 30 / 60 / 90 min / off), stop, check for updates.
- Plays in the background with a media notification and lock-screen controls, and pauses when
  headphones are unplugged. If the stream drops it reconnects by itself (up to 5 tries).
  A station paused for more than 30 seconds restarts fresh, so you hear it live.

## Files
- `PixelView.kt`: the whole screen (pixel drawing, touch, menus)
- `Engine.kt`: player, lists, favourites, my stations, sleep timer, reconnecting
- `Stations.kt`: station data, radio-browser.info lists and search, saving lists to the phone
- `PlaybackService.kt`: background playback, media notification, lock screen
- `Updater.kt`: in-app updates from GitHub Releases (see RELEASING.md)
- `PixelFont.kt`: the 5x7 font from the handheld app. Station names it can't draw
  (Arabic, Chinese...) use the phone's own font instead.
