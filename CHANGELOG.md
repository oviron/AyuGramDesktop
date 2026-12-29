# Changelog

## 7.6.0 - 2026-12-29

- Updated the application base to Telegram Desktop 7.6.0 ahead of an AyuGram
  release of it: undo for deleting chats and messages, archiving, unpinning
  and bans, the Plain chat style without bubbles, video messages in different
  shapes, quotes with Markdown, a date range when exporting all data,
  shortcuts for the microphone and camera in calls, proxies, themes and
  notifications managed from the command line, and many crash fixes.
- Took no new AyuGram work: its `dev` has nothing past `b4ae06c`.
- The `-ghost` switch moved to the new command line parser and also works as
  `--ghost`.
- The macOS menu bar follows the native menu of Telegram Desktop 7.6.0 and
  keeps the Ghost Mode menu.
- Forwarded voice messages keep their captions.
- `lib_ui` (`1236fed`) and `lib_tl` (`8f1d249`) come from this fork's copies
  of AyuGram's branches with Telegram Desktop 7.6.0 merged in; `codegen` did
  not move.
- Preparing the Windows libraries no longer stops at `libwebp` when another
  `find` program comes before the Windows one in `PATH`.

## 7.5.4 - 2026-12-24

- Updated the application base to Telegram Desktop 7.5.4 ahead of an AyuGram
  release of it: selecting several chats in the list to archive, mute or
  delete them together, exporting the history of a whole forum or one topic,
  pausing animated profile pictures in Power Usage settings, a confirmation
  before a public channel becomes private, faster reconnection after sleep or
  a network change, and many crash fixes.
- Took AyuGram's own work up to `b4ae06c`: message filters in the
  News feed, switches that hide News and Money in the sidebar, reduced
  network activity, widgets that no longer run by themselves, and its fixes
  for language switching and deleted messages. AyuGram's language code
  replaces this fork's rewrite of it.
- The AyuGram updater keeps checking for updates over HTTP only.
- `lib_ui` comes from this fork's copy of AyuGram's branch with Telegram
  Desktop 7.5.4 (`f469747`) merged in; `codegen` is back on AyuGram's
  repository, and `lib_tl` did not move.

## 7.5.3 - 2026-12-11

- Updated the application base to Telegram Desktop 7.5.3 ahead of an AyuGram
  release of it: crafting a gift bought on-chain straight from the craft list,
  voice messages recorded without the muted start and fades, AV1 video in
  calls, animated stickers on the macOS Touch Bar, stricter image and SVG
  decoding, Mini App write access sent only when allowed, and many crash
  fixes. It includes this fork's fix for a streaming player or audio track
  used after an update handler destroys it, now taken by Telegram Desktop.
- The AyuGram updater keeps checking for updates over HTTP only; Telegram
  Desktop's new switch to MTProto for MTProto-only proxies does not apply.
- `lib_ui` comes from this fork's copy of AyuGram's branch with Telegram
  Desktop 7.5.3 (`947266b`) merged in; `codegen` and `lib_tl` did not move.
- 7.5.2 was not published: its macOS build could not get a runner.

## 7.5.2 - 2026-12-08

- Updated the application base to Telegram Desktop 7.5.2 (through 7.5.1)
  ahead of an AyuGram release of it: News channels chosen by folders, hiding
  channels from For You, automatic translation of For You posts, News in a
  separate window, a volume slider in the call audio menu, formulas painted
  with `tmath` and Markdown parsed with `tmarkdown` instead of MicroTeX and
  cmark-gfm, and many crash fixes.
- `lib_ui` drops the custom `Painter` class; AyuGram's own painting code now
  uses `QPainter` and the `Ui::DrawTextLeft` / `Ui::DrawPixmapLeft` helpers.
- `lib_ui` comes from this fork's copy of AyuGram's branch with Telegram
  Desktop 7.5.2 (`de9212a`) merged in; `codegen` and `lib_tl` did not move.

## 7.5.0 - 2026-12-04

- Updated the application base to Telegram Desktop 7.5.0 ahead of an AyuGram
  release of it: on-device voice message transcription and live dictation
  backed by `tinyasr` and `tinylid` speech models, Dictation settings, sending
  trimmed voice messages with only the kept audio and levels, Transcription
  moved under Speakers and Camera, source channel shown on forwarded News
  posts, and fixes for crashes closing boxes with their top menu open and
  concurrent OpenAL device list reads.
- `lib_ui` comes from this fork's copy of AyuGram's branch with Telegram
  Desktop 7.5.0 (`0213b59`) merged in; `codegen` stays on its 7.4.7 branch,
  and `lib_tl` did not move.

## 7.4.7 - 2026-11-27

