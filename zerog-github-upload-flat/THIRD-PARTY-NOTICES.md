# Third-Party Notices — ZeroG Sculpt

Components actually shipped in the ZeroG Sculpt app build, verified
against the shipped packages on 2026-12-21. License texts are in
`licenses/`, copied verbatim from each package.

| Component | Version | Copyright | License | Source |
|---|---|---|---|---|
| SculptGL | 0.9.0 | © 2019 Stéphane Ginier | MIT | https://github.com/stephomi/sculptgl |
| Yagui | 2.0.2 | Stéphane Ginier (see license file) | MIT | https://github.com/stephomi/yagui |
| Hammer.js | 2.0.8 | See license file | MIT | https://github.com/hammerjs/hammer.js |
| gl-matrix | 3.3.0 | See license file | MIT | https://github.com/toji/gl-matrix |
| FileSaver.js | 2.0.5 | See license file | MIT | https://github.com/eligrey/FileSaver.js |
| replicad | 1.2.2 | © 2023 QuaroTech Sàrl | MIT | https://replicad.xyz |
| replicad-opencascadejs (OpenCascade kernel) | 1.2.1 | See `SOURCE-OFFER.md` | LGPL-2.1-only | https://github.com/donalffons/opencascade.js — upstream kernel: https://dev.opencascade.org |
| Flatbush | 4.10.0 | © 2022 Vladimir Agafonkin | ISC | https://github.com/mourner/flatbush |
| opentype.js | 2.0.0 | © 2020 Frederik De Bleser | MIT | https://github.com/opentypejs/opentype.js |

Notes:

- OpenCascade is used **unmodified, as a library**, via
  replicad-opencascadejs. See `SOURCE-OFFER.md`.
- SolidCraft is **not** shipped in ZeroG Sculpt (parked during
  development) and is therefore not listed.
- No webfonts are bundled in the app; it uses system fonts only.
