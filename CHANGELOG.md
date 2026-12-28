# Changelog

What changed in Lanterna, version by version, the newest first. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions
are `0.x`, development releases, published as Flatpak updates from the app's
own repository and as Windows installers. The same notes, shorter, are in
the app's metainfo, which software centres show.

## [0.3.2] - 2026-12-29

### Fixed
- Screen sharing works on systems where OpenH264 is the only H.264 encoder.
- The TV port number is easier to read and lines up with the other settings.

### Added
- The signed Flatpak inventory now identifies the release tag.

## [0.3.1] - 2026-11-27

### Fixed
- Only the TV you are showing something on can fetch it from Lanterna, and
  only while you show it. A TV you showed something on before, in the same
  session, could still reach Lanterna's small web server until you closed
  the app; when you switch to another TV or stop, the one before is let go.
- The connection to the TV takes TLS 1.2 or newer only.

### Changed
- The licence's text and the list of the components inside come with the
  program: in Lanterna's folder on Windows, in the installer and in the
  portable zip.

## [0.3.0] - 2026-11-25

### Added
- A fixed port for the TV, in Preferences, Network: off by default, when the
  system picks a free port each time as before. On, the TV fetches what is
  shown from that port only (8765 unless you choose another), so a TV on
  another network behind a firewall needs a single port let through. A port
  another program has is said with its number, before the TV is touched
  ([#1](https://github.com/daniel-g-carrasco/lanterna/issues/1)).
- In the README: what a TV on another network needs.

### Changed
- The icon's flame without the faint dark line round its edge.

## [0.2.0] - 2026-11-22

The first public version.

### Added
- The app's own icon: a lantern with its flame folded like paper, on the
  round disc of my other apps.
- The window: the TVs on the network, photos, videos and films chosen or
  dropped, and the controls while they are on (pause, seek, previous and next,
  the TV's volume, stop). Space and the arrow keys work them too.
- The screen or a window on the TV, with the sound, through the system's own
  dialog; the computer stays awake while something is on, and keeps quiet
  while its sound plays on the TV.

### Fixed
- Going to another point of a film whose sound is converted failed about one
  time in ten with a real film, and sent the window back to its first page or
  left it waiting for ever. It now works from any point, and dragging the bar
  sends one seek, where the button is let go.
- The computer stays quiet during mirroring in the Flatpak as well.

### Removed
- The sample feature of the template (a folder counted).

## [0.1.0] - 2026-10-25 (not published)

### Added
- The first version: a folder counted (files, folders, size), with the
  preferences, the translations, the installer for Windows and the Flatpak
  for Linux every app of this author has.

[0.3.2]: https://github.com/daniel-g-carrasco/lanterna/releases/tag/v0.3.2
[0.3.1]: https://github.com/daniel-g-carrasco/lanterna/releases/tag/v0.3.1
[0.3.0]: https://github.com/daniel-g-carrasco/lanterna/releases/tag/v0.3.0
[0.2.0]: https://github.com/daniel-g-carrasco/lanterna/releases/tag/v0.2.0
