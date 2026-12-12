# Obsidian plugin instructions

- This TypeScript plugin builds `main.js` with esbuild. Use `npm run dev` for watch mode and `npm run build` for a production build. Test by copying the build and `manifest.json` (plus `styles.css` if present) into the vault plugin directory and reloading Obsidian.
- Keep plugin lifecycle code focused; split feature logic into clear modules when useful. Bundle runtime dependencies, avoid unnecessary dependencies, and do not commit generated artifacts or `node_modules`.
- Keep plugin and command IDs stable. Keep `minAppVersion` accurate. Register commands with `addCommand`, persist settings with `loadData`/`saveData`, and register listeners and intervals with Obsidian helpers so unloading cleans them up.
- Default to offline operation. Never execute remote code or silently collect data. Disclose external services and require explicit opt-in before sending vault contents or personal information. Access only the files needed for the feature.
- Preserve mobile compatibility unless `isDesktopOnly` is set. Avoid expensive startup work and repeated vault scans.
- For releases, keep `manifest.json` and `versions.json` aligned; the GitHub release tag must equal the manifest version without a `v`, and release assets include `main.js`, `manifest.json`, and `styles.css` if present.
- Follow [Obsidian developer policies](https://docs.obsidian.md/Developer+policies) and [plugin guidelines](https://docs.obsidian.md/Plugins/Releasing/Plugin+guidelines).
