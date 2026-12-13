# Camoufox for Vindy

The Camoufox builds the Vindy desktop app downloads. Each release here is the official Camoufox release of the same
version from https://github.com/daijro/camoufox, with only one change: the font files that may not be redistributed
(fonts of Microsoft, Apple, Adobe and other foundries) are removed. Nothing in the program is changed.
Each zip carries `VINDY-NOTICE.txt` with the official file's sha256 and what was removed.

## Licence and source

Camoufox is licensed under the Mozilla Public License 2.0 (https://mozilla.org/MPL/2.0/).
The source code of each version is in the Camoufox repository at the matching tag, for example
https://github.com/daijro/camoufox/tree/v159.0-beta.44
It includes uBlock Origin (GPL-3.0, https://github.com/gorhill/uBlock) and is based on Firefox
(MPL-2.0, https://github.com/mozilla-firefox/firefox). Firefox is a trademark of the Mozilla Foundation; these builds
are not made or endorsed by Mozilla, nor by the Camoufox authors.

The fonts kept on Windows and macOS: TwemojiMozilla.ttf (Firefox's emoji font; Twemoji graphics CC-BY 4.0, Twitter).
On Linux the font groups Camoufox reads there are kept (open licences: SIL OFL, GPL, Apache, Ubuntu Font Licence,
ParaType Free Font Licence, URW base35 AGPL with font exception, Bitstream Vera/DejaVu), minus 10 Adobe and
Microsoft files.
