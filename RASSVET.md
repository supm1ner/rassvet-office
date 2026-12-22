# Rassvet Office — web-apps fork

This repository is a community fork of
[ONLYOFFICE/web-apps](https://github.com/ONLYOFFICE/web-apps), rebranded and
restyled as **Rassvet Office** using the light/dark design tokens from
[rassvet.xyz](https://rassvet.xyz). It is not affiliated with or endorsed by
Ascensio System SIA.

## Branding & license

- All upstream copyright notices and the **GNU AGPL-3.0-only** license are
  preserved. See [`LICENSE`](LICENSE) and [`3DPARTY.md`](3DPARTY.md).
- Modified files keep their original headers. New fork files include an
  AGPL-3.0 notice and credit to Ascensio System SIA.
- Product names visible in the UI are changed to **Rassvet Office**. References
  to upstream services and third-party integrations remain the property of
  their respective owners.

## What changed

- **Theme layer** — `apps/common/main/resources/less/colors-table-rassvet.less`
  defines light and dark Rassvet tokens (surfaces, text, accent, borders,
  canvas/ruler/scrollbar colors, radius and typography) and is imported after
  `colors-table-night.less` in each app stylesheet. Structural polish lives in
  `apps/common/main/resources/less/rassvet-polish.less`, imported at the end of:
  - `apps/documenteditor/main/resources/less/app.less`
  - `apps/spreadsheeteditor/main/resources/less/app.less`
  - `apps/presentationeditor/main/resources/less/app.less`
  - `apps/pdfeditor/main/resources/less/app.less`
  - `apps/visioeditor/main/resources/less/app.less`
  - `apps/common/forms/resources/less/common.less`
- **Design tokens** — light: background `#f6f7fc`, surface `#ffffff`, text
  `#0e1124`, accent `#6b42e8`; dark: background `#090b14`, surface `#111424`,
  text `#f4f6ff`, accent `#825bf6`; brand gradient
  `#933ce0 → #6b42e8 → #287cf0 → #0cc2d4` (light) and
  `#a864f5 → #7e5bf6 → #3b91ff → #22d3ee` (dark).
- **Type & controls** — Golos Text / Inter font stack with system fallbacks,
  spacious radii for toolbar/window/buttons, and focus rings in the brand
  accent.
- **Logos** — header and About wordmarks use the Rassvet mark and wordmark:
  - `apps/common/main/resources/img/header/{header-logo_s,dark-logo_s}.svg`
  - `apps/common/main/resources/img/about/{logo_s,logo-white_s}.svg`
- **Header layout** — the header logo slot is widened from 86 px to 112 px
  (`apps/common/main/resources/less/header.less`) and the forms brand lockup
  matches (`apps/common/forms/resources/less/common.less`).

## Local packaged build used for testing

A lightweight, no-build patch was applied to a local copy of the packaged app
(`~/.local/opt/rassvet-office`) by injecting `rassvet/rassvet-editor.css` and
`rassvet/rassvet.js` into the shipped HTML and replacing the compiled logo
assets. No compilation was performed on this machine.

## Building

Build instructions are unchanged from upstream ONLYOFFICE web-apps. The
repository uses Git LFS / submodules and a full build is memory- and
disk-intensive; make sure your machine has enough RAM and run the upstream
package build for the affected app.