- Updated the application base to Telegram Desktop 7.4.7 ahead of an AyuGram
  release of it: text on Windows is antialiased like in other modern
  applications again, with the system font when font smoothing is off;
  a streamed video restarts cleanly after a failed part and falls back to the
  software decoder when a hardware one fails to open; account pictures show
  in the macOS 27 tray menu; links open without auto-login while the
  application is locked; long formulas render again; and fixes to checklists,
  chat export, the debug log and connection recovery.
- `lib_ui` and `codegen` come from this fork's copies of AyuGram's branches
  with Telegram Desktop 7.4.7 merged in; `lib_tl` did not move.

## 7.4.6 - 2026-11-24

- Updated the application base to Telegram Desktop 7.4.6 ahead of an AyuGram
  release of it: mini app previews in bot profiles, buying, selling and
  repricing on-chain gifts for Grams with the network fee shown, gift offers
  and listings in the wallet history, the current owner of a collectible
  from its gift notification, spoilers no longer repainted while nothing of
  them is visible, and a fix for pending suggestions being cleared.
- Interactive widgets in bot messages now run in a separate helper process,
  `TelegramWidgetHelper`. The application accepts only the helper it was
  built with, so the macOS bundle and both Windows packages ship it
  unchanged.
- `lib_ui` comes from this fork's copy of AyuGram's branch with Telegram
  Desktop 7.4.6 merged in; `codegen` and `lib_tl` did not move.

## 7.4.4-3 - 2026-11-19

- An autoplaying video in a chat keeps its position when the inline player
  switches to another quality, and keeps playing when its message view is
  rebuilt. Before, it could jump back to the start a few seconds in.
- A video that is already playing follows a quality that another video has
  switched to instead of staying on its lower rendition, and starts over
  instead of freezing if the new rendition fails to open.
- The video player no longer reads or writes its own state, or its audio
  track's, after an update handler has destroyed it, which the automatic
  quality switch can do. In the media viewer that was a use of freed memory.

## 7.4.4-2 - 2026-11-18

- AI summaries of messages now always ask the server for the reader's
  language: the chat translation language when translation is on, otherwise
  the "Translate to" language from settings. Without it the server sometimes
  summarized Russian posts in English.

## 7.4.4 - 2026-11-14

- Updated the application base to Telegram Desktop 7.4.4 ahead of an AyuGram
  release of it: hardening of interactive widgets in bot messages (a storage
  quota, limits on stretched groups and on colour glyphs drawn in a frame, a
  damaged PNG with an impossible bit depth is refused, checked CSS keywords)
  and bounded dictionary parsing in the wallet engine.
- `lib_ui`, `codegen` and `lib_tl` did not move.

## 7.4.3 - 2026-11-13

- Updated the application base to Telegram Desktop 7.4.3 ahead of an AyuGram
  release of it: replies to forwarded messages with an instant local bubble,
  a voice and round messages filter in shared media, multiple selection in
  the contacts and proxy lists, Ctrl+O to replace media while editing a
  caption, and fixes for a freeze when a screen reader reads a long history,
  a crash opening media of unsent scheduled messages, file selection in mini
  apps and a squeezed maximized window on Windows.
- The contacts list keeps AyuGram's mutual contact mark and its hint on
  click: Telegram Desktop 7.4.3 moved the list into its own box with
  selectable rows, and the mark moved with it.
- `lib_ui` comes from this fork's copy of AyuGram's branch with Telegram
  Desktop 7.4.3 merged in; `codegen` and `lib_tl` did not move.

## 7.4.2 - 2026-11-11

- Updated the application base to Telegram Desktop 7.4.2 ahead of an AyuGram
  release of it: Qt's HTTP response limits for CVE-2026-116337, a chats column
  and a third column of its own for each window, restored on relaunch, inline
  video playback up to 1920x1920, and fixes for the first message missing
  from a just-created topic, two chat lists shown at once when switching
  filters and a crash on quit with the story views menu open.
- The userpic in the notification preview keeps AyuGram's corner radius and
  takes Telegram Desktop's smoothing, which fixes its blurry edge.
- `lib_ui`, `codegen` and `lib_tl` did not move.

## 7.4.1 - 2026-11-09

- Updated the application base to Telegram Desktop 7.4.1 ahead of an AyuGram
  release of it, with 7.4.0: interactive widgets in bot messages, payments
  and data signing for them through Gram Wallet's TON Connect window, a fix
  for a crash at launch and several other crash fixes.
- An incoming message is now counted as unread before the new chat view can
  see it. Since 7.3.3 the count was raised before the chat was notified of the
  message, but the new chat view, the default since 7.3.5, can read it
  earlier still, while the message is being indexed. In a chat with no
  messages shown, that read never reached the server and other devices kept
  the message unread.
- `lib_ui` comes from this fork's copy of AyuGram's branch with Telegram
  Desktop 7.4.1 merged in; `codegen` and `lib_tl` did not move.

## 7.3.5 - 2026-11-04

