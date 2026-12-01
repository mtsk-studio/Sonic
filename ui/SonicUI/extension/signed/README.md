# Mozilla-signed Firefox package

`SDMFFE.xpi` is the original Mozilla-signed Sonic Download Manager 1.0.0 package recovered from the developer account on 2026-12-02. It retains the original Firefox add-on ID `extension@speedofreqsonic.local`. SHA-256: `DF2C892469D694EC6E11A29D883B9707A389534596C3F5F1C2E186AC72D8BD32`.

Do not rebuild, modify, or rezip this file. `extension/build.mjs` verifies the exact approved hash and copies it to the installer staging path. Firefox source output is for development only; changes to it require Mozilla signing and replacement of the pinned package and checksum. Chromium builds remain unchanged.
