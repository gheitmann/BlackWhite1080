# Black & White 1080 for MediaPortal 1.39

## Original project

- Original repository: https://www.team-mediaportal.com/extensions/skins/widescreen/black-a-white-1080
- Original author(s): aj1405
- Licence: No licence file in the upstream distribution; all rights remain with the author.
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

Unofficial port of the **Black & White 1080** skin (upstream 1.6 by aj1405) to
MediaPortal 1.39, x86 and x64.

## Status

| Item | Value |
|---|---|
| Version | 1.6.1.0 (port) |
| Package | `BlackWhite1080-1.6.1.0-MP139.mpe1`, 59,432,619 bytes, 1,929 files |
| Resolution | 1920x1080 original layout |
| Static audit | 198 original XML files plus 214 plugin layout XML files |
| Client test | x64 and x86: `Main: Skin is Black & White 1080 using theme Skin default`; Basic Home renders the three-row menu, decorative monitor, date/time and alarm; 56/56 plugin windows open with the skin package alone |
| Package probe | 1,929 payload entries + manifest in ZIP, 1,929 unique list entries, no duplicate destinations |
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
- 1.6.1.0: the skin owns the plugin layouts. 610 plugin layout/media files that
  plugin packages used to install into the Black & White 1080 folder were added
  from 38 plugin packages (including the WorldPlaces layouts); 3 existing
  layouts (`movingpictures.xml`, `TVSeries.xml`, `videoOSD.xml`) adopted the
  plugins' invisible compatibility stub controls; 15 divergent existing layouts
  were kept as shipped.

## Known limits

- Runtime tests cover Basic Home; plugin windows whose plugins are not
  installed in the test client are retained as shipped. Legacy toggle controls
  were converted for compatibility, not redesigned.
- Two imported plugin layouts (`myPipes.xml`, `TvWishListMP.xml`) import
  `common.time.xml`, which Black & White 1080 does not carry; MediaPortal logs
  `SKIN: Missing common.time.xml` when these windows open. The layouts are kept
  as shipped by their plugins and no clock include was invented.
- `MySports.EventDetails.Multi.xml` as shipped by the MySports package contains
  a malformed XML comment (`</control-->`); MediaPortal opens the window without
  a skin error, the file was left as shipped.
- Source is the 1920x1080 upstream package; scaling is handled by MediaPortal
  1.39.

## Origin

Upstream package: Team MediaPortal Extensions repository,
https://www.team-mediaportal.com/extensions/skins/widescreen/black-a-white-1080
(Black & White 1080 1.6 by aj1405).
Licence and attribution: see `NOTICE.md`.

## Install

MediaPortal Configuration -> Extensions -> **File -> Install package** ->
`BlackWhite1080-1.6.1.0-MP139.mpe1`, then select Black & White 1080 in the
skin settings.

## MyFilms layout (1.6.2.0)

The skin carries the controls the MyFilms plugin binds (MyFilmsGUI.MyFilms [SkinControl] ids): `tree/skin/Black & White 1080/MyFilms.xml` now has compat stub 2080 typed animation (GUIAnimation) instead of image, which MediaPortal logs as a type conversion error on window load (the skin is not selectable in the portable client; static check only). The stubs are 1x1 at -10,-10, visible no; no design changes. MyFilms 6.1.5.1 no longer ships skin files.

Package 1.6.2.0 rebuilt with the replaced layout member(s) (tree/skin/Black & White 1080/MyFilms.xml); bytes otherwise identical to the previous package. P4 sweep after standalone install into both portable clients: MyFilms window 7986 opens on x64 and x86, 0 missing controls, 0 skin errors; no MyFilms layout or control type errors in MediaPortal.log (logs/sweep-myfilms-final-x64.log, logs/sweep-myfilms-final-x86.log).

## WorldPlaces layout (1.6.3.0)