- Updated the application base to Telegram Desktop 7.3.5 ahead of an AyuGram
  release of it, with the changes of the 7.3.4 beta: the new chat view for
  everyone, search tabs for apps, channels and media, and a large set of
  security and crash fixes.
- Kept AyuGram's music row with the cover in profiles. Telegram Desktop 7.3.5
  moved profile music into a pill under the action buttons; that pill stays
  hidden so the track is not shown twice, while the balance pill works as in
  Telegram Desktop.
- Clear the ID search selection together with the other search rows, which
  the new deselect-on-top step of the chat search can now reach.
- `lib_ui` comes from this fork's copy of AyuGram's branch with Telegram
  Desktop 7.3.5 merged in; `codegen` and `lib_tl` did not move.

## 7.3.3 - 2026-10-22

- Updated the application base to Telegram Desktop 7.3.3 ahead of an AyuGram
  release of it, with the fixes of 7.3.2 and 7.3.3. The base also carries
  AyuGram's unreleased fix that honors the similar channels setting in search.
- Fixed incoming messages that stayed unread on other devices after being
  read here. A chat open at the bottom could read a new message before its
  unread count included it, and the read never reached the server, so other
  devices kept the unread badge and the notification.
- The Windows build moves from Qt 5 to Qt 6, as Telegram Desktop 7.3.2 did.
- `lib_ui` comes from this fork's copy of AyuGram's branch with Telegram
  Desktop 7.3.3 merged in; `codegen` keeps its 7.3.1 copy, which 7.3.3 did
  not move.

## 7.3.1 - 2026-10-12

- Updated the application base to Telegram Desktop 7.3.1 ahead of an AyuGram
  release of it. This brings the wallet added in 7.3, Unicode 17 emoji from
  7.2.10, and the fixes of both.
- `lib_ui` and `codegen` come from this fork's copies of AyuGram's branches
  with Telegram Desktop 7.3.1 merged in, until AyuGram publishes the same pins.
- Keep the generated wallet engine sources in the cached dependency tree, as
  Telegram Desktop's own workflow does.

## 7.2.9-3 - 2026-10-05

- Strip local symbols from the macOS executable. The release step removed only
  debugging entries and left about two million local symbols, so the
  executable weighed 1.75 GB; it is now about 0.6 GB, and the disk image
  shrinks with it.

## 7.2.9-2 - 2026-10-05

- Based the fork on AyuGram 7.2.9 instead of its own merge of Telegram
  Desktop 7.2.9. This brings AyuGram's rework of view-once media, its crash
  fixes and stricter link handling, and window screenshot protection disabled
  on macOS and Windows. `lib_ui`, `lib_tl` and `codegen` come from AyuGram's
  repositories again.
- Kept the language synchronization and macOS icon fixes, which AyuGram does
  not have yet, and two parts of Telegram Desktop 7.2.9 that AyuGram's merge
  dropped: the guard against rebuilding a chat badge on selection, and the
  reply handling of a send that ghost mode schedules.
- Publish a new build of an already released version under a revision tag,
  such as this `v7.2.9-2`, while the application keeps the Telegram version.

## 7.2.9 - 2026-09-17

- Updated the application base to Telegram Desktop 7.2.9.
- Build and publish a release from a single workflow, dispatched on the default
  branch so it writes the caches every release branch can read. A version is
  now compiled once instead of once to warm the caches and again to publish.
- Key the Windows dependency caches by the build root. `prepare.py` embeds it
  in every per-stage key, so a cache keyed without it hit while every stage
  inside it missed, rebuilding Qt from source on each release.
- Prepare Qt Release-only on both platforms; the application is built
  Release-only and nothing consumed the Debug half.
- Cache the Windows compiler for the first time, refresh every cache twice a
  week against the seven-day eviction, and drop each superseded entry after a
  successful save.
- Report per-target build times, compiler cache statistics and the processor
  count in the build log as well as the run summary, and attribute Windows
  objects to their real targets instead of to the drive letter.

## 7.2.8 - 2026-09-15

- Updated the application base to Telegram Desktop 7.2.8, which fixes crashes
  on invalid Lottie files.
- Picked up the 7.2.6 feature release: image editor text tool, folder and file
  set sending, GIF editing before send, and call rating in the call panel.
- Replaced the rlottie animation library with tlottie, following upstream;
  preparation now builds a Rust static library under ThirdParty.
- Built the two macOS architectures in separate release jobs, because one cold
  universal build exceeds the six-hour job limit.

## 7.2.5 - 2026-09-06

- Updated the application base to Telegram Desktop 7.2.5.
- Preserved AyuGram features and upstream attribution without fork-specific branding.
- Fixed language synchronization, macOS bundle identity and application icons.
- Added reproducible technical packages for universal macOS and Windows x64.
- Disabled automatic updates until a signed update channel is available.
