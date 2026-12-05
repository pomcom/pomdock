# Bundled UI fonts

Unmodified variable Latin WOFF2 distributions from the official Google Fonts service.
Inter is for ordinary interface text; Manrope is for headings. Both are licensed under
SIL Open Font License 1.1; the complete upstream licenses are included beside them.
Serve these files locally. No Google Fonts stylesheet or runtime network request is needed.

Requested stylesheet: https://fonts.googleapis.com/css2?family=Inter:wght@400..700&family=Manrope:wght@400..700&display=swap

## Inter

- File: `inter-latin-variable.woff2` (48,256 bytes).
- Official distribution: https://fonts.gstatic.com/s/inter/v20/UcC73FwrK3iLTeHuS_nVMrMxCp50SjIa1ZL7.woff2
- Upstream license: https://raw.githubusercontent.com/google/fonts/main/ofl/inter/OFL.txt
- Font SHA-256: `3100e775e8616cd2611beecfa23a4263d7037586789b43f035236a2e6fbd4c62`.
- License SHA-256: `5dd548d31a85f756e01d63e00d7faf1e324103ed3e9102fcbbabf2cc2db6dd39`.
- Variable axes: `{"wght": [100.0, 400.0, 900.0]}`.

## Manrope

- File: `manrope-latin-variable.woff2` (24,532 bytes).
- Official distribution: https://fonts.gstatic.com/s/manrope/v23/xn7gYHE41ni1AdIRggexSg.woff2
- Upstream license: https://raw.githubusercontent.com/google/fonts/main/ofl/manrope/OFL.txt
- Font SHA-256: `8c2def024c1bf31aacf3624ae3c4d701269b4ec3dc765c04830839f0d36b2d9e`.
- License SHA-256: `d6a309fcfb963d329a93baf9df66fa5f3c23a4be2b5f67edf24d6cafecde12ac`.
- Variable axes: `{"wght": [200.0, 200.0, 800.0]}`.

The Latin subset covers ordinary English/German text, German umlauts/ß, euro,
common punctuation and ASCII. Other writing systems fall back to the system stack.
Use `font-style: normal`, `font-weight: 400 700` and `font-display: swap` when declaring
`@font-face` with `/fonts/inter-latin-variable.woff2` and `/fonts/manrope-latin-variable.woff2`.
