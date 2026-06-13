# TuneDash Privacy Policy

_Last updated: 2026-06-12_

TuneDash ("the app") mirrors the media that is already playing on your Android
phone into Android Auto, the TuneDash phone UI, and optional TuneDash home-screen
widgets. This policy explains what information the app can access, how that
information is used, and what is not collected.

## Summary

- TuneDash does **not** collect, sell, or transmit personal data to the
  developer or to developer-controlled servers.
- TuneDash has no user accounts, advertising SDKs, analytics SDKs, crash
  reporting SDKs, or cloud backend.
- Media information is processed on your device so it can be displayed and
  controlled through Android Auto, the phone UI, and widgets.
- TuneDash does not read, store, or upload notification contents.

## Information TuneDash Accesses

TuneDash reads information that other media apps publish through Android's
standard media-session APIs. Depending on the media app, this may include:

- Now-playing metadata such as title, artist, album, duration, playback
  position, playback state, queue items, and album artwork.
- The package name and app label of the media app that is currently active or
  manually selected.
- Media metadata details exposed by the source app, such as media IDs, media
  URIs, metadata keys, and description fields, when shown in TuneDash's local
  diagnostics UI.
- Lyrics metadata when a supported source app publishes it. TuneDash currently
  supports parsing QQ Music lyrics from media metadata. Lyrics are parsed locally
  and are not downloaded from TuneDash servers.

TuneDash uses this information only to mirror the active media session, show the
same state in the app and widgets, display optional lyrics, and forward playback
controls such as play, pause, next, previous, and seek back to the original media
app.

## Permissions and Why They Are Used

### Notification Access

Android requires notification-listener access before an app can query active
media sessions through `MediaSessionManager`. TuneDash uses notification access
only as the platform permission gate for media sessions.

TuneDash does **not** use notification access to read notification text, titles,
message bodies, sender names, or other notification content. TuneDash also does
not forward, store, upload, or modify notifications.

### Foreground Media Service

TuneDash declares foreground-service media playback permissions so Android Auto
can connect to TuneDash's media browser service while media mirroring is active.
TuneDash does not play audio of its own; the service republishes the selected
source app's existing media session and forwards controls back to that source.

### Notifications

TuneDash declares Android's notification permission for media-service behavior
on supported Android versions. TuneDash does not send marketing, advertising, or
content notifications.

### Battery Optimization Exemption

TuneDash may ask you to allow unrestricted battery usage so Android Auto can keep
receiving media updates while the phone is idle. This is optional. You can deny
or revoke it in Android system settings.

## Local Storage

TuneDash does not create a listening history and does not upload stored data.
The app stores only limited local data needed for app behavior:

- Appearance settings, such as theme color, display mode, progress-marker
  visibility, and widget theming.
- Lyrics display settings.
- A manually pinned media source, if you choose one.
- A small last-media snapshot, such as source app, title, artist, position, and
  duration, used to restore the local UI quickly after a restart.

These values are stored in Android private app storage and are removed when you
uninstall the app. The last-media snapshot is excluded from Android cloud backup
and device-transfer backup. Other app settings may be included in Android's
standard backup or device-transfer features if those features are enabled on
your device.

## Sharing and Network Use

TuneDash does not include the Android internet permission and does not make
network requests of its own. TuneDash does not sell data, share data with
advertisers, or send data to analytics providers.

When you use Android Auto, TuneDash exposes mirrored media metadata and playback
controls to allowed Android Auto, Android Automotive, Wear OS, or Assistant
clients through Android's standard media browser and media session APIs. This is
local Android system communication for displaying and controlling your media on
your own devices, not an upload to TuneDash servers.

Home-screen widgets display the same local now-playing metadata on your device.
Widget transport controls send local intents back to TuneDash so it can forward
the command to the selected media app.

The media apps you use, Android, Google Play, Android Auto, and your vehicle or
head unit may have their own privacy practices. TuneDash does not control those
third-party services.

## Retention and Deletion

Live media metadata, album artwork, queue information, and lyrics are primarily
kept in memory while TuneDash is running. The small last-media snapshot is
overwritten as playback changes. You can stop TuneDash from reading active media
sessions by revoking notification access in Android settings, clearing app data,
or uninstalling the app. Uninstalling TuneDash removes its local app storage from
the device.

## Children

TuneDash is not directed to children and does not knowingly collect personal data
from children.

## Changes to This Policy

If TuneDash's data practices change, this policy will be updated to describe the
new behavior.

## Contact

For questions about this policy, file an issue on the project's source
repository or contact the maintainer listed on the Google Play Store listing.
