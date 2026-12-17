# @19h47/disclosure-button

## Migration from 1.x

- The UMD build exposes the default export directly: `require('@19h47/disclosure-button')` and the `DisclosureButton` global give the class itself, without `.default`.
- The build files are renamed: `dist/main.js` becomes `dist/disclosure-button.js` (ES module) and `dist/disclosure-button.umd.cjs` (UMD). Import the package by its name rather than by a file path.
