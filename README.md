# Black & White 1080 for MediaPortal 1.39

Unofficial port of the **Black & White 1080** skin (upstream 1.6 by aj1405) to
MediaPortal 1.39, x86 and x64.

## Status

| Item | Value |
|---|---|
| Version | 1.6.0.999 (port) |
| Package | `BlackWhite1080-1.6.0.999-MP139.mpe1`, 43,838,568 bytes, 1,319 files |
| Resolution | 1920x1080 original layout |
| Static audit | 198 XML files, 0 parse errors, 0 missing includes |
| Client test | x64 and x86: `Main: Skin is Black & White 1080 using theme Skin default`; Basic Home renders the three-row menu, decorative monitor, date/time and alarm |
| Package probe | MPE1 install/uninstall probe: all 1,319 files installed and removed, no leftover files |
| Extension GUID | `3a9b20e4-6f2d-5c7b-9d61-0b58a3d5a2f1` (port package) |

## Changes

- Updated `references.xml` skin version from 1.1.0.0 to 1.4.0.0 for
  MediaPortal 1.39.
- Replaced the removed `togglebutton` control type with `checkbutton` in 26
  XML files (67 controls), mapping `AltTextureFocus`/`AltTextureNoFocus` to
  checkmark textures and carrying the control size as checkmark size. Removed
  the obsolete togglebutton default from `references.xml`.
- Added `stdKeyboard.xml` and its keyboard textures for the MediaPortal 1.39
  standard keyboard dialog; fonts mapped to the skin's font set.
- Complete original skin content is retained; the original archive's media
  files (including `Media/MovingPictures/Categories/Template.rar`) are kept.

## Known limits

- Runtime tests cover Basic Home; plugin windows whose plugins are not
  installed in the test client are retained as shipped. Legacy toggle controls
  were converted for compatibility, not redesigned.
- Source is the 1920x1080 upstream package; scaling is handled by MediaPortal
  1.39.

## Origin

Upstream package: Team MediaPortal Extensions repository,
https://www.team-mediaportal.com/extensions/skins/widescreen/black-a-white-1080
(Black & White 1080 1.6 by aj1405).
Licence and attribution: see `NOTICE.md`.

## Install

MediaPortal Configuration -> Extensions -> **File -> Install package** ->
`BlackWhite1080-1.6.0.999-MP139.mpe1`, then select Black & White 1080 in the
skin settings.
