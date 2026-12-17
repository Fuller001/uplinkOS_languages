# UplinkOS language files

Chinese translation resources for the UplinkOS language patch. Keep the `zh/` directory layout intact; the patch scans it recursively for `.yml` files and reads `zh/config.json` when present.

## Files

- `zh/` — Chinese translation YAML files.
- `manifest.json` — library version and SHA-256 digest for each language file. An updater should verify each file against this manifest before replacing installed files.

The patch currently loads language files from `<game directory>/languages/zh`. To update manually, replace that directory with this repository's `zh/` directory, then restart the game. The in-game **Translation tools → Reload YAML** action refreshes the rendered-text cache only; other hook caches are loaded once at startup.

A future automatic updater can fetch `manifest.json` from the `main` branch, download only changed files from `raw.githubusercontent.com`, verify SHA-256, then atomically install and reload them. Do not apply files whose hashes do not match.