WorldPlaces 2.1.22 no longer installs skin files; the skin owns its WorldPlaces layouts. `tree/skin/Black & White 1080/WorldPlaces.xml` now carry WorldPlaces 2.1.22 layouts from the plugin repository Skins/Black & White 1080: status label id 8, list facade view, map image id 51 (#WorldPlaces.LocationItemMapImage), zoom button id 5 (#WorldPlaces.TranslationZoomMap), overlay #WorldPlaces.OverlayImage/#WorldPlaces.OverlayFooter.

Package 1.6.3.0 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep in both portable clients: WorldPlaces window 7981 opens on all 21 selectable skins x64 and x86, 0 missing controls, 0 skin errors (logs/sweep-wp-fix-x64.log, logs/sweep-wp-fix-x86.log).

## MyFilms detail layout compatibility (1.6.4.0)

MyFilms 6.1.5.1 no longer installs skin files; the skin owns its MyFilms layouts. `MyFilmsDetail.xml`, `MyFilmsDialogRating.xml`, `myPipes.xml`, `TvWishListMP.xml`, `TvWishListMP_2.xml`, `TvWishListMP_3.xml` now carry the invisible MyFilms compatibility stubs the plugin binds ([SkinControl] fields of MyFilmsDetail / MyFilmsDialogSetRating: facadePersons 50, facadeMovieThumbs 51, ImgMovieThumbsDir 1002, dummyFacadeMovieThumbsAvailable 45, BtnMaj/BtnFirst/BtnLast 107/106/105, BtnTraktMenu 110, ImgDetFilm/ImgDetFilm2 2024/2023, ImgID2001/2002/2003/2012, ImgDD 2072, m_SearchAnimation 2080, ImgFanart/ImgFanartDir 1000/1001; rating dialog LblRating 5) and the rating heading (id 2) is a fadelabel like the plugin's own layout. Stubs are 1x1 at -10,-10 with `visible no`; no design changes. `myPipes.xml` and `TvWishListMP*.xml` drop the unresolvable `common.time.xml` import: the skin has never shipped a clock include (no common.time.xml in the tree, upstream or migrated), MediaPortal logged `SKIN: Missing common.time.xml` on every window open and rendered nothing for it. 

Package 1.6.4.0 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep in both portable clients: MyFilmsDetail window 7987 and MyFilmsDialogRating window 7988 open on all 21 selectable skins x64 and x86, 0 missing controls, 0 type errors, 0 skin errors (logs/sweep-myfilms-detail-x64.log, logs/sweep-myfilms-detail-x86.log).

## MediaPortal 1.39 plugin layout fixes (1.6.5.0)

Round-2 plugin layout fixes for MediaPortal 1.39: `hiddenmenu_tab_up.png`, `mpNZB.xml`. Control types in the plugin-owned [SkinControl] layouts match the classes the plugins cast to, missing textures are shipped by the skin, SleepControl (window 3360) and HTPCInfoSummary carry the controls the plugins bind.

Package 1.6.5.0 rebuilt with the replaced/added payload members; bytes otherwise identical to the previous package. Retested in both portable clients after the round-2 fixes; see mp-tools/final-verification for the per-case evidence.

## MailTip footer buttons (1.6.7.0)

`MailTip.xml`: the five footer buttons (control ids 2, 3, 4, 5, 9) are wider so "Loeschen/Papierkorb", "Alle loeschen", "Anhaenge speichern" and "Synchronisieren" are no longer clipped.

Package 1.6.7.0 rebuilt with the replaced layout member; bytes otherwise identical to the previous package.

## MediaPortal 1.39 REVIEW baseline fixes (1.6.7.1)

MediaPortal 1.39 skin layout fix.

* Add `SkinInfo.xml` (window 7982, MediaPortal.Plugins.mySkinInfo.GUISkinInfo) with the contract controls 0, 1, 2 and 3 (skin info page with Back control). The skin previously had no layout for window 7982, so the plugin window fell back to the missing-skin-file screen.
* Package 1.6.7.1 rebuilt with the added payload member; all other bytes unchanged.
* Retested in both portable MediaPortal 1.39 clients (x64/x86); the SkinInfo window opens with the skin info page and Escape returns to Basic Home.

## MediaPortal 1.39 REVIEW baseline fixes (1.6.7.2)

MediaPortal 1.39 skin fixes.

* Add complete WorldWeather.xml layout (window 7977) with the view panels bound to #WorldWeather.View / #WorldWeather.ConditionView.
* axiscameras.xml: replace the undefined TitanLight12 font with font13.
* VolumeControl.xml: show a Muted state label while #VolumeControl.Muted is true.
* Package 1.6.7.2 rebuilt with the replaced/added payload members; all other bytes unchanged.
* Retested in both portable MediaPortal 1.39 clients (x64/x86).
