---
title: "Pixelorama v1.2.5 is out!"
slug: pixelorama-1.2.5
date: 2026-11-22
authors: [Overloaded]
image: /img/blog/pixelorama-1.2.1/main.png
---
![Artwork by Roroto Sic, made with Pixelorama](/img/blog/pixelorama-1.2.1/main.png)

Artwork by [Roroto Sic](https://linktr.ee/Roroto_Sic), one of the artists for v1.2's splash screen artworks.

Happy holidays to all of you! Today we bring you a gift, a new Pixelorama update! Version 1.2.5 arrives with improvements to the Android drawing tablet experience, as well as some overall UI polishing, and quite a lot of bug fixes! We hope you enjoy this update, and as always we are looking forward to hearing your feedback!

If you wish to support us, you can [become a Patron](https://www.patreon.com/OramaInteractive) and receive exclusive awards, or [buy Pixelorama on Steam](https://store.steampowered.com/app/2779170/Pixelorama/), [or from itch.io](https://orama-interactive.itch.io/pixelorama)!

<!-- truncate -->

[![Become a patron](/img/blog/become_a_patron.png)](https://patreon.com/OramaInteractive)

## Full changelog of version 1.2.5:

### Added
- A "Touch" category has been added in the Preferences, allowing users to disable drawing with fingers and toggling certain touch gestures.
- Added touch gestures for undo, redo, zen mode toggling and canvas rotation.
- You can now hide tools from the Preferences.
- Added a hide color picker shape button. If the color picker shape is hidden, double clicking on the left/right color buttons, brings back the color picker as a popup. This kind of brings back the old color picker workflow of the v0.x era. [#1686](https://github.com/Orama-Interactive/Pixelorama/pull/1686)
- An alpha threshold layer effect has been added, which makes all pixels above an alpha threshold fully opaque, and below that threshold, fully transparent.
- You can now search for fonts in the font option buttons, and separators have been added to better visually group loaded & system fonts.
- Added CLI arguments to specify which tag and layer to export. [#1667](https://github.com/Orama-Interactive/Pixelorama/pull/1667)
- Diagonal guides are now being saved in the pxo files. [#1676](https://github.com/Orama-Interactive/Pixelorama/pull/1676)
- Added Unicode symbols next to the cursor position text. [#1657](https://github.com/Orama-Interactive/Pixelorama/pull/1657)
- Icons have been added to some of the items in the top menus.

### Changed
- The offset of linked cels is now synced between them.
- On Android drawing tablets, switching from a finger to a pen while drawing cancels the stroke.
- The Intensity slider has been removed from the color picker, and the hex text field has been moved inside the Color options. [#1686](https://github.com/Orama-Interactive/Pixelorama/pull/1686)
- Removed "current frame" label. It took too much space, but if there's demand for it we could re-introduce it with an icon instead of text. [#1686](https://github.com/Orama-Interactive/Pixelorama/pull/1686)
- Added padding and removed the border from PopupMenus. [#1686](https://github.com/Orama-Interactive/Pixelorama/pull/1686)
- Increased the color picker's minimum size. [#1686](https://github.com/Orama-Interactive/Pixelorama/pull/1686)
- The text of ValueSliders should be properly centered now. [#1686](https://github.com/Orama-Interactive/Pixelorama/pull/1686)
- The "add palette" button is now before the "edit palette" button. [#1686](https://github.com/Orama-Interactive/Pixelorama/pull/1686)
- The palette selector button no longer expands indefinitely. [#1686](https://github.com/Orama-Interactive/Pixelorama/pull/1686)
- Changed the layout of the image effect windows. The canvas preview is now on the left in order to take more space horizontally rather than vertically, and the UI elements (such as the sliders) no longer expand indefinitely as the window size increases. [#1686](https://github.com/Orama-Interactive/Pixelorama/pull/1686)
- The UI elements of the Preferences no longer expand indefinitely as the window size increases. [#1686](https://github.com/Orama-Interactive/Pixelorama/pull/1686)

### Fixed
- The text tool is now working properly again. [#1661](https://github.com/Orama-Interactive/Pixelorama/pull/1661)
- Fixed a crash when exporting once and then changing to a different tag to export again. [#1666](https://github.com/Orama-Interactive/Pixelorama/pull/1666)
- Fixed offset related bugs with linked cels. [#1664](https://github.com/Orama-Interactive/Pixelorama/pull/1664)
- Fixed vertical and horizontal guide having incorrect value on project load. [#1673](https://github.com/Orama-Interactive/Pixelorama/pull/1673)
- Opening pxo files that use indexed mode from the previous stable version now works properly. [#1688](https://github.com/Orama-Interactive/Pixelorama/issues/1688)
- Fixed creating new project from clipboard.
- Fixed not being able to export pxo files with tilemap layers from the CLI.
- Fixed projects being wrongly renamed after re-arranging the same project tab twice and making a change.
- Fixed inverting selection right after selecting the "select cel pixels" option not working properly, if some of the cel image pixels have transparency.
- Layer name inputs are now sanitized to avoid whitespaces, and layer numbering is incremented in a way that prevents duplicate name collisions in the timeline. [#1652](https://github.com/Orama-Interactive/Pixelorama/pull/1652)
- Fixed Gaussian blur sampling pixels outside the selection. [#1669](https://github.com/Orama-Interactive/Pixelorama/pull/1669)
- Fixed export dialog showing the wrong value when switching between files. [#1655](https://github.com/Orama-Interactive/Pixelorama/pull/1655)
- Fixed non-JSON palette files not being imported. [#1682](https://github.com/Orama-Interactive/Pixelorama/pull/1682)
- Panels introduced by extensions no longer break when resetting layout to default. [#1678](https://github.com/Orama-Interactive/Pixelorama/pull/1678)
- Fixed DawnBringer 32 colors being slightly off. [#1680](https://github.com/Orama-Interactive/Pixelorama/pull/1680) 
- The alpha channel of the vanishing point colors is now shown correctly in preview. [#1677](https://github.com/Orama-Interactive/Pixelorama/pull/1677)
- Fixed attribution label tooltips. [#1654](https://github.com/Orama-Interactive/Pixelorama/pull/1654)
- Fixed toggling "split layers" in the Export dialog not updating the dimensions label.


Happy painting, and keep pixelating your dreams! 🎨✨

Pixelorama is available on [Steam](https://store.steampowered.com/app/2779170/Pixelorama/) and [Itch.io](https://orama-interactive.itch.io/pixelorama)!
